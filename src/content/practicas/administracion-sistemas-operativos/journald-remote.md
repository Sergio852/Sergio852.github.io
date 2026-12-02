---
title: "Práctica: Recolección centralizada de logs con journald"
author: "Sergio Mesa"
subject: "Administración de Sistemas Operativos"
description: "Logs de todas las máquinas de mi proyecto de OpenStack centralizados con systemd-journal-remote y systemd-journal-upload."
date: 2026-12-01
pdf: "administracion-sistemas-operativos/journald-remote.pdf"
tags:
  - journald
  - systemd-journal-remote
  - Logs
  - OpenStack
---

# Introducción

En esta práctica monto un sistema para recoger en un solo sitio los logs de todas las máquinas de mi proyecto de OpenStack (**smesmej266**). Uso las herramientas del propio systemd:

- **systemd-journal-remote**: va en el servidor. Recibe los logs que le mandan las otras máquinas y los guarda en ficheros de journal.
- **systemd-journal-upload**: va en cada cliente. Lee el journal de la máquina y lo envía al servidor por HTTP.

La máquina que recibe los logs es **servidornfs**. Para que los logs no puedan llenar el disco del sistema, los guardo en un volumen aparte de 1 GB con LVM.

## Esquema del escenario

```
                Red interna del proyecto 10.0.0.0/24
                (grupo de seguridad "default": TCP 19532 abierto desde 10.0.0.0/24)

  CLIENTES (systemd-journal-upload)                 SERVIDOR (systemd-journal-remote)
  ---------------------------------                 ----------------------------------
  clientenfs        10.0.0.77   ──┐
  cliente-sergio    10.0.0.110  ──┤
  dns1-Sergio       10.0.0.237  ──┤   HTTP          servidornfs  10.0.0.27
  dns2.sergio.org   10.0.0.114  ──┼──────────────►  escucha en TCP 19532
  dns3-informatica  10.0.0.211  ──┘                 guarda en /var/log/journal/remote/
                                                          │
  (maquina1 10.0.0.157: no incluida, ver nota)            ▼
                                       volumen vol-logs (1 GB) -> /dev/vdc
                                       LVM: vg-logs / lv-logs (ext4)
                                       montado con var-log-journal-remote.mount
```

Todas las máquinas tienen Debian 13 (Trixie).

# Paso 0: Compruebo el estado del proyecto

Antes de empezar miro qué instancias hay en el proyecto, porque todas tienen que mandar sus logs al servidor.

```
$ openstack server list
+--------------------------------------+------------------+--------+----------------------------------------------+------------------+-----------+
| ID                                   | Name             | Status | Networks                                     | Image            | Flavor    |
+--------------------------------------+------------------+--------+----------------------------------------------+------------------+-----------+
| fdbd5160-660c-409e-92b3-34fba39e227c | dns3-informatica | ACTIVE | Red de smesmej266=10.0.0.211, 172.22.201.52  | Debian 13 Trixie | m1.normal |
| 12c4dcd4-6c0b-414b-a5e7-c8af7ef6e62f | maquina1         | ACTIVE | Red de smesmej266=10.0.0.157, 172.22.201.117 | Debian 13 Trixie | m1.normal |
| b75a5551-f9c4-41bc-817a-8d452ab3af2a | cliente-sergio   | ACTIVE | Red de smesmej266=10.0.0.110, 172.22.200.84  | Debian 13 Trixie | m1.normal |
| c3229a03-5cf8-4172-808a-b93dd76468c4 | dns2.sergio.org  | ACTIVE | Red de smesmej266=10.0.0.114, 172.22.200.142 | Debian 13 Trixie | m1.normal |
| 243f5a9b-8167-4310-9310-4c267ee1dd84 | dns1-Sergio      | ACTIVE | Red de smesmej266=10.0.0.237, 172.22.201.0   | Debian 13 Trixie | m1.normal |
| 7252b1bd-e4fe-4118-9ad5-0f7601031a54 | clientenfs       | ACTIVE | Red de smesmej266=10.0.0.77, 172.22.200.103  | Debian 13 Trixie | m1.normal |
| 22a1dc8a-fc09-4cf8-9ce1-a62fe1b3e495 | servidornfs      | ACTIVE | Red de smesmej266=10.0.0.27, 172.22.200.198  | Debian 13 Trixie | m1.normal |
+--------------------------------------+------------------+--------+----------------------------------------------+------------------+-----------+
```

Hay 7 máquinas. servidornfs será el servidor y, en principio, las otras 6 serán clientes. Compruebo que puedo entrar por SSH a cada una y que tengo sudo:

```
$ for ip in 172.22.201.52 172.22.201.117 172.22.200.84 172.22.200.142 172.22.201.0; do ssh debian@$ip 'hostname; cat /etc/debian_version; sudo -n true && echo sudo-ok'; done
dns3
13.8
sudo-ok
debian@172.22.201.117: Permission denied (publickey).
cliente-sergio
13.8
sudo-ok
dns2
13.8
sudo-ok
dns1
13.8
sudo-ok
```

> **Nota sobre maquina1:** maquina1 la creé con un cloud-init (*user-data*) propio que no crea el usuario por defecto `debian`. Por eso no puedo entrar por SSH: con `debian` me da `Permission denied (publickey)` y con `root` me sale el mensaje `Please login as the user "NONE" rather than the user "root".`. En el log de consola (`openstack console log show maquina1`) se ve que cloud-init termina bien pero no instala la clave para ningún usuario. Como no tengo acceso a esta máquina, la he dejado fuera de la práctica y los clientes son las otras cinco.

servidornfs y clientenfs también responden (Debian 13.8). Me fijo en que el nombre de máquina (`hostname`) de las DNS es más corto que el nombre de la instancia (dns1, dns2, dns3). Esto importa después, porque es el nombre que sale en los logs.

También miro cómo están los discos de servidornfs para no tocar lo que ya tengo del NFS:

```
$ lsblk
NAME                MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda                 254:0    0   10G  0 disk
├─vda1              254:1    0  9.9G  0 part /
├─vda14             254:14   0    3M  0 part
└─vda15             254:15   0  124M  0 part /boot/efi
vdb                 254:16   0    2G  0 disk
└─vg--nfs-lv--datos 253:0    0    2G  0 lvm  /srv/nfs
```

`vdb` es el volumen del NFS, que no voy a tocar.

# Paso 1: Creo el volumen vol-logs y lo asocio a servidornfs

Creo con el cliente de OpenStack un volumen nuevo de 1 GB solo para los logs. Así, si los clientes mandan muchos logs, se llena este volumen y no el disco del sistema.

```
$ openstack volume create --size 1 vol-logs
+---------------------+------------------------------------------------------------------+
| Field               | Value                                                            |
+---------------------+------------------------------------------------------------------+
| attachments         | []                                                               |
| availability_zone   | nova                                                             |
| bootable            | false                                                            |
| created_at          | 2026-12-01T07:49:56.609843                                       |
| id                  | 32ffe66f-932c-4a3c-918d-3f29a958fbdf                             |
| name                | vol-logs                                                         |
| size                | 1                                                                |
| status              | creating                                                         |
| type                | lvmdriver-1                                                      |
...
+---------------------+------------------------------------------------------------------+
```

Cuando el volumen está en estado `available`, lo asocio a servidornfs:

```
$ openstack server add volume servidornfs vol-logs
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| ID                    | 32ffe66f-932c-4a3c-918d-3f29a958fbdf |
| Server ID             | 22a1dc8a-fc09-4cf8-9ce1-a62fe1b3e495 |
| Volume ID             | 32ffe66f-932c-4a3c-918d-3f29a958fbdf |
| Device                | /dev/vdc                             |
| Tag                   | None                                 |
| Delete On Termination | False                                |
+-----------------------+--------------------------------------+
```

