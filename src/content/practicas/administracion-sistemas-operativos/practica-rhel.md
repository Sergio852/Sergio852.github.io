---
title: "Fedora, CentOS Stream y RHEL"
subject: "Administración de Sistemas Operativos"
description: "Relación entre Fedora, CentOS Stream y RHEL, sus ciclos de vida, creación de la cuenta de desarrollador de Red Hat, instalación de RHEL en una máquina virtual KVM y su sistema de paquetería con dnf."
date: 2026-12-08
pdf: "administracion-sistemas-operativos/practica-rhel.pdf"
tags:
  - RHEL
  - Fedora
  - CentOS Stream
  - KVM
  - dnf
---

# Fedora, CentOS Stream y RHEL

**Alumno:** Sergio Mesa — 2º ASIR

## 1. Relación entre Fedora, CentOS Stream y RHEL

Los tres son de la misma "familia" y los tres están detrás de Red Hat, pero cada uno está en un punto distinto del camino que sigue el software hasta llegar a RHEL. Yo lo veo como una cadena de montaje:

```text
Fedora Rawhide  ->  Fedora  ->  CentOS Stream  ->  RHEL  ->  (AlmaLinux, Rocky...)
 (lo mas nuevo)   (estable,    (lo que sera la    (producto     (copias gratis
                  novedades)    siguiente RHEL)    de pago)       de RHEL)
```

- **Fedora** es donde se prueban las novedades. Es una distro de la comunidad (patrocinada por Red Hat) que lleva siempre las versiones más nuevas del kernel, GNOME, compiladores, etc. Por debajo tiene **Rawhide**, que es la versión en desarrollo continuo. Lo que funciona bien en Fedora es lo que luego acaba en RHEL.
- **CentOS Stream** sale de Fedora. Cada pocos años Red Hat coge una versión de Fedora, la "congela" y a partir de ahí crea un nuevo CentOS Stream (por ejemplo, CentOS Stream 10 salió de Fedora 40). CentOS Stream es la **siguiente versión menor de RHEL antes de que salga**: los arreglos y cambios entran primero en CentOS Stream y después pasan a RHEL. Por eso se dice que está "upstream" de RHEL (va por delante).
- **RHEL** es el producto final, el que usan las empresas. Es estable, está certificado y tiene soporte de pago y muchos años de actualizaciones.

Antes de 2021 era al revés: CentOS Linux era una copia de RHEL que salía después. Desde que existe CentOS Stream, CentOS va por delante de RHEL y las copias gratis de RHEL ahora son otras distros como AlmaLinux o Rocky Linux.

## 2. Ciclos de lanzamiento y soporte

### Fedora

- Saca una versión nueva cada **6 meses** más o menos (primavera y otoño).
- Cada versión tiene soporte hasta **un mes después de que salga la versión N+2**, o sea unos **13 meses**.
- **No tiene LTS.** Está pensada para ir actualizando a menudo.
- Ejemplo actual: Fedora 45 salió el 3 de noviembre de 2026 (con retraso, estaba prevista para octubre) y tiene soporte hasta el 24 de noviembre de 2027. Fedora 43 se queda sin soporte a principios de diciembre de 2026.

### CentOS Stream

- No tiene versiones menores como RHEL (10.1, 10.2...). Es **continua**: se va actualizando poco a poco.
- Sale una version mayor nueva mas o menos cada 3 años, un poco antes que la RHEL que le corresponde.
- Dura lo mismo que la fase de **soporte completo de su RHEL**, unos 5 años. **Tampoco es LTS** de verdad.

| Versión | Salida | Fin de soporte |
|---|---|---|
| CentOS Stream 8 | sep 2019 | 31/05/2024 |
| CentOS Stream 9 | dic 2021 | 31/05/2027 |
| CentOS Stream 10 | dic 2024 | 31/05/2030 |

### RHEL

- Una **versión mayor cada 3 años** aprox. (RHEL 8 en 2019, RHEL 9 en 2022, RHEL 10 en mayo de 2025).
- Una **versión menor cada 6 meses** (mayo y noviembre). Ahora mismo van por la **10.3 y la 9.9**, que salieron el 11 de noviembre de 2026.
- Esta sí es la de **soporte largo**: cada versión mayor tiene **10 años** (5 de soporte completo + 5 de mantenimiento). Pagando extensiones (Extended Life Cycle) se puede llegar a **14 años o más**.
- Algunas versiones menores (las pares, desde la 9.2) se pueden mantener 6 años pagando ese soporte extendido, para empresas que no quieren actualizar.

