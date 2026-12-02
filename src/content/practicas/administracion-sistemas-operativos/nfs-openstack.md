---
title: "Práctica: Servidor NFS en OpenStack"
author: "Sergio Mesa"
subject: "Administración de Sistemas Operativos"
description: "Servidor NFS en una instancia Debian 13 de OpenStack con volumen LVM, red con systemd-networkd y montaje y automontaje con systemd."
date: 2026-11-24
pdf: "administracion-sistemas-operativos/nfs-openstack.pdf"
tags:
  - NFS
  - OpenStack
  - LVM
  - systemd
---

# Introducción

En esta práctica he montado en el OpenStack del instituto un servidor NFS sobre una instancia Debian 13. El servidor tiene un volumen de 2 GB gestionado con LVM, la red la gestiona systemd-networkd y tanto el volumen como los clientes se montan con unidades de montaje y automontaje de systemd (sin usar `/etc/fstab`).

El escenario es este:

```
                 Red interna del proyecto (10.0.0.0/24)
  +---------------------------+          +---------------------------+
  | servidornfs               |          | clientenfs                |
  | 10.0.0.27                 |<-- NFS --| 10.0.0.77                 |
  | flotante 172.22.200.198   |          | flotante 172.22.200.103   |
  | volumen 2 GB -> LVM       |          | /mnt/nfs (automontaje)    |
  | /srv/nfs (automontaje)    |          +---------------------------+
  +-------------+-------------+
                | NFS (IP flotante / túnel SSH)
                v
      Mi equipo (portátil del aula)
      /mnt/openstack y /mnt/tunel
```

![Instancias servidornfs y clientenfs en OpenStack](./imagenes/nfs-openstack/00-instancias-openstack.png)

# Volumen y grupo de seguridad

## Volumen de 2 GB

Desde Horizon creé el volumen `vol-nfs` de 2 GB y lo asocié a `servidornfs`. Dentro de la instancia aparece como `/dev/vdb`.

![Asociar el volumen a servidornfs](./imagenes/nfs-openstack/01a-asociar-volumen.png)

![Volumen en uso en /dev/vdb](./imagenes/nfs-openstack/01b-volumen-asociado.png)

## Reglas del grupo de seguridad

NFSv4 solo usa el puerto **2049/TCP**, así que en el grupo de seguridad `default` abrí ese puerto para la red interna del proyecto (`10.0.0.0/24`) y para la red del centro, donde está el equipo del aula (`172.22.0.0/16`).

![Regla para la red interna](./imagenes/nfs-openstack/02a-regla-red-interna.png)

![Regla para la red del aula](./imagenes/nfs-openstack/02b-regla-aula.png)

![Reglas del puerto 2049](./imagenes/nfs-openstack/02c-reglas-2049.png)

# Red gestionada por systemd-networkd

Al mirar la red vi que ya la llevaba systemd-networkd, pero "de rebote": cloud-init escribe un fichero de netplan, y netplan genera la configuración de networkd en `/run`. La carpeta `/etc/systemd/network` estaba vacía.

```
root@servidornfs:~# networkctl status ens3
                Network File: /run/systemd/network/10-netplan-ens3.network
root@servidornfs:~# ls /etc/netplan /run/systemd/network /etc/systemd/network
/etc/netplan:
50-cloud-init.yaml

/etc/systemd/network:

/run/systemd/network:
10-netplan-ens3.link  10-netplan-ens3.network
```

Para que la red la gestione systemd-networkd directamente, hice esto:

1. Crear mi propio fichero `/etc/systemd/network/10-ens3.network`:

```
[Match]
Name=ens3

[Network]
DHCP=ipv4

[Link]
MTUBytes=1442
```

El MTU de 1442 es el que usa la red de OpenStack (venía así en netplan). Con uno más grande las conexiones se pueden quedar colgadas.

2. Decirle a cloud-init que no toque la red, en `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`:

```
network: {config: disabled}
```

3. Quitar el fichero de netplan (lo moví a `/root` por si acaso) y reiniciar.

Despues del reinicio la red se configura con mi fichero, `/run/systemd/network` está vacío y hay salida a internet:

```
debian@servidornfs:~$ networkctl status ens3
● 2: ens3
                Network File: /etc/systemd/network/10-ens3.network
                       State: routable (configured)
                         MTU: 1442 (min: 68, max: 1442)
                     Address: 10.0.0.27 (DHCPv4 via 10.0.0.1)
                     Gateway: 10.0.0.1
                         DNS: 172.22.0.1
debian@servidornfs:~$ ls /run/systemd/network
debian@servidornfs:~$ ping -c 3 1.1.1.1
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

# Volumen con LVM

Instalé `lvm2` y convertí el volumen en un volumen lógico:

```
apt install lvm2
pvcreate /dev/vdb
vgcreate vg-nfs /dev/vdb
lvcreate -l 100%FREE -n lv-datos vg-nfs
mkfs.ext4 /dev/vg-nfs/lv-datos
```

![pvs, vgs, lvs y lsblk](./imagenes/nfs-openstack/04-lvm-pvs-vgs-lvs-lsblk.png)

# Montaje y automontaje del volumen con systemd

En vez de `/etc/fstab` uso dos unidades de systemd. El nombre de la unidad tiene que coincidir con la ruta: `/srv/nfs` es `srv-nfs`.

`/etc/systemd/system/srv-nfs.mount`:

```
[Unit]
Description=Volumen LVM para la exportacion NFS

[Mount]
What=/dev/vg-nfs/lv-datos
Where=/srv/nfs
Type=ext4
Options=defaults

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/srv-nfs.automount`:

```
[Unit]
Description=Automontaje del volumen LVM en /srv/nfs

[Automount]
Where=/srv/nfs

[Install]
WantedBy=multi-user.target
```

```
mkdir -p /srv/nfs
systemctl daemon-reload
systemctl enable --now srv-nfs.automount
systemctl enable srv-nfs.mount
```

Al principio en `/srv/nfs` solo hay un `autofs` (está vigilado pero sin montar). En cuanto entro en la carpeta, systemd monta el volumen solo:

![Automontaje del volumen en el servidor](./imagenes/nfs-openstack/05-automount-servidor.png)

# Servidor NFS

Instalé `nfs-kernel-server` y añadí un *drop-in* para que el servicio NFS espere a que esté montado el volumen. Si no, al arrancar podría exportar la carpeta vacía. Fichero `/etc/systemd/system/nfs-server.service.d/montaje.conf`:

```
[Unit]
RequiresMountsFor=/srv/nfs
```

Por defecto NFS convierte al root de los clientes en un usuario sin permisos (`root_squash`), así que hice dueño de la carpeta al UID 1000, que es el usuario normal de las máquinas:

```
chown 1000:1000 /srv/nfs
```

Y la exportación en `/etc/exports`:

```
/srv/nfs 10.0.0.0/24(rw,sync,no_subtree_check) 172.22.0.0/16(rw,sync,no_subtree_check)
```

![exportfs -v](./imagenes/nfs-openstack/06a-exportfs.png)

![El servidor escucha en el puerto 2049](./imagenes/nfs-openstack/06b-puerto-2049.png)

Al reiniciar el servicio sale el aviso `nfsdctl: lockd configuration failure`. No afecta, porque lockd es el sistema de bloqueos de NFSv3 y yo uso NFSv4, que los lleva integrados. El servicio arranca bien.

# Cliente en la red interna (clientenfs)

En `clientenfs` instalé `nfs-common` y creé las unidades para montar la exportación en `/mnt/nfs`.

`/etc/systemd/system/mnt-nfs.mount`:

```
[Unit]
Description=Exportacion NFS de servidornfs
Wants=network-online.target
After=network-online.target

[Mount]
What=10.0.0.27:/srv/nfs
Where=/mnt/nfs
Type=nfs
Options=_netdev,vers=4.2
```

`/etc/systemd/system/mnt-nfs.automount`:

```
[Unit]
Description=Automontaje de la exportacion NFS

[Automount]
Where=/mnt/nfs
TimeoutIdleSec=60