Compruebo que está en uso y que dentro de la máquina aparece un disco nuevo, `vdc`, de 1 GB:

```
$ openstack volume list
+--------------------------------------+------------+-----------+------+--------------------------------------+
| ID                                   | Name       | Status    | Size | Attached to                          |
+--------------------------------------+------------+-----------+------+--------------------------------------+
| 32ffe66f-932c-4a3c-918d-3f29a958fbdf | vol-logs   | in-use    |    1 | Attached to servidornfs on /dev/vdc  |
| 189e017c-5b87-452d-a131-4105eb39d7b4 | vol-nfs    | in-use    |    2 | Attached to servidornfs on /dev/vdb  |
...

debian@servidornfs:~$ lsblk /dev/vdc
NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
vdc  254:32   0   1G  0 disk
```

Para estar seguro de que `vdc` es mi volumen, miro su identificador. Coincide con el principio del id de vol-logs (`32ffe66f-932c-4a3c-9...`):

```
debian@servidornfs:~$ ls -l /dev/disk/by-id/ | grep vdc
lrwxrwxrwx 1 root root  9 Dec  1 07:50 virtio-32ffe66f-932c-4a3c-9 -> ../../vdc
```

Captura de mi terminal con la lista de volúmenes: `vol-logs` (1 GB) en `/dev/vdc` y `vol-nfs` en `/dev/vdb`, los dos en servidornfs:

![openstack volume list desde mi PC](./imagenes/journald-remote/01-volume-list.png)

# Paso 2: Creo el LVM (vg-logs / lv-logs) y lo formateo en ext4

Dentro de servidornfs uso el disco nuevo `/dev/vdc` para LVM: lo marco como volumen físico, creo el grupo `vg-logs` y dentro un volumen lógico `lv-logs` que ocupa todo el espacio. Después le doy formato ext4.

```
debian@servidornfs:~$ sudo pvcreate /dev/vdc
  Physical volume "/dev/vdc" successfully created.
debian@servidornfs:~$ sudo vgcreate vg-logs /dev/vdc
  Volume group "vg-logs" successfully created
debian@servidornfs:~$ sudo lvcreate -l 100%FREE -n lv-logs vg-logs
  Logical volume "lv-logs" created.
debian@servidornfs:~$ sudo mkfs.ext4 -L logs /dev/vg-logs/lv-logs
mke2fs 1.47.2 (1-Jan-2025)
Creating filesystem with 261120 4k blocks and 65280 inodes
Filesystem UUID: 66278eeb-cfb2-4311-9a4c-8c207c82b391
Superblock backups stored on blocks:
	32768, 98304, 163840, 229376

Allocating group tables: done
Writing inode tables: done
Creating journal (4096 blocks): done
Writing superblocks and filesystem accounting information: done
```

Compruebo que el grupo nuevo está junto al del NFS y que este sigue igual:

```
debian@servidornfs:~$ sudo vgs
  VG      #PV #LV #SN Attr   VSize    VFree
  vg-logs   1   1   0 wz--n- 1020.00m    0
  vg-nfs    1   1   0 wz--n-   <2.00g    0
debian@servidornfs:~$ sudo lvs
  LV       VG      Attr       LSize    Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lv-logs  vg-logs -wi-a----- 1020.00m
  lv-datos vg-nfs  -wi-ao----   <2.00g
```

En la captura se ven los dos discos del servidor, cada uno con su volumen lógico y su punto de montaje:

![lsblk y lvs en servidornfs](./imagenes/journald-remote/04-servidor-lvm.png)

# Paso 3: Monto el volumen con una unidad .mount de systemd

Igual que hice con el NFS, no uso `/etc/fstab`. Creo una unidad `.mount` de systemd. El nombre del fichero tiene que coincidir con la ruta donde se monta, y para sacarlo uso `systemd-escape`:

```
debian@servidornfs:~$ systemd-escape -p --suffix=mount /var/log/journal/remote
var-log-journal-remote.mount
```

Fichero `/etc/systemd/system/var-log-journal-remote.mount`:

```ini
[Unit]
Description=Volumen LVM para los logs recibidos con systemd-journal-remote

[Mount]
What=/dev/vg-logs/lv-logs
Where=/var/log/journal/remote
Type=ext4
Options=defaults

[Install]
WantedBy=multi-user.target
```

La carpeta `/var/log/journal/remote` todavía no existía, pero systemd la crea sola al montar. Recargo systemd, activo la unidad para que se monte en cada arranque y la arranco ya:

```
debian@servidornfs:~$ sudo systemctl daemon-reload
debian@servidornfs:~$ sudo systemctl enable --now var-log-journal-remote.mount
Created symlink '/etc/systemd/system/multi-user.target.wants/var-log-journal-remote.mount' → '/etc/systemd/system/var-log-journal-remote.mount'.
debian@servidornfs:~$ systemctl status var-log-journal-remote.mount
● var-log-journal-remote.mount - Volumen LVM para los logs recibidos con systemd-journal-remote
     Loaded: loaded (/etc/systemd/system/var-log-journal-remote.mount; enabled; preset: enabled)
     Active: active (mounted) since Tue 2026-12-01 07:51:27 UTC; 47ms ago
      Where: /var/log/journal/remote
       What: /dev/mapper/vg--logs-lv--logs
...
debian@servidornfs:~$ df -h /var/log/journal/remote
Filesystem                     Size  Used Avail Use% Mounted on
/dev/mapper/vg--logs-lv--logs  986M  276K  919M   1% /var/log/journal/remote
```

Ya tengo casi 1 GB solo para los logs remotos. Ahora mismo la carpeta es de root; los permisos los arreglo cuando instale el paquete, que es el que crea el usuario `systemd-journal-remote`.

Captura de la unidad de montaje y de `findmnt`, que confirma que el volumen LVM está montado en `/var/log/journal/remote`:

![Unidad .mount y findmnt en servidornfs](./imagenes/journald-remote/05-servidor-montaje.png)

# Paso 4: Abro el puerto 19532 en el grupo de seguridad

Los clientes mandan los logs al puerto TCP 19532 del servidor. Añado una regla al grupo de seguridad `default` que solo deja entrar ese puerto desde la red interna (10.0.0.0/24), no desde fuera:

```
$ openstack security group rule create --ingress --protocol tcp --dst-port 19532 \
    --remote-ip 10.0.0.0/24 --description "journald remote (practica logs)" default
+-------------------------+--------------------------------------+
| Field                   | Value                                |
+-------------------------+--------------------------------------+
| belongs_to_default_sg   | True                                 |
| created_at              | 2026-12-01T07:51:44Z                 |
| description             | journald remote (practica logs)      |
| direction               | ingress                              |
| ether_type              | IPv4                                 |
| id                      | bd4e2c8b-c65e-4231-88cb-e47d759d2e8b |
| port_range_max          | 19532                                |
| port_range_min          | 19532                                |
| protocol                | tcp                                  |
| remote_ip_prefix        | 10.0.0.0/24                          |
| security_group_id       | da891bc7-e263-4f9f-ad1b-a3088ec3bcff |
...
+-------------------------+--------------------------------------+
```

Compruebo que la regla está en el grupo:

```
$ openstack security group rule list default --ingress --protocol tcp
+--------------------------------------+-------------+-----------+---------------+-------------+-----------+-----------------------+----------------------+
| ID                                   | IP Protocol | Ethertype | IP Range      | Port Range  | Direction | Remote Security Group | Remote Address Group |
+--------------------------------------+-------------+-----------+---------------+-------------+-----------+-----------------------+----------------------+
| 46c890fd-5bd6-4960-8230-53f4c504c1ca | tcp         | IPv4      | 172.22.0.0/16 | 2049:2049   | ingress   | None                  | None                 |
| 472c749b-cc3d-4cb0-841a-434b01b58218 | tcp         | IPv4      | 0.0.0.0/0     | 22:22       | ingress   | None                  | None                 |
| 5554fe66-1c82-476b-aef9-fe69dc1e6dab | tcp         | IPv4      | 0.0.0.0/0     | 80:80       | ingress   | None                  | None                 |
| 9908e1ca-e00e-421c-bb97-01e9e783c4a6 | tcp         | IPv4      | 0.0.0.0/0     | 53:53       | ingress   | None                  | None                 |
| af45f0c2-2a13-4ac1-b1ef-84ce131a835b | tcp         | IPv4      | 10.0.0.0/24   | 2049:2049   | ingress   | None                  | None                 |
| bd4e2c8b-c65e-4231-88cb-e47d759d2e8b | tcp         | IPv4      | 10.0.0.0/24   | 19532:19532 | ingress   | None                  | None                 |
+--------------------------------------+-------------+-----------+---------------+-------------+-----------+-----------------------+----------------------+
```

Nota: el grupo `default` de OpenStack ya trae de serie una regla que deja pasar todo el tráfico entre máquinas del mismo grupo (la que tiene `Remote Security Group` = el propio grupo). Por eso, en mi escenario, la conexión funcionaría también sin esta regla. Aun así la dejo puesta, porque así queda claro qué puerto hace falta y sigue funcionando si alguna máquina cambia de grupo.

Así se ve la regla en Horizon:

![Regla del puerto 19532 en Horizon](./imagenes/journald-remote/03-regla-19532.png)

# Paso 5: Instalo y configuro systemd-journal-remote en servidornfs

## 5.1 Instalación

```
debian@servidornfs:~$ sudo apt update
debian@servidornfs:~$ sudo apt install -y systemd-journal-remote
...
Setting up libmicrohttpd12t64:amd64 (1.0.1-4) ...
Setting up systemd-journal-remote (257.13-1~deb13u1) ...
Creating group 'systemd-journal-remote' with GID 987.
Creating user 'systemd-journal-remote' (systemd Journal Remote) with UID 987 and GID 987.
```

El paquete crea el usuario `systemd-journal-remote`, que es con el que funciona el servicio. Las unidades quedan instaladas pero desactivadas:

```
debian@servidornfs:~$ systemctl list-unit-files "systemd-journal-*"
UNIT FILE                              STATE    PRESET
systemd-journal-catalog-update.service static   -
systemd-journal-flush.service          static   -
systemd-journal-gatewayd.service       indirect disabled
systemd-journal-remote.service         indirect disabled
systemd-journal-upload.service         disabled disabled
systemd-journal-gatewayd.socket        disabled disabled
systemd-journal-remote.socket          disabled disabled
```

## 5.2 Miro cómo viene el servicio

```
debian@servidornfs:~$ systemctl cat systemd-journal-remote.service
[Unit]
Description=Journal Remote Sink Service
Documentation=man:systemd-journal-remote(8) man:journal-remote.conf(5)
Requires=systemd-journal-remote.socket

[Service]
ExecStart=/usr/lib/systemd/systemd-journal-remote --listen-https=-3 --output=/var/log/journal/remote/
...
User=systemd-journal-remote
...
debian@servidornfs:~$ systemctl cat systemd-journal-remote.socket
[Unit]
Description=Journal Remote Sink Socket

[Socket]
ListenStream=19532
```

El socket escucha en el 19532, pero el servicio viene preparado para HTTPS (`--listen-https`), que necesita certificados. En esta práctica uso HTTP, así que tengo que cambiar la línea `ExecStart`. `-3` quiere decir que el servicio usa la conexión que le pasa el socket de systemd.

## 5.3 Drop-in para escuchar por HTTP y esperar al montaje

No toco el fichero original del paquete, porque se perdería al actualizar. Creo un *drop-in*, que es un fichero que añade o cambia solo algunas líneas de la unidad.

```
debian@servidornfs:~$ sudo mkdir -p /etc/systemd/system/systemd-journal-remote.service.d
```

Fichero `/etc/systemd/system/systemd-journal-remote.service.d/override.conf`:

```ini
[Unit]
RequiresMountsFor=/var/log/journal/remote

[Service]
ExecStart=
ExecStart=/usr/lib/systemd/systemd-journal-remote --listen-http=-3 --output=/var/log/journal/remote/
```

- `ExecStart=` vacío borra el comando original. Si no lo pongo, systemd da error porque un servicio normal no puede tener dos `ExecStart`.
- La segunda `ExecStart=` es el comando nuevo, con `--listen-http`.
- `RequiresMountsFor=` hace que el servicio necesite el montaje del volumen y arranque después. Así nunca escribe los logs en el disco del sistema por error.

## 5.4 Permisos de la carpeta

El servicio no funciona como root, sino como el usuario `systemd-journal-remote`, así que la carpeta donde guarda los logs (que es la raíz del volumen) tiene que ser suya:

```
debian@servidornfs:~$ sudo chown systemd-journal-remote:systemd-journal-remote /var/log/journal/remote
debian@servidornfs:~$ sudo chmod 2755 /var/log/journal/remote
debian@servidornfs:~$ ls -ld /var/log/journal/remote
drwxr-sr-x 3 systemd-journal-remote systemd-journal-remote 4096 Dec  1 07:51 /var/log/journal/remote
```

## 5.5 Activo el socket

Recargo systemd y activo el socket. El servicio no hace falta activarlo: el socket lo arranca solo cuando llega la primera conexión.

```
debian@servidornfs:~$ sudo systemctl daemon-reload
debian@servidornfs:~$ sudo systemctl enable --now systemd-journal-remote.socket
Created symlink '/etc/systemd/system/sockets.target.wants/systemd-journal-remote.socket' → '/usr/lib/systemd/system/systemd-journal-remote.socket'.
```

Compruebo que systemd ha cogido mi drop-in y que el servicio depende del montaje:

```
debian@servidornfs:~$ systemctl cat systemd-journal-remote.service | grep -E "^# /|ExecStart|RequiresMountsFor"
# /usr/lib/systemd/system/systemd-journal-remote.service
ExecStart=/usr/lib/systemd/systemd-journal-remote --listen-https=-3 --output=/var/log/journal/remote/
# /etc/systemd/system/systemd-journal-remote.service.d/override.conf
RequiresMountsFor=/var/log/journal/remote
ExecStart=
ExecStart=/usr/lib/systemd/systemd-journal-remote --listen-http=-3 --output=/var/log/journal/remote/
debian@servidornfs:~$ systemctl show systemd-journal-remote.service -p RequiresMountsFor
RequiresMountsFor=/var/log/journal/remote
```

Y que el puerto está escuchando:

```
debian@servidornfs:~$ systemctl status systemd-journal-remote.socket
● systemd-journal-remote.socket - Journal Remote Sink Socket
     Loaded: loaded (/usr/lib/systemd/system/systemd-journal-remote.socket; enabled; preset: disabled)
     Active: active (listening) since Tue 2026-12-01 07:52:16 UTC; 67ms ago
   Triggers: ● systemd-journal-remote.service
     Listen: [::]:19532 (Stream)
...
debian@servidornfs:~$ sudo ss -tlnp | grep 19532
LISTEN 0      4096               *:19532            *:*    users:(("systemd",pid=1,fd=77))
```

De momento quien escucha es `systemd` (pid 1), porque todavía no ha llegado ninguna conexión.

Captura del drop-in y del servicio funcionando. Se ve que lo arranca el socket (*TriggeredBy*) y que usa mi `override.conf`:

![Drop-in y estado de systemd-journal-remote](./imagenes/journald-remote/06-servidor-servicio.png)

