---
title: "Práctica: systemd-boot en Debian 13"
author: "Sergio Mesa"
subject: "Administración de Sistemas Operativos"
description: "Instalación de Debian 13 con systemd-boot en modo experto, cambio de GRUB por systemd-boot con Secure Boot y menú con Firmware y Shell EFI."
date: 2026-11-18
pdf: "administracion-sistemas-operativos/systemd-boot.pdf"
tags:
  - systemd-boot
  - UEFI
  - Secure Boot
  - Debian 13
---

# Introducción

En Debian 13 (Trixie) los desarrolladores han añadido la opción de instalar **systemd-boot** en lugar de GRUB, aunque de momento solo aparece si haces la instalación en **modo experto**. En esta práctica he hecho tres cosas:

1. Instalar un Debian 13 en modo experto directamente con systemd-boot y Secure Boot.
2. Coger un Debian 13 normal, que viene con GRUB, y cambiarlo por systemd-boot.
3. Dejar el menú de systemd-boot con tres opciones: Debian, acceso al firmware y la Shell EFI.

Todo lo he hecho con máquinas virtuales en KVM/virt-manager, con firmware UEFI (OVMF) y Secure Boot activado.

# Apartado 1: Instalación en modo experto con systemd-boot

## Creación de la máquina virtual

En virt-manager creé la VM `debian13-sdboot` con la ISO netinst de Debian 13, 2 GB de RAM, 2 CPUs y 20 GB de disco. Antes de instalar marqué "Personalizar configuración" y puse chipset **Q35** y el firmware **OVMF_CODE_4M.secboot.fd**, que es el UEFI con soporte de Secure Boot.

![VM con chipset Q35 y firmware UEFI con Secure Boot](./imagenes/systemd-boot/01-firmware-secboot.png)

## Instalación en modo experto

En el menú del instalador elegí *Advanced options → Expert install*. En este modo sale un menú principal con todos los pasos y los vas haciendo uno a uno.

![Menú principal del instalador en modo experto](./imagenes/systemd-boot/02-menu-modo-experto.png)

En el particionado usé el guiado con todo el disco. Lo importante es la primera partición, la **ESP** (partición de sistema EFI) de 1 GB, porque es ahí donde se instala systemd-boot y donde además se copian los kernels.

![Particionado: ESP de 1 GB, raíz ext4 e intercambio](./imagenes/systemd-boot/03-particionado-esp.png)

Algo importante: hay que decir que **sí** a usar una réplica en red. El paquete de systemd-boot no viene en la ISO netinst porque no es la opción por defecto, así que si no hay réplica la instalación falla al llegar al cargador de arranque.

![Usar una réplica en red: Sí](./imagenes/systemd-boot/04-replica-red.png)

Al final, en el menú principal aparecen tres opciones de cargador: GRUB, **systemd-boot** o continuar sin cargador. Elegí systemd-boot. Este paso no pregunta nada: lo instala y vuelve al menú.

![Opción "Instalar el cargador de arranque systemd-boot"](./imagenes/systemd-boot/05-menu-systemd-boot.png)

Antes de terminar abrí una shell del instalador para comprobar que se había instalado bien en la ESP:

![ESP: carpetas BOOT, Linux, debian y systemd; entradas de los dos kernels; shim en EFI/debian](./imagenes/systemd-boot/06-esp-entradas-shim.png)

- En `EFI/systemd` está systemd-boot.
- En `loader/entries` hay un fichero `.conf` por cada kernel (había dos porque se descargó uno más nuevo de la réplica).
- En `EFI/debian` está **shimx64.efi**, que es el programa firmado por Microsoft que permite arrancar con Secure Boot.

## Primer arranque

Al reiniciar se ve como el firmware carga el shim (`\EFI\debian\shimx64.efi`), el shim carga systemd-boot y este arranca el kernel directamente:

![Arranque: el firmware carga el shim y luego el kernel](./imagenes/systemd-boot/07a-arranque-shim.png)