### Resumen

| | Fedora | CentOS Stream | RHEL |
|---|---|---|---|
| Para qué | Novedades, escritorio, desarrolladores | Ver y probar la próxima RHEL | Servidores en empresas |
| Lanzamientos | Cada 6 meses | Continuo (mayor cada ~3 años) | Mayor cada ~3 años, menor cada 6 meses |
| Soporte | ~13 meses | ~5 años | 10 años (hasta 14+ pagando) |
| LTS | No | No | Sí |
| Precio | Gratis | Gratis | De pago (hay suscripción gratis para desarrolladores) |

## 3. Evaluación práctica de RHEL

### 3.1 Alta en el portal de Red Hat

Para descargar RHEL hay dos opciones gratis:

- **Prueba de 60 días** (trial): una suscripción de evaluación que caduca a los 60 días.
- **Red Hat Developer Subscription for Individuals**: es gratis, no caduca mientras renueves (es anual) y deja usar RHEL en hasta **16 sistemas**. Es para personas, no para empresas, y no tiene soporte técnico.

Yo he usado la de desarrollador porque es más cómoda para practicar. Los pasos fueron:

1. Entré en `developers.redhat.com/register`. Red Hat me pidió completar el perfil: nombre de usuario (`SibaMM`), una contraseña (tiene que tener al menos 14 caracteres, con mayúsculas, minúsculas, números y símbolos, y no puede llevar la palabra "redhat" ni "password"), nombre, correo, rol de trabajo (puse **Student**) y país.

![Formulario de registro](./imagenes/practica-rhel/01-registro.png)

2. Le di a **Crear mi cuenta** y ya tenía la cuenta hecha.

![Crear mi cuenta](./imagenes/practica-rhel/02-crear-cuenta.png)

3. Fui a la página de descarga de RHEL (`developers.redhat.com/products/rhel/download`). Antes de dejarme bajar nada me pidió más datos para completar el perfil: teléfono, centro (puse el I.E.S Gonzalo Nazareno), país, dirección y ciudad. En la captura he tapado el teléfono y la dirección.

![Datos del perfil](./imagenes/practica-rhel/03-datos-perfil.png)

4. Después me pidió el departamento y le di a **Submit**.

![Departamento](./imagenes/practica-rhel/04-departamento.png)

5. Ya en la página de descarga elegí **Red Hat Enterprise Linux 10.3**, que salió el 10 de noviembre de 2026. Descargué la **Boot ISO** para x86_64, que pesa unos 893 MB. Es una ISO pequeña que solo trae el instalador: los paquetes se descargan de internet durante la instalación, así que hay que registrar el sistema con la cuenta de Red Hat mientras se instala. La otra opción es el **Binary DVD**, que trae todo dentro y pesa bastante más.

![Página de descarga](./imagenes/practica-rhel/05-descarga.png)

![Descargando la ISO](./imagenes/practica-rhel/06-descargando.png)

6. En `access.redhat.com/management/subscriptions` comprobé que tenía activa la **Red Hat Developer Subscription for Individuals** (y también una de **Beta Access**). Las dos empiezan el 08/12/2026 y duran un año, hasta el 08/12/2027. Pasado ese tiempo hay que renovarla, pero sigue siendo gratis.

![Suscripción activa](./imagenes/practica-rhel/07-suscripcion.png)

### 3.2 Creación de la máquina virtual

La instalé en una VM con KVM usando virt-manager. Primero moví la ISO a la carpeta de imágenes de libvirt para que la viera:

```bash
sudo mv ~/Descargas/rhel-10.3-x86_64-boot.iso /var/lib/libvirt/images/
```

En virt-manager elegí la ISO desde el almacenamiento `default` (`/var/lib/libvirt/images`).

![ISO en el almacenamiento de libvirt](./imagenes/practica-rhel/08-iso-volumen.png)

Detectó sola que era una Red Hat Enterprise Linux 10.

![Selección de la ISO](./imagenes/practica-rhel/09-vm-iso.png)

Le puse 4 GB de RAM, 2 CPU y un disco de 30 GB.

![Memoria y CPU](./imagenes/practica-rhel/10-vm-memoria.png)

![Disco](./imagenes/practica-rhel/11-vm-disco.png)

La llamé `rhel10-ASO` y marqué **Personalizar configuración antes de instalar**.

