---
title: "Introducción a Django (3ª parte): producción con Apache2 y mod_wsgi"
subject: "Implantación de Aplicaciones Web"
description: "Despliegue de las aplicaciones guestbook y django_tutorial en mi VPS con Apache2 y mod_wsgi: virtualhosts por nombre en el puerto 8095, entornos virtuales, settings para producción y ficheros estáticos con collectstatic."
date: 2026-12-03
pdf: "implantacion-aplicaciones-web/practica3-django.pdf"
tags:
  - django
  - apache2
  - mod_wsgi
  - python
  - producción
---

# Práctica 3 - Django en producción con Apache2 y mod_wsgi

En las partes anteriores probé las aplicaciones con `runserver`, que es el servidor de desarrollo de Django y no sirve para producción. Ahora las pongo en producción en mi VPS (`siba.smesmej.com`, Debian 13) usando **Apache2 con el módulo mod_wsgi**, que es lo que permite a Apache ejecutar aplicaciones Python:

- **guestbook_django** en `guestbook.smesmej.com`
- **django_tutorial** (encuestas) en `poll.smesmej.com`

En mi VPS el puerto 80 y el 443 ya los usa nginx (para otras prácticas), así que Apache lo pongo a escuchar en otro puerto, el **8095**. Por eso las aplicaciones se abren con el puerto en la URL: `http://guestbook.smesmej.com:8095` y `http://poll.smesmej.com:8095`.

## 1. Nombres en el DNS

Mi dominio lo tengo en IONOS. Añado dos registros CNAME que apuntan al nombre de mi VPS, así los dos nombres llevan a la misma máquina:

![Registro CNAME de poll](./imagenes/practica3-django/01-dns-poll.png)

![Registro CNAME de guestbook](./imagenes/practica3-django/02-dns-guestbook.png)

## 2. Instalación de Apache y mod_wsgi

Instalo Apache y el módulo WSGI para Python 3:

```
sergio@siba:~$ sudo apt install apache2 libapache2-mod-wsgi-py3
...
Setting up libapache2-mod-wsgi-py3 (5.0.2-1) ...
apache2_invoke: Enable module wsgi
Job for apache2.service failed because the control process exited with error code.
...
Nov 27 11:38:36 siba apachectl[237391]: (98)Address already in use: AH00072: make_sock: could not bind to address 0.0.0.0:80
```

El módulo wsgi se activa solo al instalarlo. Apache da error al arrancar porque intenta usar el puerto 80, que ya tiene nginx. Lo soluciono cambiando el puerto en `/etc/apache2/ports.conf` y desactivando el sitio por defecto, que no lo necesito:

```
sergio@siba:~$ sudo nano /etc/apache2/ports.conf
sergio@siba:~$ cat /etc/apache2/ports.conf
Listen 8095

<IfModule ssl_module>
	Listen 443
</IfModule>
...
sergio@siba:~$ sudo a2dissite 000-default
Site 000-default disabled.
```

Primero probé con el 8081, pero también estaba ocupado por un contenedor de Docker, así que use el 8095, que estaba libre. Reinicio Apache y compruebo que ya escucha en ese puerto:

```
sergio@siba:~$ sudo systemctl restart apache2
sergio@siba:~$ sudo ss -tlnp | grep apache
LISTEN 0      511      *:8095      *:*    users:(("apache2",pid=239216,fd=4),...)
```

## 3. Aplicación guestbook

### Código y entorno virtual

Clono mi fork en el VPS, creo un entorno virtual para la aplicación e instalo sus dependencias:

```
sergio@siba:~$ git clone https://github.com/Sergio852/guestbook_django.git
sergio@siba:~$ sudo apt install python3-venv
sergio@siba:~$ python3 -m venv guestbook
sergio@siba:~$ source guestbook/bin/activate
(guestbook) sergio@siba:~$ cd guestbook_django/guestbook_project
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ pip install -r requirements.txt
...
Successfully installed Django-5.2.19 asgiref-3.13.0 sqlparse-0.6.1
```

### Configuración para producción

En `guestbook_project/settings.py` cambio tres cosas:

```
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ grep -n "DEBUG\|ALLOWED_HOSTS\|STATIC" guestbook_project/settings.py
7:DEBUG = False
8:ALLOWED_HOSTS = ["guestbook.smesmej.com"]
62:STATIC_URL = "/static/"
63:STATICFILES_DIRS = [BASE_DIR / "static"]
64:STATIC_ROOT = BASE_DIR / "staticfiles"
```

- `DEBUG = False`: en producción no se deben enseñar los errores con todo detalle.
- `ALLOWED_HOSTS`: el nombre con el que se puede acceder a la aplicación.
- `STATIC_ROOT`: la carpeta donde se juntan todos los ficheros estáticos (CSS, imágenes...). No puede ser `static`, porque esa carpeta ya la usa la aplicación para sus propios ficheros, así que la llamo `staticfiles`.