# Paso 6: Configuro los clientes (systemd-journal-upload)

En cada cliente instalo el mismo paquete, `systemd-journal-remote`, porque es el que trae también `systemd-journal-upload`. Explico los pasos con clientenfs y luego los repito igual en el resto.

## 6.1 Instalación en clientenfs

```
debian@clientenfs:~$ sudo apt update
debian@clientenfs:~$ sudo apt install -y systemd-journal-remote
...
Setting up libmicrohttpd12t64:amd64 (1.0.1-4) ...
Setting up systemd-journal-remote (257.13-1~deb13u1) ...
Creating group 'systemd-journal-remote' with GID 987.
Creating user 'systemd-journal-remote' (systemd Journal Remote) with UID 987 and GID 987.
```

## 6.2 Configuro la dirección del servidor

El fichero `/etc/systemd/journal-upload.conf` viene con todo comentado. Solo hay que poner la URL del servidor: la IP interna de servidornfs y el puerto 19532, por HTTP. Descomento la línea `URL=` y le pongo la dirección:

```
debian@clientenfs:~$ sudo sed -i "s|^# URL=.*|URL=http://10.0.0.27:19532|" /etc/systemd/journal-upload.conf
```

La sección `[Upload]` queda así (las líneas de certificados se quedan comentadas porque no uso HTTPS):

```ini
[Upload]
URL=http://10.0.0.27:19532
# ServerKeyFile=/etc/ssl/private/journal-upload.pem
# ServerCertificateFile=/etc/ssl/certs/journal-upload.pem
# TrustedCertificateFile=/etc/ssl/ca/trusted.pem
```

## 6.3 Activo el servicio

```
debian@clientenfs:~$ sudo systemctl enable --now systemd-journal-upload.service
Created symlink '/etc/systemd/system/multi-user.target.wants/systemd-journal-upload.service' → '/usr/lib/systemd/system/systemd-journal-upload.service'.
debian@clientenfs:~$ systemctl status systemd-journal-upload
● systemd-journal-upload.service - Journal Remote Upload Service
     Loaded: loaded (/usr/lib/systemd/system/systemd-journal-upload.service; enabled; preset: disabled)
     Active: active (running) since Tue 2026-12-01 07:53:06 UTC; 3s ago
       Docs: man:systemd-journal-upload(8)
   Main PID: 11530 (systemd-journal)
     Status: "Processing input..."
     CGroup: /system.slice/systemd-journal-upload.service
             └─11530 /usr/lib/systemd/systemd-journal-upload --save-state

Dec 01 07:53:06 clientenfs systemd[1]: Started systemd-journal-upload.service - Journal Remote Upload Service.
debian@clientenfs:~$ ss -tn | grep 19532
ESTAB 0      0          10.0.0.77:56662    10.0.0.27:19532
```

El servicio arranca con `--save-state`: guarda por dónde se ha quedado enviando y, si se corta, sigue desde ahí. Esto lo compruebo luego en las pruebas.

En el servidor, al llegar la primera conexión, el socket arranca el servicio `systemd-journal-remote` y se ve que está usando mi drop-in:

```
debian@servidornfs:~$ systemctl status systemd-journal-remote.service
● systemd-journal-remote.service - Journal Remote Sink Service
     Loaded: loaded (/usr/lib/systemd/system/systemd-journal-remote.service; indirect; preset: disabled)
    Drop-In: /etc/systemd/system/systemd-journal-remote.service.d
             └─override.conf
     Active: active (running) since Tue 2026-12-01 07:53:06 UTC; 4s ago
TriggeredBy: ● systemd-journal-remote.socket
   Main PID: 12231 (systemd-journal)
     Status: "Processing requests..."
```

Captura de la configuración del cliente en clientenfs: la URL del servidor, el drop-in que añadí después (ver "Problemas encontrados") y el servicio en marcha:

![Configuración de systemd-journal-upload en clientenfs](./imagenes/journald-remote/09-cliente-config.png)

## 6.4 Repito lo mismo en el resto de clientes

Hago exactamente lo mismo (instalar, poner la `URL=` y activar el servicio) en cliente-sergio, dns1, dns2 y dns3 con un bucle desde mi PC:

```
sergio@Sergio-PC:~$ for ip in 172.22.200.84 172.22.201.0 172.22.200.142 172.22.201.52; do
  ssh debian@$ip 'hostname
    sudo apt-get update -q >/dev/null
    sudo apt-get install -y systemd-journal-remote | grep "Setting up systemd"
    sudo sed -i "s|^# URL=.*|URL=http://10.0.0.27:19532|" /etc/systemd/journal-upload.conf
    grep "^URL" /etc/systemd/journal-upload.conf
    sudo systemctl enable --now systemd-journal-upload.service
    systemctl is-active systemd-journal-upload
    ss -tn | grep 19532'
done
cliente-sergio
Setting up systemd-journal-remote (257.13-1~deb13u1) ...
URL=http://10.0.0.27:19532
Created symlink '/etc/systemd/system/multi-user.target.wants/systemd-journal-upload.service' → '/usr/lib/systemd/system/systemd-journal-upload.service'.
active
ESTAB 0      0         10.0.0.110:43578    10.0.0.27:19532
dns1
Setting up systemd-journal-remote (257.13-1~deb13u1) ...
URL=http://10.0.0.27:19532
Created symlink '/etc/systemd/system/multi-user.target.wants/systemd-journal-upload.service' → '/usr/lib/systemd/system/systemd-journal-upload.service'.
active
ESTAB 0      0         10.0.0.237:33184    10.0.0.27:19532
dns2
Setting up systemd-journal-remote (257.13-1~deb13u1) ...
URL=http://10.0.0.27:19532
Created symlink '/etc/systemd/system/multi-user.target.wants/systemd-journal-upload.service' → '/usr/lib/systemd/system/systemd-journal-upload.service'.
active
ESTAB 0      0         10.0.0.114:48388    10.0.0.27:19532
dns3
Setting up systemd-journal-remote (257.13-1~deb13u1) ...
URL=http://10.0.0.27:19532
Created symlink '/etc/systemd/system/multi-user.target.wants/systemd-journal-upload.service' → '/usr/lib/systemd/system/systemd-journal-upload.service'.
active
ESTAB 0      0         10.0.0.211:39248    10.0.0.27:19532
```

Todos dicen `active` y tienen la conexión con el servidor establecida.

# Pruebas

## Prueba 1: el servidor escucha en el 19532 y tiene las conexiones de los clientes

```
debian@servidornfs:~$ sudo ss -tlnp | grep 19532
LISTEN 0      4096               *:19532            *:*    users:(("systemd-journal",pid=12231,fd=3),("systemd",pid=1,fd=77))

debian@servidornfs:~$ sudo ss -tnp | grep 19532
ESTAB 0      0      [::ffff:10.0.0.27]:19532 [::ffff:10.0.0.237]:33184 users:(("systemd-journal",pid=12231,fd=13))
ESTAB 0      0      [::ffff:10.0.0.27]:19532 [::ffff:10.0.0.114]:48388 users:(("systemd-journal",pid=12231,fd=14))
ESTAB 0      0      [::ffff:10.0.0.27]:19532 [::ffff:10.0.0.211]:39248 users:(("systemd-journal",pid=12231,fd=15))
ESTAB 0      0      [::ffff:10.0.0.27]:19532  [::ffff:10.0.0.77]:56662 users:(("systemd-journal",pid=12231,fd=11))
ESTAB 0      0      [::ffff:10.0.0.27]:19532 [::ffff:10.0.0.110]:43578 users:(("systemd-journal",pid=12231,fd=12))
```