![Resumen de la VM](./imagenes/practica-rhel/12-vm-resumen.png)

Una cosa que me encontré es que **RHEL 10 necesita una CPU x86-64-v3** (una CPU más o menos moderna), así que en el apartado de CPU marqué **Copiar configuración de la CPU del anfitrión (host-passthrough)** para que no diera problemas al arrancar.

![CPU en host-passthrough](./imagenes/practica-rhel/13-vm-cpu.png)

### 3.3 Instalación

Al arrancar sale el menú de la ISO y elegí **Install Red Hat Enterprise Linux 10.3**. Tambien hay una opción para instalarlo en modo FIPS, que es un modo con criptografía certificada para entornos que lo exigen.

![Menú de arranque](./imagenes/practica-rhel/14-grub.png)

El instalador es **Anaconda**, el mismo que el de Fedora. Elegí Español (España).

![Idioma](./imagenes/practica-rhel/15-idioma.png)

Lo más importante es **Conectar a Red Hat**. Como usé la Boot ISO, el instalador necesita descargar los paquetes de Red Hat, y para eso hay que registrar el sistema con la cuenta. Puse mi usuario `sibamm` y mi contraseña, dejé marcado **Conectar a Red Hat Insights** y le di a **Registrarse**.

![Conectar a Red Hat](./imagenes/practica-rhel/16-conectar-redhat.png)

Se registró bien. Pone **"Suscrito en modo de Acceso Simple a Contenido"**, que quiere decir que con estar registrado ya tienes acceso a los repositorios, sin tener que ir asignando suscripciones a mano.

![Sistema registrado](./imagenes/practica-rhel/17-registrado.png)

En el disco dejé el particionado **automático** sobre el disco virtual de 30 GB.

![Destino de la instalación](./imagenes/practica-rhel/18-destino.png)

Activé la cuenta de root con contraseña, sin permitir entrar por SSH como root.

![Cuenta de root](./imagenes/practica-rhel/19-root.png)

Creé el usuario `sergio` con permisos de administrador (lo mete en el grupo `wheel`, que en Red Hat es el grupo que puede usar `sudo`).

![Crear usuario](./imagenes/practica-rhel/20-usuario.png)

En la selección de software elegí **Server with GUI**, para tener entorno gráfico, sin software adicional, porque los paquetes los quería instalar después con `dnf`.

![Selección de software](./imagenes/practica-rhel/21-software.png)

Con todo configurado, el resumen quedó así: origen de instalación **CDN de Red Hat** (los paquetes se bajan de los servidores de Red Hat), sistema registrado, particionado automático y la red conectada. Le di a **Comenzar la instalación**.

![Resumen de la instalación](./imagenes/practica-rhel/22-resumen.png)

![Progreso de la instalación](./imagenes/practica-rhel/23-progreso.png)

Tardó un rato porque iba bajando los paquetes de internet. Cuando terminó, reinicié el sistema.

![Instalación completada](./imagenes/practica-rhel/24-completado.png)

Al arrancar sale la pantalla de inicio de sesión con mi usuario `sergio`.

![Inicio de sesión](./imagenes/practica-rhel/25-login.png)

Y ya dentro, el escritorio GNOME de RHEL 10.

![Escritorio de RHEL 10](./imagenes/practica-rhel/26-escritorio.png)

### 3.4 Comprobar el registro

Ya lo registré en el instalador, pero si no se hace ahí, se puede hacer después desde la terminal con `sudo subscription-manager register --username sibamm`. Para comprobar que está bien:

```bash
sudo subscription-manager status
```

```text
+-------------------------------------------+
   Información de estatus del sistema
+-------------------------------------------+
Estatus general: Registrado
```

Despues de esto el sistema aparece en el portal de Red Hat, en la parte de sistemas.

## 4. Sistema de paquetería en RHEL

RHEL usa paquetes **.rpm**. Hay dos herramientas:

- **rpm**: trabaja con paquetes sueltos, pero no resuelve dependencias.
- **dnf**: es el gestor "de verdad" (como apt en Debian). Descarga de los repositorios y resuelve las dependencias solo. El comando `yum` sigue funcionando, pero por debajo es dnf.

Los repositorios principales en RHEL son dos, y me salieron los dos al listarlos:

- **BaseOS**: lo básico del sistema operativo.
- **AppStream**: aplicaciones, lenguajes, bases de datos... (algunas con varias versiones).

```bash
dnf repolist
```