No salió ningún menú. Por defecto systemd-boot tiene el menú **oculto** y arranca la primera entrada directamente. Para verlo puse `timeout 5` en `/boot/efi/loader/loader.conf`:

![loader.conf con timeout 5](./imagenes/systemd-boot/08-loader-conf.png)

![Menú de systemd-boot](./imagenes/systemd-boot/07-menu-systemd-boot.png)

El menú es muy simple: los dos kernels, "EFI Default Loader" y "Reboot Into Firmware Interface", que systemd-boot añade solo cuando el firmware lo permite.

## Familiarizándome con systemd-boot

La herramienta principal es `bootctl`. Con `bootctl status` se ve la versión (systemd-boot 257.13), dónde está instalado y las entradas de arranque de la placa:

![bootctl status](./imagenes/systemd-boot/09-bootctl-status.png)

Con `bootctl list` se ven las entradas del menú:

![bootctl list](./imagenes/systemd-boot/10-bootctl-list.png)

Cosas que me llamaron la atención:

- Cada entrada es un fichero de texto `.conf` (formato "Boot Loader Specification Type #1"). No hay un fichero grande que regenerar como `grub.cfg`.
- El kernel y el initrd se **copian a la ESP**, en `/boot/efi/<machine-id>/<versión>/`. Por eso la ESP tiene que ser más grande que con GRUB.
- Tiene "boot counting": el `+2` del nombre del fichero significa que le quedan 2 intentos; si un kernel nuevo falla al arrancar, se marca como malo.

## Problema: Secure Boot no estaba activado

Al comprobarlo vi que Secure Boot estaba desactivado y la plataforma en "Setup Mode":

![mokutil: SecureBoot disabled, Platform is in Setup Mode](./imagenes/systemd-boot/11-mokutil-setupmode.png)

El motivo es que virt-manager, aunque elegí el firmware *secboot*, le puso el almacén de variables `OVMF_VARS_4M.fd`, que está **vacío, sin claves**. Para que funcione hace falta `OVMF_VARS_4M.ms.fd`, que trae cargadas las claves de Microsoft (las que validan el shim).

Lo arreglé con `virsh edit debian13-sdboot`. Primero intenté cambiar solo la plantilla, pero libvirt daba el error *"Unable to find 'efi' firmware that is compatible with the current configuration"*, porque intenta elegir el firmware el solo. Al final quité `firmware='efi'` y el bloque `<firmware>` y dejé las rutas puestas a mano:

![Bloque <os> con el loader secboot y la plantilla .ms.fd](./imagenes/systemd-boot/12-xml-os-secureboot.png)

Despues arranqué con `sudo virsh start debian13-sdboot --reset-nvram` para que creara el almacén nuevo desde la plantilla. Ya sí:

![Secure Boot: enabled (user)](./imagenes/systemd-boot/13-secureboot-enabled.png)

Así queda Debian 13 arrancando con **Secure Boot** y **systemd-boot** (firmware → shim → systemd-boot → kernel).

# Apartado 2: Cambiar GRUB por systemd-boot

## Máquina de partida con GRUB

Creé otra VM, `debian13-grub`, igual que la anterior pero con una instalación **normal** (sin modo experto), que instala GRUB. También le activé Secure Boot igual que en el apartado 1.

![VM debian13-grub con firmware secboot](./imagenes/systemd-boot/14-vm-grub-firmware.png)

![Mismo particionado, ESP de 1 GB](./imagenes/systemd-boot/14b-particionado-grub.png)

![Menú de GRUB 2.12 (estado inicial)](./imagenes/systemd-boot/15-menu-grub.png)

Estado antes del cambio: Secure Boot activo y la entrada `debian` arranca el shim, que carga `grubx64.efi`.

![Estado inicial con GRUB](./imagenes/systemd-boot/16-grub-antes-efibootmgr.png)

Antes de tocar nada cloné la VM, por si acaso.

![Clon de seguridad de la VM](./imagenes/systemd-boot/16b-clon-vm-grub.png)