El puerto está en escucha y hay una conexión `ESTAB` (establecida) por cada cliente: clientenfs (10.0.0.77), cliente-sergio (.110), dns2 (.114), dns3 (.211) y dns1 (.237). Ahora el socket lo comparten systemd y el proceso `systemd-journal-remote`, que ya se ha arrancado.

Captura del servidor con el puerto escuchando y las conexiones de los clientes:

![ss en servidornfs](./imagenes/journald-remote/07-servidor-conexiones.png)

## Prueba 2: mando un mensaje con logger y lo veo en el servidor

En clientenfs escribo un mensaje en el log con la etiqueta `prueba-logs`:

```
debian@clientenfs:~$ logger -t prueba-logs "Hola desde clientenfs"
debian@clientenfs:~$ journalctl -t prueba-logs
Dec 01 07:54:40 clientenfs prueba-logs[11571]: Hola desde clientenfs
```

En el servidor lo busco en la carpeta de logs remotos con `-D`:

```
debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ -t prueba-logs
Dec 01 07:54:40 clientenfs prueba-logs[11571]: Hola desde clientenfs
```

Ha llegado al momento. Si lo miro con `-o verbose` se ven los campos que lo identifican: de qué máquina viene y cómo se generó:

```
debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ -t prueba-logs -o verbose | grep -E "_HOSTNAME|MESSAGE=|_MACHINE_ID|_TRANSPORT"
    _MACHINE_ID=7252b1bde4fe41189ad50f7601031a54
    _TRANSPORT=syslog
    _HOSTNAME=clientenfs
    MESSAGE=Hola desde clientenfs
```

Lo he repetido en directo para la captura: a la izquierda el servidor con `journalctl -f` (va mostrando los logs según llegan) y a la derecha clientenfs. En cuanto ejecuto `logger`, el mensaje aparece en el servidor:

![Prueba en vivo: servidor a la izquierda, clientenfs a la derecha](./imagenes/journald-remote/10-prueba-en-vivo.png)

## Prueba 3: un fichero por cada máquina

```
debian@servidornfs:~$ sudo ls -l /var/log/journal/remote/
total 40996
drwx------ 2 root                   root                     16384 Dec  1 07:51 lost+found
-rw-r----- 1 systemd-journal-remote systemd-journal-remote 8388608 Dec  1 07:53 remote-10.0.0.110.journal
-rw-r----- 1 systemd-journal-remote systemd-journal-remote 8388608 Dec  1 07:54 remote-10.0.0.114.journal
-rw-r----- 1 systemd-journal-remote systemd-journal-remote 8388608 Dec  1 07:54 remote-10.0.0.211.journal
-rw-r----- 1 systemd-journal-remote systemd-journal-remote 8388608 Dec  1 07:53 remote-10.0.0.237.journal
-rw-r----- 1 systemd-journal-remote systemd-journal-remote 8388608 Dec  1 07:54 remote-10.0.0.77.journal
```

systemd-journal-remote crea un fichero por cada cliente y le pone de nombre la IP desde la que se conecta. Los ficheros son del usuario `systemd-journal-remote`, así que los permisos que puse en el paso 5.4 están bien. `lost+found` es una carpeta normal de ext4.

Captura de la carpeta: un fichero por cada cliente, con el nombre de su IP, y todos son del usuario `systemd-journal-remote`:

![Un fichero de journal por cada máquina](./imagenes/journald-remote/08-servidor-ficheros.png)

## Prueba 4: filtro por máquina con _HOSTNAME

Primero miro qué nombres de máquina hay en los logs recibidos:

```
debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ -F _HOSTNAME
dns2
dns2-sergio-org
localhost
cliente-sergio
clientenfs
dns3
dns3-informatica
dns1
dns1-sergio
```

Salen algunos nombres más de los que esperaba (`localhost`, `dns1-sergio`...). Esto pasa porque la primera vez cada cliente envía todo su journal desde el principio, y las DNS se llamaban de otra forma antes de que les cambiara el nombre. Es decir, también tengo los logs antiguos de cada máquina.

Filtro solo los de clientenfs:

```
debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ _HOSTNAME=clientenfs -n 8
Dec 01 07:54:51 clientenfs systemd-logind[548]: Removed session 15.
Dec 01 07:54:51 clientenfs systemd[1]: user@1000.service: Deactivated successfully.
Dec 01 07:54:51 clientenfs systemd[1]: Stopped user@1000.service - User Manager for UID 1000.
Dec 01 07:54:51 clientenfs systemd[1]: Stopping user-runtime-dir@1000.service - User Runtime Directory /run/user/1000...
Dec 01 07:54:51 clientenfs systemd[1]: run-user-1000.mount: Deactivated successfully.
Dec 01 07:54:51 clientenfs systemd[1]: user-runtime-dir@1000.service: Deactivated successfully.
Dec 01 07:54:51 clientenfs systemd[1]: Stopped user-runtime-dir@1000.service - User Runtime Directory /run/user/1000.
Dec 01 07:54:51 clientenfs systemd[1]: Removed slice user-1000.slice - User Slice of UID 1000.
```

Son los mensajes de cuando cerré mi sesión SSH en clientenfs.

## Prueba 5: eventos "reales" (login SSH fallido y reinicio de un servicio)

Desde mi PC intento entrar en clientenfs con un usuario que no existe:

```
sergio@Sergio-PC:~$ ssh hacker@172.22.200.103
hacker@172.22.200.103: Permission denied (publickey).
```

Y en clientenfs reinicio un servicio, por ejemplo el de la hora:

```
debian@clientenfs:~$ sudo systemctl restart systemd-timesyncd
```

Las dos cosas aparecen en el servidor:

```
debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ _HOSTNAME=clientenfs --since "-3min" | grep -iE "hacker|invalid"
Dec 01 07:54:53 clientenfs sshd-session[11580]: Invalid user hacker from 100.64.0.33 port 60794
Dec 01 07:54:53 clientenfs sshd-session[11580]: Connection closed by invalid user hacker 100.64.0.33 port 60794 [preauth]

debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ _HOSTNAME=clientenfs -u systemd-timesyncd --since "-1min"
Dec 01 07:55:02 clientenfs systemd[1]: Stopping systemd-timesyncd.service - Network Time Synchronization...
Dec 01 07:55:02 clientenfs systemd[1]: systemd-timesyncd.service: Deactivated successfully.
Dec 01 07:55:02 clientenfs systemd[1]: Stopped systemd-timesyncd.service - Network Time Synchronization.
Dec 01 07:55:02 clientenfs systemd[1]: systemd-timesyncd.service: Consumed 6.930s CPU time, 2.5M memory peak.
Dec 01 07:55:02 clientenfs systemd[1]: Starting systemd-timesyncd.service - Network Time Synchronization...
Dec 01 07:55:02 clientenfs systemd[1]: Started systemd-timesyncd.service - Network Time Synchronization.
Dec 01 07:55:02 clientenfs systemd-timesyncd[11620]: Contacted time server 172.233.111.111:123 (0.debian.pool.ntp.org).
Dec 01 07:55:02 clientenfs systemd-timesyncd[11620]: Initial clock synchronization to Tue 2026-12-01 07:55:02.366446 UTC.
```

Esto es justo para lo que sirve la práctica: desde el servidor puedo ver los intentos de entrada a las otras máquinas sin tener que entrar en ellas. La IP 100.64.0.33 es la que ve la instancia cuando me conecto desde fuera por la IP flotante.

También funcionan los filtros normales de journalctl, como `-u` para ver solo una unidad.

Capturas de la prueba repetida: el intento de entrada desde mi PC y lo que llega al servidor en ese momento:

![Intento de entrar con el usuario hacker desde mi PC](./imagenes/journald-remote/11b-ssh-fallido-pc.png)