```text
No root, los repositorios de Subscription Management no están actualizados
id del repositorio                nombre del repositorio
rhel-10-for-x86_64-appstream-rpms Red Hat Enterprise Linux 10 for x86_64 - AppStream (RPMs)
rhel-10-for-x86_64-baseos-rpms    Red Hat Enterprise Linux 10 for x86_64 - BaseOS (RPMs)
```

El aviso del principio sale porque lo ejecuté sin `sudo`: para ver la lista no hace falta ser root, pero dnf avisa de que sin root no puede refrescar la lista de repositorios que le da la suscripción.

Para probar la paquetería hice el ciclo completo con **nginx**: buscarlo, ver su información, instalarlo, consultarlo con `rpm`, quitarlo y ver el historial.

### 4.1 Buscar un paquete

```bash
dnf search nginx
```

```text
Red Hat Enterprise Linux 10 for x86_64 - BaseOS 8.4 MB/s | 120 MB     00:14
Red Hat Enterprise Linux 10 for x86_64 - AppStr 1.4 MB/s | 8.4 MB     00:06
===================== Coincidencia exacta en Nombre: nginx =====================
nginx.x86_64 : A high performance web server and reverse proxy server
=================== Coincidencia en Nombre , Resumen: nginx ====================
nginx-all-modules.noarch : A meta package that installs all available Nginx modules
nginx-core.x86_64 : nginx minimal core
nginx-filesystem.noarch : The basic directory layout for the Nginx server
nginx-mod-mail.x86_64 : Nginx mail modules
nginx-mod-stream.x86_64 : Nginx stream modules
...
```

La primera vez que usas dnf se descarga los **metadatos** de los repositorios (la lista de paquetes que hay). Se ve que BaseOS ocupa 120 MB y AppStream 8,4 MB.

### 4.2 Ver la información de un paquete

```bash
dnf info nginx
```

```text
Paquetes disponibles
Nombre       : nginx
Epoch        : 2
Versión      : 1.26.3
Lanzamiento  : 16.el10_3.3
Arquitectura : x86_64
Tamaño       : 40 k
Repositorio  : rhel-10-for-x86_64-appstream-rpms
Resumen      : A high performance web server and reverse proxy server
Licencia     : BSD-2-Clause
```

Aquí se ve cómo se nombran los paquetes en Red Hat: la versión del programa (`1.26.3`) y luego el lanzamiento (`16.el10_3.3`), donde **el10_3** quiere decir que está hecho para Enterprise Linux 10.3. También se ve que nginx viene del repositorio **AppStream**.

### 4.3 Instalar

```bash
sudo dnf install -y nginx
```

```text
Dependencias resueltas.
================================================================================
 Paquete    Arq.   Versión              Repositorio                        Tam.
================================================================================
Instalando:
 nginx      x86_64 2:1.26.3-16.el10_3.3 rhel-10-for-x86_64-appstream-rpms  40 k
Instalando dependencias:
 nginx-core x86_64 2:1.26.3-16.el10_3.3 rhel-10-for-x86_64-appstream-rpms 671 k
 nginx-filesystem
            noarch 2:1.26.3-16.el10_3.3 rhel-10-for-x86_64-appstream-rpms  18 k
 redhat-logos-httpd
            noarch 100.3-2.el10         rhel-10-for-x86_64-appstream-rpms  22 k

Resumen de la transacción
================================================================================
Instalar  4 Paquetes
...
Importando llave GPG 0xFD431D51:
 ID usuario: "Red Hat, Inc. (release key 2) <security@redhat.com>"
 Desde     : /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
La llave ha sido importada exitosamente
...
Instalado:
  nginx-2:1.26.3-16.el10_3.3.x86_64
  nginx-core-2:1.26.3-16.el10_3.3.x86_64
  nginx-filesystem-2:1.26.3-16.el10_3.3.noarch
  redhat-logos-httpd-100.3-2.el10.noarch

¡Listo!
```

Dos cosas que me llamaron la atención:

- Yo solo pedí `nginx`, pero dnf vio que necesitaba **3 paquetes más** (dependencias) y los instaló solo.
- Como era la primera instalación, dnf **importó las claves GPG de Red Hat**. Con esas claves comprueba que los paquetes están firmados por Red Hat y que nadie los ha modificado.

### 4.4 Consultar con rpm

`rpm -qi` da la información del paquete ya instalado:

```bash
rpm -qi nginx
```