### Base de datos y ficheros estáticos

Creo las tablas, junto los estáticos y creo el usuario administrador:

```
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ python3 manage.py migrate
...
  Applying guestbook.0001_initial... OK
  Applying sessions.0001_initial... OK
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ python3 manage.py collectstatic

128 static files copied to '/home/sergio/guestbook_django/guestbook_project/staticfiles'.
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ python3 manage.py createsuperuser
...
Superuser created successfully.
```

`collectstatic` es necesario porque en desarrollo Django sirve él solo los estilos (por ejemplo los del panel de administración, que están dentro del propio Django), pero en producción los tiene que servir Apache, y para eso tienen que estar todos juntos en una carpeta.

### Virtualhost de Apache

Creo el fichero `/etc/apache2/sites-available/guestbook.conf`:

```
<VirtualHost *:8095>
    ServerName guestbook.smesmej.com
    DocumentRoot /home/sergio/guestbook_django/guestbook_project

    WSGIDaemonProcess django_guestbook user=sergio group=sergio python-path=/home/sergio/guestbook_django/guestbook_project:/home/sergio/guestbook/lib/python3.13/site-packages
    WSGIProcessGroup django_guestbook
    WSGIScriptAlias / /home/sergio/guestbook_django/guestbook_project/guestbook_project/wsgi.py process-group=django_guestbook

    <Directory /home/sergio/guestbook_django/guestbook_project/guestbook_project>
        <Files wsgi.py>
            Require all granted
        </Files>
    </Directory>

    Alias /static/ /home/sergio/guestbook_django/guestbook_project/staticfiles/
    <Directory /home/sergio/guestbook_django/guestbook_project/staticfiles>
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/guestbook_error.log
    CustomLog ${APACHE_LOG_DIR}/guestbook_access.log combined
</VirtualHost>
```

Lo importante de este fichero:

- **WSGIDaemonProcess**: crea los procesos que van a ejecutar la aplicación. En `python-path` pongo dos rutas separadas por dos puntos: la carpeta de la aplicación y la carpeta del entorno virtual donde esta instalado Django. Con `user=sergio group=sergio` la aplicación se ejecuta con mi usuario, así puede escribir en `db.sqlite3` sin tener que cambiar permisos.
- **WSGIProcessGroup**: indica que se usen esos procesos (mismo nombre).
- **WSGIScriptAlias**: cuando se pide cualquier cosa desde `/`, Apache ejecuta el fichero `wsgi.py` del proyecto, que es el que conecta Apache con Django.
- **Require all granted** del `wsgi.py`: Debian por seguridad no deja a Apache servir nada fuera de `/var/www`, así que hay que permitirlo para ese fichero.
- **Alias /static/**: los ficheros estáticos los sirve Apache directamente desde `staticfiles`, sin pasar por Django.

Doy permiso a Apache para entrar en mi carpeta personal (si no, no puede leer los estáticos), activo el sitio y recargo Apache:

```
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ chmod o+x /home/sergio
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ sudo a2ensite guestbook
Enabling site guestbook.
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ sudo apache2ctl configtest
Syntax OK
(guestbook) sergio@siba:~/guestbook_django/guestbook_project$ sudo systemctl reload apache2
```

### Comprobación

Desde el propio VPS compruebo que responde:

```
sergio@siba:~$ curl -I http://guestbook.smesmej.com:8095
HTTP/1.1 200 OK
Server: Apache/2.4.71 (Debian)
...
```

La respuesta viene de Apache con un 200, así que todo va bien. Desde el navegador entro en `http://guestbook.smesmej.com:8095` y escribo un mensaje:

![Guestbook funcionando con Apache](./imagenes/practica3-django/03-guestbook-web.png)

El panel de administración carga con sus estilos, lo que demuestra que los ficheros estáticos se están sirviendo bien:

![Panel de administración de guestbook](./imagenes/practica3-django/04-guestbook-admin.png)

Y en la tabla Entrys aparece el mensaje que escribí, así que la aplicación guarda en la base de datos:

![Mensaje guardado en la base de datos](./imagenes/practica3-django/05-guestbook-entrys.png)

## 4. Aplicación poll (django_tutorial)

Hago lo mismo con la aplicación de encuestas.

### Código, entorno y configuración

```
sergio@siba:~$ git clone https://github.com/Sergio852/django_tutorial.git
sergio@siba:~$ python3 -m venv tutorial
sergio@siba:~$ source tutorial/bin/activate
(tutorial) sergio@siba:~$ cd django_tutorial
(tutorial) sergio@siba:~/django_tutorial$ pip install -r requirements.txt
...
Successfully installed Django-4.2 asgiref-3.13.0 sqlparse-0.6.1
(tutorial) sergio@siba:~/django_tutorial$ nano django_tutorial/settings.py
(tutorial) sergio@siba:~/django_tutorial$ grep -n "DEBUG\|ALLOWED_HOSTS\|STATIC" django_tutorial/settings.py
26:DEBUG = False
28:ALLOWED_HOSTS = ['poll.smesmej.com']
121:STATIC_URL = '/static/'
122:STATIC_ROOT = BASE_DIR / 'static'
```

Este proyecto tenía `ALLOWED_HOSTS` vacío, así que sin añadir el nombre Django rechazaría las peticiones con un error 400. Aquí si puedo usar `static` para los estáticos, porque el proyecto no tiene ninguna carpeta con ese nombre.

```
(tutorial) sergio@siba:~/django_tutorial$ python3 manage.py migrate
...
  Applying polls.0001_initial... OK
  Applying sessions.0001_initial... OK
(tutorial) sergio@siba:~/django_tutorial$ python3 manage.py collectstatic

128 static files copied to '/home/sergio/django_tutorial/static'.
(tutorial) sergio@siba:~/django_tutorial$ python3 manage.py createsuperuser
...
Superuser created successfully.
```

### Virtualhost de Apache

Fichero `/etc/apache2/sites-available/poll.conf`, igual que el de guestbook pero con sus rutas:

```
<VirtualHost *:8095>
    ServerName poll.smesmej.com
    DocumentRoot /home/sergio/django_tutorial

    WSGIDaemonProcess django_poll user=sergio group=sergio python-path=/home/sergio/django_tutorial:/home/sergio/tutorial/lib/python3.13/site-packages
    WSGIProcessGroup django_poll
    WSGIScriptAlias / /home/sergio/django_tutorial/django_tutorial/wsgi.py process-group=django_poll

    <Directory /home/sergio/django_tutorial/django_tutorial>
        <Files wsgi.py>
            Require all granted
        </Files>
    </Directory>

    Alias /static/ /home/sergio/django_tutorial/static/
    <Directory /home/sergio/django_tutorial/static>
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/poll_error.log
    CustomLog ${APACHE_LOG_DIR}/poll_access.log combined
</VirtualHost>
```

El grupo de procesos tiene otro nombre (`django_poll`), así cada aplicación se ejecuta por separado con su propio entorno virtual (guestbook usa Django 5.2 y poll Django 4.2).

```
(tutorial) sergio@siba:~/django_tutorial$ sudo a2ensite poll
Enabling site poll.
(tutorial) sergio@siba:~/django_tutorial$ sudo apache2ctl configtest
Syntax OK
(tutorial) sergio@siba:~/django_tutorial$ sudo systemctl reload apache2
(tutorial) sergio@siba:~/django_tutorial$ sudo apache2ctl -S
VirtualHost configuration:
*:8095                 is a NameVirtualHost
         default server guestbook.smesmej.com (/etc/apache2/sites-enabled/guestbook.conf:1)
         port 8095 namevhost guestbook.smesmej.com (/etc/apache2/sites-enabled/guestbook.conf:1)
         port 8095 namevhost poll.smesmej.com (/etc/apache2/sites-enabled/poll.conf:1)
```

Con `apache2ctl -S` se ve que las dos aplicaciones comparten el puerto 8095. Apache sabe a cual mandar cada petición por el nombre que se escribe en el navegador (`ServerName`).

### Comprobación

Entro en `http://poll.smesmej.com:8095/admin/`, que también carga con estilos, y creo una encuesta con tres respuestas:

![Panel de administración de poll](./imagenes/practica3-django/06-poll-admin.png)

En `/polls/` aparece la encuesta, con la imagen de fondo de la aplicación (otro fichero estático servido por Apache):

![Lista de encuestas](./imagenes/practica3-django/07-poll-lista.png)

Entro en ella y voto:

![Votando en la encuesta](./imagenes/practica3-django/08-poll-votar.png)


## Conclusión

He pasado las dos aplicaciones Django del servidor de desarrollo a un entorno de producción con Apache y mod_wsgi. Lo principal es el virtualhost: `WSGIDaemonProcess` y `WSGIScriptAlias` hacen que Apache ejecute la aplicación a través del fichero `wsgi.py` usando su entorno virtual, y el `Alias /static/` junto con `collectstatic` hace que Apache sirva los estilos e imágenes. Además, en `settings.py` hay que preparar la aplicación para producción (`DEBUG`, `ALLOWED_HOSTS` y `STATIC_ROOT`). Como en mi VPS el puerto 80 ya estaba ocupado, Apache escucha en el 8095, y las dos aplicaciones comparten ese puerto gracias a los virtualhosts por nombre.