## Instalar systemd-boot

```
apt install systemd-boot systemd-boot-efi-amd64-signed
```

El segundo paquete es systemd-boot **firmado por Debian**, necesario para Secure Boot. Al instalarlo, Debian ejecuta solo `bootctl install`: crea las carpetas en la ESP, copia systemd-boot, genera las entradas de los kernels y crea una entrada EFI llamada "Linux Boot Manager".

![Instalación de systemd-boot](./imagenes/systemd-boot/17-apt-install-systemd-boot.png)

![bootctl status tras instalar](./imagenes/systemd-boot/18a-bootctl-status-tras-instalar.png)

![bootctl list: ya están las entradas de los dos kernels](./imagenes/systemd-boot/18b-bootctl-list-tras-instalar.png)

![Entradas EFI: Linux Boot Manager (0003) y debian (0002)](./imagenes/systemd-boot/18c-entries-efibootmgr-tras-instalar.png)

## Problema 1: la entrada "Linux Boot Manager" no sirve con Secure Boot

La entrada nueva arranca systemd-boot **directamente**. Ese fichero está firmado por Debian, pero el firmware solo se fía de Microsoft, así que con Secure Boot lo rechaza y salta a la siguiente entrada (shim → GRUB). Lo correcto es arrancar el **shim** y decirle que cargue systemd-boot en vez de GRUB. Creé una entrada nueva y borré la que no servía:

```
efibootmgr -c -d /dev/vda -p 1 -L "Debian systemd-boot" -l '\EFI\debian\shimx64.efi' -u '\EFI\systemd\systemd-bootx64.efi'
efibootmgr -b 0003 -B
```

![Entrada nueva: shim con argumento systemd-boot](./imagenes/systemd-boot/19-efibootmgr-shim-sdboot.png)

## Problema 2: seguía saliendo GRUB

Al reiniciar seguía apareciendo GRUB:

![Sigue saliendo GRUB](./imagenes/systemd-boot/20a-sigue-grub.png)

Con `efibootmgr -v` vi que sí arrancaba mi entrada (`BootCurrent: 0004`), así que el shim estaba ignorando el argumento:

![efibootmgr -v en la VM de GRUB](./imagenes/systemd-boot/20b-efibootmgr-v-grub.png)

Para saber por qué, miré la entrada que creó el instalador en la VM del apartado 1, que sí funciona:

![efibootmgr -v en la VM del apartado 1](./imagenes/systemd-boot/20c-efibootmgr-v-apartado1.png)

La diferencia es que la del instalador termina en `\0` (un carácter nulo, `00 00` en la línea `data`). Con `-u`, efibootmgr no lo añade y el shim no reconoce el argumento. Lo solucione creando el argumento en un fichero con el nulo al final y pasándoselo a efibootmgr con `-@`:

```
printf '\\EFI\\systemd\\systemd-bootx64.efi\0' | iconv -t UCS-2LE > /root/args.bin
efibootmgr -b 0004 -B
efibootmgr -c -d /dev/vda -p 1 -L "Debian systemd-boot" -l '\EFI\debian\shimx64.efi' -@ /root/args.bin
```

![Ahora la línea data termina en 00 00](./imagenes/systemd-boot/21-efibootmgr-args-nulo.png)

Y ya arrancó systemd-boot con Secure Boot:

![Menú de systemd-boot en la VM que tenía GRUB](./imagenes/systemd-boot/22-menu-sdboot-vm-grub.png)

## Quitar GRUB

Al intentar desinstalar GRUB, apt se niega porque `grub-efi-amd64-signed` es un paquete **protegido** (quitar el cargador de arranque suele dejar el sistema sin arrancar). Como ya había comprobado que arrancaba con systemd-boot, lo forcé. Lo importante es que **shim-signed no estaba en la lista**, porque sin él no funciona Secure Boot.

```
apt purge --allow-remove-essential grub-efi-amd64 grub-efi-amd64-signed grub-common
```