```text
Name        : nginx
Version     : 1.26.3
Release     : 16.el10_3.3
Install Date: mar 08 dic 2026 14:40:41
Signature   :
              RSA/SHA256, jue 19 nov 2026 21:46:34, Key ID 199e2f91fd431d51
              ML-DSA-87+Ed448/SHA512, jue 19 nov 2026 21:46:34, Key ID fcd355b305707a62
Vendor      : Red Hat, Inc.
Packager    : Red Hat, Inc. <http://bugzilla.redhat.com/bugzilla>
```

Lo curioso es que el paquete lleva **dos firmas**: una RSA normal y otra **ML-DSA**, que es un tipo de firma pensada para aguantar ataques de ordenadores cuánticos.

`rpm -ql` lista los ficheros que mete un paquete:

```bash
rpm -ql nginx | head
```

```text
/usr/bin/nginx-upgrade
/usr/lib/systemd/system/nginx.service
/usr/lib/systemd/system/nginx@.service
/usr/libexec/nginx-ssl-pass-dialog
/usr/share/man/man8/nginx.8.gz
/usr/share/nginx/html/index.html
...
```

Y `rpm -qf` dice a qué paquete pertenece un fichero:

```bash
rpm -qf /etc/nginx/nginx.conf
```

```text
nginx-core-1.26.3-16.el10_3.3.x86_64
```

El fichero de configuración no es del paquete `nginx`, sino de **nginx-core**, una de las dependencias que se instalaron solas.

### 4.5 Desinstalar

```bash
sudo dnf remove -y nginx
```

```text
Eliminando:
 nginx     x86_64 2:1.26.3-16.el10_3.3 @rhel-10-for-x86_64-appstream-rpms 119 k
Eliminando dependencias sin uso:
 nginx-core
 nginx-filesystem
 redhat-logos-httpd

Resumen de la transacción
================================================================================
Eliminar  4 Paquetes

Espacio liberado: 1.9 M
...
¡Listo!
```

Al quitar nginx, dnf también borró las **dependencias que ya no usaba nadie**. En Debian para eso hace falta un `apt autoremove` aparte.

### 4.6 Historial

```bash
dnf history
```

```text
ID     | Línea de comandos         | Día y hora       | Acción(es)     | Modific
--------------------------------------------------------------------------------
     3 | remove -y nginx           | 2026-12-08 14:41 | Removed        |    4
     2 | install -y nginx          | 2026-12-08 14:40 | Install        |    4
     1 |                           | 2026-12-08 14:27 | Install        | 1297
```

El historial guarda todo lo que se ha hecho con dnf. La operación **1** es la propia instalación del sistema, que metió **1297 paquetes**; luego vienen mi instalación y mi borrado de nginx. Lo que mas me ha gustado es que con `dnf history undo <ID>` se puede deshacer una operación entera.

### 4.7 Comparación con Debian

| Debian | RHEL |
|---|---|
| `.deb` | `.rpm` |
| `dpkg` | `rpm` |
| `apt` | `dnf` |
| `apt search` / `apt show` | `dnf search` / `dnf info` |
| `dpkg -L` / `dpkg -S` | `rpm -ql` / `rpm -qf` |
| `apt autoremove` | lo hace `dnf remove` solo |
| `/var/log/apt/history.log` | `dnf history` |

La idea es la misma, solo cambian los nombres de los comandos. La gran diferencia es que en RHEL, **si no registras el sistema con tu cuenta, no tienes acceso a los repositorios**.

## 5. Conclusión

Fedora es donde se prueban las novedades, CentOS Stream es la "vista previa" de la siguiente RHEL y RHEL es el producto estable que se vende a las empresas con soporte de hasta 10 años o más. Con la suscripción gratis de desarrollador se puede instalar RHEL sin problema para aprender, y su paquetería con dnf es muy parecida a lo que ya conozco de apt.

## Fuentes

- Ciclo de vida de RHEL: https://access.redhat.com/support/policy/updates/errata
- CentOS Stream (descargas y fin de soporte): https://www.centos.org/download/
- Ciclo de vida de Fedora: https://fedoraproject.org/wiki/Upgrading_from_pre-release_to_final
- Suscripción gratis de desarrollador: https://developers.redhat.com/articles/faqs-no-cost-red-hat-enterprise-linux
- Novedades de RHEL 10.3 y 9.9: https://developers.redhat.com/articles/2026/11/11/new-for-developers-in-rhel-10-3-and-9-9