[Install]
WantedBy=multi-user.target
```

La `.mount` no lleva `[Install]` porque la arranca el automontaje. Con `TimeoutIdleSec=60`, si nadie usa la carpeta en un minuto, se desmonta sola.

Al entrar en `/mnt/nfs` se monta la exportación (NFS 4.2) y se ve el fichero que creé en el servidor:

![Automontaje en clientenfs](./imagenes/nfs-openstack/07-cliente-automount.png)

Pasado un minuto sin usarla se desmonta y vuelve a quedar solo el `autofs`:

![Desmontaje automático tras 60 segundos](./imagenes/nfs-openstack/08-cliente-desmontado-idle.png)

También se puede escribir. El fichero aparece en el servidor con dueño `debian`:

![Escribo desde el cliente](./imagenes/nfs-openstack/09a-cliente-escribe.png)

![El fichero llega al servidor](./imagenes/nfs-openstack/09b-servidor-ve-fichero-cliente.png)

# Cliente en mi equipo del aula

## Unidades para la conexión directa

En mi portátil creé las mismas unidades, pero apuntando a la IP flotante del servidor, en `/mnt/openstack`. Son las que uso en clase, donde mi equipo tiene IP de la red `172.22.0.0/16`.

`/etc/systemd/system/mnt-openstack.mount`:

```
[Unit]
Description=Exportacion NFS de servidornfs en OpenStack
Wants=network-online.target
After=network-online.target

[Mount]
What=172.22.200.198:/srv/nfs
Where=/mnt/openstack
Type=nfs
Options=_netdev,vers=4.2
```

`/etc/systemd/system/mnt-openstack.automount`:

```
[Unit]
Description=Automontaje de la exportacion NFS de OpenStack

[Automount]
Where=/mnt/openstack
TimeoutIdleSec=60

[Install]
WantedBy=multi-user.target
```

## Problema: desde casa no llega el puerto 2049

La prueba la hice desde casa, conectado a la red del centro por Tailscale, y el `ls /mnt/openstack` se quedaba colgado. Lo fui comprobando asi:

- Con `who` en el servidor vi que desde casa llego con la IP de Tailscale `100.64.0.33`, no con una `172.22.x.x`. Añadí esa IP al grupo de seguridad y a `/etc/exports`, pero seguía igual.

![Exportación con la IP de Tailscale](./imagenes/nfs-openstack/10a-exports-tailscale.png)

- Con `nc` vi que el puerto 22 sí responde y el 2049 no:

```
sergio@Sergio-PC:~$ nc -zv -w 3 172.22.200.198 22
Connection to 172.22.200.198 22 port [tcp/ssh] succeeded!
sergio@Sergio-PC:~$ nc -zv -w 3 172.22.200.198 2049
nc: connect to 172.22.200.198 port 2049 (tcp) timed out: Operation now in progress
```

- Con `tcpdump -ni ens3 port 2049` en el servidor no aparecía nada, así que los paquetes ni siquiera llegaban a la instancia.
- Por último abrí un momento el 2049 a todo el mundo (`0.0.0.0/0`) y seguía sin llegar, así que el bloqueo no es de OpenStack. Es la red del centro, que desde Tailscale solo deja pasar algunos puertos, como el SSH. Después borré esa regla y la de Tailscale.

## Solución desde casa: NFS por un túnel SSH

Como el puerto 22 sí pasa, metí el NFS dentro de un túnel SSH. Mi equipo habla con `localhost:2049` y el SSH lo lleva hasta el servidor:

```
ssh -N -L 2049:127.0.0.1:2049 debian@172.22.200.198
```

![Túnel SSH abierto](./imagenes/nfs-openstack/10e-tunel-ssh.png)

En el servidor añadí a la exportación el acceso desde `127.0.0.1`, porque por el túnel la conexión le llega desde la propia máquina. Lleva `insecure` porque por defecto NFS solo acepta conexiones desde puertos menores de 1024, y las del túnel vienen de puertos altos:

```
/srv/nfs 10.0.0.0/24(rw,sync,no_subtree_check) 172.22.0.0/16(rw,sync,no_subtree_check) 127.0.0.1(rw,sync,no_subtree_check,insecure)
```

En mi equipo hice otra pareja de unidades para el túnel, en `/mnt/tunel`, y así no toco las de clase:

```
# /etc/systemd/system/mnt-tunel.mount
[Unit]
Description=Exportacion NFS de servidornfs por tunel SSH