![Desinstalación de GRUB](./imagenes/systemd-boot/23-purge-grub.png)

Quedaron restos que copió `grub-install` y que el paquete no borra:

![Restos de GRUB en la ESP y entrada antigua](./imagenes/systemd-boot/24-esp-tras-purge.png)

Los limpié a mano (sin tocar los ficheros del shim):

```
rm /boot/efi/EFI/debian/grubx64.efi /boot/efi/EFI/debian/grub.cfg
rm -f /boot/efi/EFI/BOOT/grubx64.efi
efibootmgr -b 0002 -B
rm -rf /boot/grub
```

Estado final: en la ESP solo están el shim y systemd-boot, una única entrada de arranque y Secure Boot activo.

![Estado final del apartado 2](./imagenes/systemd-boot/25-final-apartado2.png)

## Ventajas y desventajas del cambio

**Ventajas**

- Es mucho **más sencillo**: cada entrada es un ficherito de texto en `loader/entries` que se lee y se edita a mano. No hay que ejecutar `update-grub` después de cada cambio.
- Es **más pequeño y rápido**: solo hace de menú y arranca el kernel; GRUB es casi un sistema operativo pequeño (con sus drivers de discos, sistemas de ficheros, etc.).
- Las entradas de los kernels se crean y se borran **solas** con `kernel-install` al instalar o quitar kernels.
- Trae cosas útiles de serie: entrada al firmware automática, contador de intentos de arranque (si un kernel nuevo falla se marca como malo) y control desde Linux con `bootctl` (entrada por defecto, timeout, arrancar una sola vez otra entrada...).
- Menos código en el arranque también es menos sitio para fallos de seguridad. GRUB ha tenido bastantes vulnerabilidades que afectan a Secure Boot.

**Desventajas**

- **Solo funciona con UEFI**. En equipos con BIOS antigua no vale.
- El kernel y el initrd van en la ESP, así que la ESP tiene que ser **más grande** (con 2 kernels ya ocupa bastante). Con GRUB basta una ESP pequeña.
- **No puede leer** particiones cifradas, LVM, btrfs, etc. Por eso los kernels tienen que estar en la ESP (FAT32).
- Tiene **menos opciones** que GRUB: no tiene temas, no detecta otros sistemas operativos con os-prober (aunque Windows lo detecta solo si está en la misma ESP)...
- En Debian todavía es **experimental**: solo sale en modo experto, y como he visto, con Secure Boot hay que pelearse un poco (entrada del shim, paquetes protegidos de GRUB, restos en la ESP). Hay menos documentación y menos gente que lo usa.

## Distribuciones que usan systemd-boot por defecto

- **Pop!\_OS** (System76): usa systemd-boot en UEFI desde la versión 18.04, junto con su herramienta `kernelstub`.
- **EndeavourOS**: desde finales de 2022 su instalador deja seleccionado systemd-boot por defecto (aunque deja elegir GRUB).
- **openSUSE Tumbleweed**: en 2026 ha cambiado a systemd-boot como cargador por defecto en las instalaciones nuevas.
- **Debian 13**: de momento solo como opción en el modo experto, GRUB sigue siendo el de por defecto.
- Otras como **Arch Linux** o **Fedora** lo tienen como opción, pero no por defecto.

# Apartado 3: Menú con Debian, Firmware y Shell EFI

Lo hice en la VM `debian13-grub`, que es la que pasó de GRUB a systemd-boot. Debian y el acceso al firmware ya salían en el menú; faltaba la **Shell EFI**.

El problema es que la Shell EFI de Debian (paquete `efi-shell-x64`) **no está firmada**, así que con Secure Boot no arranca. La solución es usar una **MOK** (*Machine Owner Key*): creo una clave mía, firmo la Shell con ella y doy de alta la clave en el shim para que se fíe de lo que yo firme.

## Crear la clave y firmar la Shell