![El intento aparece en el servidor](./imagenes/journald-remote/11a-ssh-fallido-servidor.png)

## Prueba 6: reinicio el cliente

Apunto el identificador de arranque (boot id) de clientenfs y lo reinicio:

```
debian@clientenfs:~$ cat /proc/sys/kernel/random/boot_id
042286b7-75c0-47a3-8255-e90ec0ff004e
debian@clientenfs:~$ sudo systemctl reboot
```

Cuando vuelve, el servicio de envío ha arrancado solo y está conectado al servidor:

```
debian@clientenfs:~$ cat /proc/sys/kernel/random/boot_id
b4888036-6e0d-4776-96d1-3f435d2a1a92
debian@clientenfs:~$ uptime
 07:56:01 up 0 min,  1 user,  load average: 0.44, 0.13, 0.05
debian@clientenfs:~$ systemctl status systemd-journal-upload
● systemd-journal-upload.service - Journal Remote Upload Service
     Loaded: loaded (/usr/lib/systemd/system/systemd-journal-upload.service; enabled; preset: disabled)
     Active: active (running) since Tue 2026-12-01 07:55:29 UTC; 32s ago
   Main PID: 545 (systemd-journal)
     Status: "Processing input..."
debian@clientenfs:~$ ss -tn | grep 19532
ESTAB 0      0          10.0.0.77:35956    10.0.0.27:19532
debian@clientenfs:~$ logger -t prueba-logs "Hola desde clientenfs despues de reiniciar"
```

En el servidor miro los arranques que hay en el fichero de clientenfs. El último (0) es el arranque nuevo, y el anterior (-1) es el que tenía antes de reiniciar:

```
debian@servidornfs:~$ sudo journalctl --file /var/log/journal/remote/remote-10.0.0.77.journal --list-boots | tail -3
 -2 34c59fdc91384f46a051cf81c5a35296 Tue 2026-11-17 07:47:26 UTC Thu 2026-11-19 17:21:36 UTC
 -1 042286b775c047a38255e90ec0ff004e Thu 2026-11-19 17:21:43 UTC Tue 2026-12-01 07:55:17 UTC
  0 b48880366e0d477696d13f435d2a1a92 Tue 2026-12-01 07:55:24 UTC Tue 2026-12-01 07:56:12 UTC
```

Han llegado los mensajes del arranque, desde el primero del kernel:

```
debian@servidornfs:~$ sudo journalctl --file /var/log/journal/remote/remote-10.0.0.77.journal -b 0 | head -3
Dec 01 07:55:24 clientenfs kernel: Linux version 6.12.118+deb13-amd64 (debian-kernel@lists.debian.org) (x86_64-linux-gnu-gcc-14 (Debian 14.2.0-19) 14.2.0, GNU ld (GNU Binutils for Debian) 2.44) #1 SMP PREEMPT_DYNAMIC Debian 6.12.118-1 (2026-11-20)
Dec 01 07:55:24 clientenfs kernel: Command line: BOOT_IMAGE=/boot/vmlinuz-6.12.118+deb13-amd64 root=PARTUUID=7e2db7bc-0c0f-4819-b417-a3e6bd798ec5 ro console=tty0 console=ttyS0,115200 earlyprintk=ttyS0,115200 consoleblank=0
Dec 01 07:55:24 clientenfs kernel: BIOS-provided physical RAM map:
debian@servidornfs:~$ sudo journalctl --file /var/log/journal/remote/remote-10.0.0.77.journal -b 0 | grep -E "Started systemd-journal-upload|Reached target multi-user"
Dec 01 07:55:29 clientenfs systemd[1]: Started systemd-journal-upload.service - Journal Remote Upload Service.
Dec 01 07:55:29 clientenfs systemd[1]: Reached target multi-user.target - Multi-User System.
```

Me llama la atención que los mensajes del kernel son de antes de que arrancara el servicio de envío (07:55:24 frente a 07:55:29). Llegan porque el servicio no envía "en directo", sino que lee el journal guardado en el disco del cliente, así que manda también lo que pasó antes de arrancar.

Lo mismo pasa con el apagado. Los últimos mensajes del arranque anterior son de después de parar el servicio de envío, y aun así están en el servidor, porque se mandaron al volver a arrancar:

```
debian@servidornfs:~$ sudo journalctl --file /var/log/journal/remote/remote-10.0.0.77.journal -b -1 | grep "systemd-journal-upload"
Dec 01 07:55:15 clientenfs systemd[1]: Stopping systemd-journal-upload.service - Journal Remote Upload Service...
Dec 01 07:55:16 clientenfs systemd[1]: Stopped systemd-journal-upload.service - Journal Remote Upload Service.
debian@servidornfs:~$ sudo journalctl --file /var/log/journal/remote/remote-10.0.0.77.journal -b -1 | tail -5
Dec 01 07:55:16 clientenfs systemd[1]: Shutting down.
Dec 01 07:55:17 clientenfs systemd-shutdown[1]: Syncing filesystems and block devices.
Dec 01 07:55:17 clientenfs systemd-shutdown[1]: Sending SIGTERM to remaining processes...
Dec 01 07:55:17 clientenfs systemd-journald[2770]: Received SIGTERM from PID 1 (systemd-shutdow).
Dec 01 07:55:17 clientenfs systemd-journald[2770]: Journal stopped
```

## Prueba 7: paro el servidor y compruebo que llegan los mensajes pendientes

Paro en servidornfs el socket y el servicio. Tengo que parar los dos, porque si solo paro el servicio el socket lo vuelve a arrancar con la siguiente conexión.

```
debian@servidornfs:~$ sudo systemctl stop systemd-journal-remote.socket systemd-journal-remote.service
debian@servidornfs:~$ systemctl is-active systemd-journal-remote.socket systemd-journal-remote.service
inactive
inactive
debian@servidornfs:~$ sudo ss -tlnp | grep 19532 || echo "nadie escucha en 19532"
nadie escucha en 19532
```

Con el servidor parado genero tres mensajes en clientenfs:

```
debian@clientenfs:~$ for i in 1 2 3; do logger -t prueba-logs "Prueba 2: mensaje $i con el servidor parado"; done
```

La primera vez que hice esta prueba el cliente se quedó roto y no se recuperó solo (lo explico en "Problemas encontrados y solución"). Lo que pongo aquí es la prueba repetida con el problema ya arreglado. Mientras el servidor está parado, el cliente falla al conectar, espera unos segundos y lo vuelve a intentar:

```
debian@clientenfs:~$ journalctl -u systemd-journal-upload --since "-25s" | tail -6
Dec 01 07:59:04 clientenfs systemd[1]: Started systemd-journal-upload.service - Journal Remote Upload Service.
Dec 01 07:59:04 clientenfs systemd-journal-upload[883]: Upload to http://10.0.0.27:19532/upload failed: Failed to connect to 10.0.0.27 port 19532 after 0 ms: Could not connect to server
Dec 01 07:59:04 clientenfs systemd[1]: systemd-journal-upload.service: Main process exited, code=exited, status=1/FAILURE
Dec 01 07:59:04 clientenfs systemd[1]: systemd-journal-upload.service: Failed with result 'exit-code'.
Dec 01 07:59:13 clientenfs systemd[1]: systemd-journal-upload.service: Scheduled restart job, restart counter is at 3.
Dec 01 07:59:13 clientenfs systemd[1]: Started systemd-journal-upload.service - Journal Remote Upload Service.
```

En el servidor todavía no están (el último mensaje de la etiqueta es uno anterior):

```
debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ -t prueba-logs | tail -1
Dec 01 07:56:32 clientenfs prueba-logs[671]: Mensaje 3 con el servidor parado
```

Vuelvo a arrancar el socket y espero un poco sin tocar el cliente:

```
debian@servidornfs:~$ sudo systemctl start systemd-journal-remote.socket
```

El cliente se ha vuelto a conectar él solo y los tres mensajes que estaban pendientes han llegado:

```
debian@clientenfs:~$ ss -tn | grep 19532
ESTAB 0      0          10.0.0.77:37070    10.0.0.27:19532

debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ -t prueba-logs | tail -4
Dec 01 07:56:32 clientenfs prueba-logs[671]: Mensaje 3 con el servidor parado
Dec 01 07:58:53 clientenfs prueba-logs[875]: Prueba 2: mensaje 1 con el servidor parado
Dec 01 07:58:53 clientenfs prueba-logs[876]: Prueba 2: mensaje 2 con el servidor parado
Dec 01 07:58:53 clientenfs prueba-logs[877]: Prueba 2: mensaje 3 con el servidor parado
```

Los mensajes conservan la hora en la que se generaron (07:58:53), no la hora en la que llegaron. No se pierde nada porque el cliente guarda por dónde se quedó (`--save-state`).

## Prueba 8: reinicio el servidor

Antes de reiniciar miro cuántas líneas de log tengo guardadas:

```
debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ -q | wc -l
12275
debian@servidornfs:~$ sudo systemctl reboot
```

Cuando vuelve, el volumen está montado, el socket escucha y el NFS sigue funcionando:

```
debian@servidornfs:~$ uptime
 08:01:36 up 0 min,  1 user,  load average: 0.16, 0.06, 0.02
debian@servidornfs:~$ systemctl status var-log-journal-remote.mount
● var-log-journal-remote.mount - Volumen LVM para los logs recibidos con systemd-journal-remote
     Loaded: loaded (/etc/systemd/system/var-log-journal-remote.mount; enabled; preset: enabled)
     Active: active (mounted) since Tue 2026-12-01 08:00:56 UTC; 39s ago
      Where: /var/log/journal/remote
       What: /dev/mapper/vg--logs-lv--logs
debian@servidornfs:~$ findmnt /var/log/journal/remote
TARGET                  SOURCE                        FSTYPE OPTIONS
/var/log/journal/remote /dev/mapper/vg--logs-lv--logs ext4   rw,relatime
debian@servidornfs:~$ systemctl is-active systemd-journal-remote.socket
active
debian@servidornfs:~$ sudo ss -tlnp | grep 19532
LISTEN 0      4096               *:19532            *:*    users:(("systemd",pid=1,fd=101))
debian@servidornfs:~$ systemctl is-active srv-nfs.mount nfs-server
active
active
```

En el log de arranque del servidor se ve el orden: primero se monta el volumen y después arranca el servicio que recibe los logs.

```
debian@servidornfs:~$ journalctl -b | grep -E "var-log-journal-remote.mount|systemd-journal-remote"
Dec 01 08:00:56 servidornfs systemd[1]: Mounting var-log-journal-remote.mount - Volumen LVM para los logs recibidos con systemd-journal-remote...
Dec 01 08:00:56 servidornfs systemd[1]: Mounted var-log-journal-remote.mount - Volumen LVM para los logs recibidos con systemd-journal-remote.
Dec 01 08:01:00 servidornfs systemd[1]: Listening on systemd-journal-remote.socket - Journal Remote Sink Socket.
Dec 01 08:01:42 servidornfs systemd[1]: Started systemd-journal-remote.service - Journal Remote Sink Service.
```

Genero un mensaje en cada cliente y compruebo que llegan todos y que los antiguos (los de las pruebas anteriores) siguen ahí:

```
sergio@Sergio-PC:~$ ssh debian@172.22.200.103 'logger -t prueba-logs "Hola despues de reiniciar el servidor"'
sergio@Sergio-PC:~$ for ip in 172.22.200.84 172.22.201.0 172.22.200.142 172.22.201.52; do
  ssh debian@$ip 'logger -t prueba-logs "Hola desde $(hostname) tras reiniciar el servidor"'; done

debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ -t prueba-logs
Dec 01 07:54:40 clientenfs prueba-logs[11571]: Hola desde clientenfs
-- Boot fce6378a36d64d8cb98d0dc2396b09d3 --
Dec 01 08:01:52 dns3 prueba-logs[19136]: Hola desde dns3 tras reiniciar el servidor
-- Boot b48880366e0d477696d13f435d2a1a92 --
Dec 01 07:56:01 clientenfs prueba-logs[627]: Hola desde clientenfs despues de reiniciar
Dec 01 07:56:32 clientenfs prueba-logs[668]: Mensaje 1 con el servidor parado
Dec 01 07:56:32 clientenfs prueba-logs[669]: Mensaje 2 con el servidor parado
Dec 01 07:56:32 clientenfs prueba-logs[671]: Mensaje 3 con el servidor parado
Dec 01 07:58:53 clientenfs prueba-logs[875]: Prueba 2: mensaje 1 con el servidor parado
Dec 01 07:58:53 clientenfs prueba-logs[876]: Prueba 2: mensaje 2 con el servidor parado
Dec 01 07:58:53 clientenfs prueba-logs[877]: Prueba 2: mensaje 3 con el servidor parado
Dec 01 08:01:42 clientenfs prueba-logs[965]: Hola despues de reiniciar el servidor
-- Boot 702ee601e9b54c9f815eabb684a18436 --
Dec 01 08:01:46 cliente-sergio prueba-logs[21501]: Hola desde cliente-sergio tras reiniciar el servidor
-- Boot 0bda9671b3f34289bd3b8306e2650533 --
Dec 01 08:01:48 dns1 prueba-logs[22872]: Hola desde dns1 tras reiniciar el servidor
-- Boot 1f26e38b445042a586592b8374fac8f2 --
Dec 01 08:01:50 dns2 prueba-logs[21625]: Hola desde dns2 tras reiniciar el servidor
```

Están todos los mensajes, los de antes del reinicio y los de después, de las cinco máquinas. Las líneas `-- Boot ... --` separan arranques distintos (de cada máquina). Por eso el orden no es del todo por hora: journalctl agrupa por arranque.

Las cinco conexiones vuelven a estar establecidas y el volumen apenas está usado:

```
debian@servidornfs:~$ sudo ss -tnp | grep 19532
ESTAB 0      0      [::ffff:10.0.0.27]:19532 [::ffff:10.0.0.211]:38800 users:(("systemd-journal",pid=714,fd=15))
ESTAB 0      0      [::ffff:10.0.0.27]:19532 [::ffff:10.0.0.237]:33792 users:(("systemd-journal",pid=714,fd=13))
ESTAB 0      0      [::ffff:10.0.0.27]:19532 [::ffff:10.0.0.114]:50748 users:(("systemd-journal",pid=714,fd=14))
ESTAB 0      0      [::ffff:10.0.0.27]:19532 [::ffff:10.0.0.110]:35268 users:(("systemd-journal",pid=714,fd=12))
ESTAB 0      0      [::ffff:10.0.0.27]:19532  [::ffff:10.0.0.77]:57952 users:(("systemd-journal",pid=714,fd=11))
debian@servidornfs:~$ df -h /var/log/journal/remote
Filesystem                     Size  Used Avail Use% Mounted on
/dev/mapper/vg--logs-lv--logs  986M   41M  879M   5% /var/log/journal/remote
```

# Comprobación final con capturas

Después de terminar la práctica borré las instancias del DNS (dns1, dns2 y dns3), cliente-sergio y maquina1, porque ya no las necesitaba. Ahora en el proyecto solo quedan servidornfs y clientenfs:

```
sergio@Sergio-PC:~$ openstack server list
+---------------------+-------------+--------+---------------------+------------------+-----------+
| ID                  | Name        | Status | Networks            | Image            | Flavor    |
+---------------------+-------------+--------+---------------------+------------------+-----------+
| 7252b1bd-e4fe-4118- | clientenfs  | ACTIVE | Red de smesmej266=1 | Debian 13 Trixie | m1.normal |
| 9ad5-0f7601031a54   |             |        | 0.0.0.77,           |                  |           |
|                     |             |        | 172.22.200.103      |                  |           |
| 22a1dc8a-fc09-4cf8- | servidornfs | ACTIVE | Red de smesmej266=1 | Debian 13 Trixie | m1.normal |
| 9ce1-a62fe1b3e495   |             |        | 0.0.0.27,           |                  |           |
|                     |             |        | 172.22.200.198      |                  |           |
+---------------------+-------------+--------+---------------------+------------------+-----------+
```

Por eso las capturas de este documento las hice al final solo con clientenfs como cliente. Aun así, en la captura del `ss` siguen saliendo las conexiones de las máquinas borradas. Las borré de golpe y el servidor no se enteró de que se habían cerrado, así que esas conexiones se quedan ahí hasta que caducan.

Lo bueno de tener los logs centralizados es que **los logs de las máquinas que ya no existen siguen guardados en el servidor**. Puedo consultarlos aunque las máquinas ya no estén:


![Logs de dns2 y cliente-sergio, que ya no existen](./imagenes/journald-remote/12-logs-maquinas-borradas.png)

# Problemas encontrados y solución

## Problema 1: el cliente deja de enviar si el servidor está caído un rato

**Qué pasó:** en la prueba 7, la primera vez, paré el servidor y generé logs en clientenfs. El servicio `systemd-journal-upload` intentó conectar, falló, systemd lo reinició 5 veces en unos segundos y luego lo dejó en estado `failed`:

```
Dec 01 07:56:32 clientenfs systemd-journal-upload[545]: Upload to http://10.0.0.27:19532/upload failed: Failed to connect to 10.0.0.27 port 19532 after 0 ms: Could not connect to server
Dec 01 07:56:32 clientenfs systemd[1]: systemd-journal-upload.service: Main process exited, code=exited, status=1/FAILURE
Dec 01 07:56:32 clientenfs systemd[1]: systemd-journal-upload.service: Scheduled restart job, restart counter is at 1.
...
Dec 01 07:56:38 clientenfs systemd[1]: systemd-journal-upload.service: Scheduled restart job, restart counter is at 6.
Dec 01 07:56:38 clientenfs systemd[1]: systemd-journal-upload.service: Start request repeated too quickly.
Dec 01 07:56:38 clientenfs systemd[1]: systemd-journal-upload.service: Failed with result 'exit-code'.
Dec 01 07:56:38 clientenfs systemd[1]: Failed to start systemd-journal-upload.service - Journal Remote Upload Service.
```

Volví a arrancar el servidor, esperé un minuto y el cliente seguía parado, sin conexión. Los mensajes no llegaban:

```
debian@clientenfs:~$ systemctl status systemd-journal-upload | grep Active
     Active: failed (Result: exit-code) since Tue 2026-12-01 07:56:38 UTC; 1min 12s ago
debian@clientenfs:~$ ss -tn | grep 19532 || echo "sin conexion"
sin conexion
```

**Por qué pasa:** el servicio del paquete tiene `Restart=on-failure`. Empieza reintentando cada 100 ms y va subiendo la espera poco a poco hasta 1 minuto. Pero systemd tiene un límite por defecto de 5 arranques en 10 segundos, y se llega a ese límite mucho antes de que la espera crezca. Al pasarse del límite, systemd deja de intentarlo para siempre:

```
debian@clientenfs:~$ systemctl show systemd-journal-upload -p Restart -p RestartUSec -p RestartSteps -p RestartMaxDelayUSec -p StartLimitIntervalUSec -p StartLimitBurst
Restart=on-failure
RestartUSec=100ms
RestartSteps=10
RestartMaxDelayUSec=1min
StartLimitIntervalUSec=10s
StartLimitBurst=5
```

En los otros clientes no pasó porque no generaron logs mientras el servidor estaba parado, así que no intentaron enviar nada. Pero les puede pasar igual en cualquier momento, por ejemplo mientras el servidor se reinicia.

**Solución:** en todos los clientes he creado un drop-in para el servicio de envío que quita el límite de arranques y hace que siempre lo vuelva a intentar, empezando cada 5 segundos.

Fichero `/etc/systemd/system/systemd-journal-upload.service.d/override.conf`:

```ini
[Unit]
StartLimitIntervalSec=0

[Service]
Restart=always
RestartSec=5s
```

Lo apliqué en los cinco clientes y limpié el estado `failed`:

```
sergio@Sergio-PC:~$ for ip in 172.22.200.103 172.22.200.84 172.22.201.0 172.22.200.142 172.22.201.52; do
  ssh debian@$ip '... (creo el fichero de arriba) ...
    sudo systemctl daemon-reload
    sudo systemctl reset-failed systemd-journal-upload
    sudo systemctl restart systemd-journal-upload
    echo "$(hostname): $(systemctl is-active systemd-journal-upload) $(systemctl show systemd-journal-upload -p StartLimitIntervalUSec -p Restart -p RestartUSec | tr "\n" " ")"'
done
clientenfs: active Restart=always RestartUSec=5s StartLimitIntervalUSec=0
cliente-sergio: active Restart=always RestartUSec=5s StartLimitIntervalUSec=0
dns1: active Restart=always RestartUSec=5s StartLimitIntervalUSec=0
dns2: active Restart=always RestartUSec=5s StartLimitIntervalUSec=0
dns3: active Restart=always RestartUSec=5s StartLimitIntervalUSec=0
```

Nada más reiniciar el servicio, los tres mensajes que se habían quedado pendientes llegaron al servidor:

```
debian@servidornfs:~$ sudo journalctl -D /var/log/journal/remote/ -t prueba-logs
...
Dec 01 07:56:32 clientenfs prueba-logs[668]: Mensaje 1 con el servidor parado
Dec 01 07:56:32 clientenfs prueba-logs[669]: Mensaje 2 con el servidor parado
Dec 01 07:56:32 clientenfs prueba-logs[671]: Mensaje 3 con el servidor parado
```

Después repetí la prueba entera (la que sale en la prueba 7) y el cliente ya se recupera solo cuando el servidor vuelve. La prueba 8 (reiniciar el servidor) también funciona gracias a este arreglo.

# Conclusión

He montado un sistema de logs centralizado solo con herramientas de systemd. servidornfs recibe por HTTP, en el puerto 19532, el journal de las otras cinco máquinas del proyecto (todas menos maquina1, a la que no tengo acceso), y guarda un fichero por cada una. Desde ahí puedo buscar cualquier cosa con `journalctl -D` y los filtros de siempre (`-t`, `-u`, `_HOSTNAME=`...) sin tener que entrar máquina por máquina.

Los logs van a un volumen propio con LVM y montado con una unidad `.mount`, así que no pueden llenar el disco del sistema. Además, el servicio no arranca hasta que el volumen está montado. Las pruebas demuestran que no se pierden mensajes: si se reinicia un cliente o el servidor, o si el servidor se para un rato, los clientes mandan después todo lo que tenían pendiente.

Lo que más he aprendido es el problema del límite de reinicios de systemd: con la configuración que trae el paquete, un cliente que intenta enviar mientras el servidor está caído deja de intentarlo para siempre. Con un drop-in pequeño se arregla.

Para usarlo en un entorno real habría que mejorar dos cosas: usar HTTPS con certificados (ahora los logs van sin cifrar por la red interna) y fijar en `/etc/systemd/journal-remote.conf` cuánto espacio pueden ocupar como máximo los logs recibidos.