[Mount]
What=localhost:/srv/nfs
Where=/mnt/tunel
Type=nfs
Options=_netdev,vers=4.2

# /etc/systemd/system/mnt-tunel.automount
[Unit]
Description=Automontaje de la exportacion NFS por tunel SSH

[Automount]
Where=/mnt/tunel
TimeoutIdleSec=60

[Install]
WantedBy=multi-user.target
```

Funciona igual que en `clientenfs`. Antes de entrar solo está el `autofs`, y al hacer `ls` se monta `localhost:/srv/nfs` por NFS 4.2. Veo los ficheros del servidor y del otro cliente y puedo escribir:

![Antes de acceder](./imagenes/nfs-openstack/10c-pc-findmnt-antes.png)

![Se monta al acceder y puedo escribir](./imagenes/nfs-openstack/10d-pc-ls-escribe-findmnt.png)

En el servidor aparece `aula.txt`. En mi portátil los ficheros salen con dueño `sergio` y en el servidor con dueño `debian`, porque NFS no mira el nombre sino el UID, y los dos son el 1000:

![exportfs con 127.0.0.1 y el fichero escrito desde mi equipo](./imagenes/nfs-openstack/10f-servidor-exports-aula.png)

## Prueba desde el aula sin VPN

Ya en clase, con el portátil conectado a la red del instituto, repetí la prueba con las unidades de conexión directa (`/mnt/openstack`), sin túnel ni VPN.

Primero comprobé que Tailscale estaba apagado y que mi equipo tiene IP de la red del centro (`172.22.6.6` en `br0`). También que el tráfico hacia la IP flotante del servidor sale por `br0` y no por la VPN:

![IP del portátil en la red del instituto y ruta por br0](./imagenes/nfs-openstack/13a-aula-ip-ruta.png)

Desde aquí el puerto 2049 sí responde, al contrario que desde casa:

![El puerto 2049 responde desde el aula](./imagenes/nfs-openstack/13b-aula-nc-2049.png)

El automontaje funciona igual que en los otros clientes. Al entrar en `/mnt/openstack` se monta `172.22.200.198:/srv/nfs` por NFS 4.2, veo todos los ficheros y puedo escribir `clase.txt`:

![Automontaje directo desde el aula](./imagenes/nfs-openstack/13c-aula-automount.png)

En el servidor se ve la conexión al puerto 2049 desde la IP de mi portátil (`172.22.6.6`), y el fichero que he escrito:

![Conexión desde el aula vista en el servidor](./imagenes/nfs-openstack/13d-servidor-conexion-aula.png)

La conexión viene desde un puerto bajo (el 923), por eso aquí no hace falta la opción `insecure`, que solo la necesitaba el túnel.

# Pruebas tras reiniciar

## Servidor

Después de reiniciar `servidornfs`, la red sigue con mi fichero de networkd, el volumen LVM se monta solo y el NFS arranca con su drop-in y exporta todo:

![Red tras el reinicio](./imagenes/nfs-openstack/11a-reinicio-red.png)

![Volumen montado tras el reinicio](./imagenes/nfs-openstack/11b-reinicio-montaje.png)

![NFS y exportaciones tras el reinicio](./imagenes/nfs-openstack/11c-reinicio-nfs.png)

## Cliente

Después de reiniciar `clientenfs`, el automontaje está activo. Al principio solo hay `autofs` y al acceder se monta el NFS con los tres ficheros, incluido el que escribí desde mi equipo:

![Cliente tras el reinicio](./imagenes/nfs-openstack/12-reinicio-cliente.png)

# Conclusión

Con esta práctica he visto que systemd puede encargarse de todo: la red con systemd-networkd, el montaje del volumen y los montajes NFS con unidades `.mount` y `.automount`, sin tocar `/etc/fstab`. Lo que mas me ha costado ha sido el acceso desde mi equipo. Las reglas de OpenStack estaban bien, pero la red del centro no deja pasar el puerto 2049 desde Tailscale, y lo he tenido que demostrar con `nc` y `tcpdump` antes de resolverlo con el túnel SSH. Ya en clase, desde la red `172.22.0.0/16` y sin VPN, he comprobado que mi equipo monta la exportación directamente con las unidades de `/mnt/openstack`.