```
apt install efi-shell-x64 sbsigntool
openssl req -new -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=Sergio Mesa MOK/" -keyout MOK.key -out MOK.crt
openssl x509 -in MOK.crt -outform DER -out MOK.cer
```

![Creación de la clave MOK](./imagenes/systemd-boot/26a-crear-mok.png)

```
mkdir /boot/efi/EFI/tools
sbsign --key MOK.key --cert MOK.crt --output /boot/efi/EFI/tools/shellx64.efi /usr/share/efi-shell-x64/shellx64.efi
sbverify --cert MOK.crt /boot/efi/EFI/tools/shellx64.efi
```

![Shell firmada: Signature verification OK](./imagenes/systemd-boot/26b-sbsign-sbverify.png)

## Entradas del menú

Creé la entrada de la Shell en `/boot/efi/loader/entries/shell-efi.conf` (con `sort-key` para que salga la última) y en `loader.conf` añadí `auto-firmware yes` para la entrada del firmware:

![shell-efi.conf y loader.conf](./imagenes/systemd-boot/27-shell-conf-loader-conf.png)

## Dar de alta la clave en el shim

Antes de añadir nada, el shim solo tenía la clave de Debian (por eso se fía de systemd-boot, que está firmado por Debian):

```
root@debiangrub:~# mokutil --list-enrolled
[key 1]
        Issuer: CN=Debian Secure Boot CA
        Subject: CN=Debian Secure Boot CA
```

Importé mi certificado. La primera vez la petición no se guardó bien y en la pantalla azul salió "Erase all stored keys in MokList?" (contesté **No**). Lo repetí y comprobé que quedaba pendiente:

```
root@debiangrub:~/mok# mokutil --import MOK.cer
root@debiangrub:~/mok# mokutil --list-new
[key 1]
SHA1 Fingerprint: 4c:98:5d:27:ad:45:95:18:f7:d6:be:bf:3c:fc:a3:72:b4:c1:c9:53
        Issuer: CN=Sergio Mesa MOK
        Subject: CN=Sergio Mesa MOK
```

Al reiniciar sale el **MokManager** (pantalla azul): *Enroll MOK → View key 0 → Continue → Yes →* contraseña *→ Reboot*.

![MokManager: Enroll MOK](./imagenes/systemd-boot/28b-mok-enroll.png)

![View key 0](./imagenes/systemd-boot/28c-mok-viewkey.png)

![Mi certificado (el fingerprint coincide con el de mokutil)](./imagenes/systemd-boot/28d-mok-certificado.png)

![Confirmar el alta](./imagenes/systemd-boot/28e-mok-yes.png)

![Reiniciar](./imagenes/systemd-boot/28f-mok-reboot.png)

## Resultado

Menú final con las tres opciones que pedía el enunciado:

![Menú final: Debian, Shell EFI y Reboot Into Firmware Interface](./imagenes/systemd-boot/29-menu-final-apartado3.png)

**Shell EFI**, arrancando con Secure Boot gracias a la firma. Con `map` se ven los discos; `FS0` es la ESP:

![Shell EFI funcionando](./imagenes/systemd-boot/30-shell-efi.png)

**Acceso al firmware** de la máquina virtual (OVMF):

![Firmware de la VM](./imagenes/systemd-boot/31-firmware.png)

Y desde Debian se ve que mi clave está dada de alta junto a la de Debian, y las cuatro entradas del menú:

![mokutil --list-enrolled y bootctl list](./imagenes/systemd-boot/32-mok-enrolled-bootctl-list.png)

# Conclusión

systemd-boot me ha parecido mucho más fácil de entender que GRUB: todo son ficheros de texto pequeños en la ESP y con `bootctl` se ve todo de un vistazo. Lo más complicado ha sido Secure Boot: que la VM tuviera de verdad las claves cargadas, que el shim cargara systemd-boot en vez de GRUB (el famoso `\0` del final) y firmar la Shell EFI con una clave propia. Se entiende por qué en Debian 13 todavía está solo en el modo experto, pero funciona bien y creo que irá a más.
