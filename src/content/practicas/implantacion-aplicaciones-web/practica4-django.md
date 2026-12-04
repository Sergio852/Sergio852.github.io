---
title: "Introducción a Django (4ª parte): despliegue con uWSGI"
subject: "Implantación de Aplicaciones Web"
description: "Despliegue de guestbook_django con uWSGI: modo HTTP, ficheros estáticos con collectstatic y static-map, servicio de systemd y proxy inverso con Apache y con nginx."
date: 2026-12-04
pdf: "implantacion-aplicaciones-web/practica4-django.pdf"
tags:
  - django
  - uwsgi
  - systemd
  - nginx
  - apache2
  - proxy inverso
---

# Práctica 4 - Django con uWSGI

En esta práctica despliego la aplicación **guestbook_django** con **uWSGI**, que es un servidor de aplicaciones para Python. Primero lo pruebo en modo HTTP, después lo convierto en un servicio de systemd y al final pongo delante un proxy inverso, primero con Apache y luego con nginx, para entrar con el nombre `guestbook.sergio.org`.

Lo hago en una máquina virtual Debian 13 nueva, `uwsgi-sergio`, con la IP `192.168.122.202`. En mi PC añado el nombre a `/etc/hosts`:

```
192.168.122.202   guestbook.sergio.org
```

## 1. Instalación de la aplicación y de uWSGI

La VM la creo con cloud-init, que ya me deja instalados `git`, `python3-venv`, `python3-dev` y `build-essential`. Los dos últimos hacen falta porque uWSGI se compila al instalarlo con pip.

Clono mi fork, creo el entorno virtual e instalo las dependencias de la aplicación y uWSGI:

```
sergio@uwsgi-sergio:~$ git clone https://github.com/Sergio852/guestbook_django.git
sergio@uwsgi-sergio:~$ python3 -m venv guestbook
sergio@uwsgi-sergio:~$ source guestbook/bin/activate
(guestbook) sergio@uwsgi-sergio:~$ cd guestbook_django/guestbook_project
(guestbook) sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ pip install -r requirements.txt
...
Successfully installed Django-5.2.20 asgiref-3.13.0 sqlparse-0.6.1
(guestbook) sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ pip install uwsgi
...
  Building wheel for uwsgi (pyproject.toml) ... done
Successfully installed uwsgi-2.0.31
```

Creo la base de datos y el usuario administrador:

```
(guestbook) sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ python3 manage.py migrate
...
  Applying guestbook.0001_initial... OK
  Applying sessions.0001_initial... OK
(guestbook) sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ python3 manage.py createsuperuser
...
Superuser created successfully.
(guestbook) sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ pip list
Package  Version
-------- -------
asgiref  3.13.0
Django   5.2.20
pip      25.1.1
sqlparse 0.6.1
uWSGI    2.0.31
```

## 2. Ejecución de prueba en modo HTTP

En modo HTTP uWSGI hace él mismo de servidor web, así que puedo entrar directamente con el navegador. Lo lanzo así:

```
uwsgi --http :8000 --chdir /home/sergio/guestbook_django/guestbook_project --wsgi-file guestbook_project/wsgi.py --processes 4 --threads 2 --master
```

- `--http :8000`: escucha peticiones web en el puerto 8000.
- `--chdir`: la carpeta del proyecto.
- `--wsgi-file`: el fichero `wsgi.py` del proyecto, que es el que conecta el servidor con Django.
- `--processes 4 --threads 2`: 4 procesos con 2 hilos cada uno, para atender varias peticiones a la vez.
- `--master`: un proceso principal que controla a los demás.

```
*** Starting uWSGI 2.0.31 (64bit) on [Fri Dec  4 11:14:00 2026] ***
...
uWSGI http bound on :8000 fd 4
...
*** Operational MODE: preforking+threaded ***
WSGI app 0 (mountpoint='') ready in 1 seconds on interpreter 0x7ff266d2a610 pid: 3931 (default app)
spawned uWSGI master process (pid: 3931)
spawned uWSGI worker 1 (pid: 3932, cores: 2)
spawned uWSGI worker 2 (pid: 3933, cores: 2)
spawned uWSGI worker 3 (pid: 3934, cores: 2)
spawned uWSGI worker 4 (pid: 3935, cores: 2)
spawned uWSGI http 1 (pid: 3937)
[pid: 3932|app: 0|req: 1/1] 192.168.122.1 () ... GET / => generated 994 bytes in 50 msecs (HTTP/1.1 200) ...
Not Found: /static/style.css
[pid: 3933|app: 0|req: 1/2] 192.168.122.1 () ... GET /static/style.css => generated 2557 bytes in 27 msecs (HTTP/1.1 404) ...
[pid: 3935|app: 0|req: 2/4] 192.168.122.1 () ... POST /add/ => generated 0 bytes in 34 msecs (HTTP/1.1 302) ...
```

Arranca el proceso master con sus 4 workers. Entro en `http://192.168.122.202:8000` y escribo un mensaje. La aplicación funciona (se ve el POST y el mensaje se guarda), pero sale sin estilos:

![Guestbook con uWSGI sin hoja de estilos](./imagenes/practica4-django/01-uwsgi-sin-estilos.png)

## 3. ¿Se ve la hoja de estilo?

**No.** Si pido directamente el CSS, Django devuelve un error 404:

![El CSS da error 404](./imagenes/practica4-django/02-uwsgi-404-css.png)

**¿Por qué?** Cuando usaba `python3 manage.py runserver`, el que servía los ficheros estáticos (CSS, imágenes...) era el servidor de desarrollo de Django, pero eso solo lo hace en desarrollo. uWSGI solo ejecuta la aplicación: cuando le piden `/static/style.css`, se lo pasa a Django como si fuera una página más, y Django no tiene ninguna ruta con ese nombre (en la captura se ve que solo tiene `admin/`, la raíz y `add/`). Por eso da 404.

**¿Cómo lo soluciono?** Juntando todos los estáticos en una carpeta con `collectstatic` y diciendo a uWSGI que sirva esa carpeta directamente cuando se pida `/static/`.

En `guestbook_project/settings.py` añado `STATIC_ROOT`, que es la carpeta donde se juntan los estáticos. No puede ser `static`, porque esa ya la usa la aplicación para su propio CSS:

```
(guestbook) sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ grep -n "STATIC" guestbook_project/settings.py
62:STATIC_URL = "/static/"
63:STATICFILES_DIRS = [BASE_DIR / "static"]
64:STATIC_ROOT = BASE_DIR / "staticfiles"
(guestbook) sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ python3 manage.py collectstatic

128 static files copied to '/home/sergio/guestbook_django/guestbook_project/staticfiles'.
```

Vuelvo a lanzar uWSGI añadiendo la opcion `--static-map`, que le dice que lo que se pida en `/static` lo busque en esa carpeta:

```
uwsgi --http :8000 --chdir /home/sergio/guestbook_django/guestbook_project --wsgi-file guestbook_project/wsgi.py --processes 4 --threads 2 --master --static-map /static=/home/sergio/guestbook_django/guestbook_project/staticfiles
```

```
[uwsgi-static] added mapping for /static => /home/sergio/guestbook_django/guestbook_project/staticfiles
...
[pid: 3963|app: 0|req: 1/1] 192.168.122.1 () ... GET / => generated 989 bytes in 64 msecs (HTTP/1.1 200) ...
[pid: 3960|app: -1|req: -1/2] 192.168.122.1 () ... GET /static/style.css => generated 1042 bytes in 0 msecs via sendfile() (HTTP/1.1 200) ...
[pid: 3960|app: -1|req: -1/5] 192.168.122.1 () ... GET /static/admin/css/base.css => generated 22120 bytes in 0 msecs via sendfile() (HTTP/1.1 200) ...
```

Ahora el CSS da 200. Las peticiones a `/static/` salen con `app: -1` y `via sendfile()`, o sea, el fichero lo manda uWSGI directamente sin pasar por Django. Ya se ven los estilos tanto en la aplicación como en el panel de administración:

![Guestbook con estilos](./imagenes/practica4-django/03-uwsgi-con-estilos.png)

![Panel de administración con estilos](./imagenes/practica4-django/04-uwsgi-admin-estilos.png)

## 4. Unidad de systemd para uWSGI

Para no tener que lanzar uWSGI a mano con ese comando tan largo, paso las opciones a un fichero `/home/sergio/guestbook_django/guestbook_project/guestbook.ini`:

```
[uwsgi]
http = :8000
chdir = /home/sergio/guestbook_django/guestbook_project
wsgi-file = guestbook_project/wsgi.py
processes = 4
threads = 2
master = true
static-map = /static=/home/sergio/guestbook_django/guestbook_project/staticfiles
```

Y creo la unidad de systemd en `/etc/systemd/system/guestbook_uwsgi.service`, para que funcione como un servicio y arranque solo al encender la máquina:

```
[Unit]
Description=uWSGI guestbook
After=network.target

[Service]
User=sergio
Group=sergio
WorkingDirectory=/home/sergio/guestbook_django/guestbook_project
ExecStart=/home/sergio/guestbook/bin/uwsgi --ini /home/sergio/guestbook_django/guestbook_project/guestbook.ini
Restart=always
KillSignal=SIGQUIT
Type=notify
NotifyAccess=all

[Install]
WantedBy=multi-user.target
```

- `User` y `Group`: el servicio se ejecuta con mi usuario, que es el dueño de la aplicación y de la base de datos.
- `ExecStart`: lanza el uWSGI **del entorno virtual** con el fichero `.ini`, así no hace falta activar el entorno.
- `Restart=always`: si uWSGI se cae, systemd lo vuelve a arrancar.
- `KillSignal=SIGQUIT`: es la señal con la que uWSGI se para correctamente.
- `Type=notify`: uWSGI avisa a systemd cuando ya esta listo.

Recargo systemd, activo el servicio y lo arranco:

```
sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ deactivate
sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ sudo systemctl daemon-reload
sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ sudo systemctl enable --now guestbook_uwsgi
Created symlink '/etc/systemd/system/multi-user.target.wants/guestbook_uwsgi.service' → '/etc/systemd/system/guestbook_uwsgi.service'.
```

## 5. Estado del servicio

```
sergio@uwsgi-sergio:~/guestbook_django/guestbook_project$ systemctl status guestbook_uwsgi
● guestbook_uwsgi.service - uWSGI guestbook
     Loaded: loaded (/etc/systemd/system/guestbook_uwsgi.service; enabled; preset: enabled)
     Active: active (running) since Fri 2026-12-04 11:20:34 UTC; 3s ago
   Main PID: 4050 (uwsgi)
     Status: "uWSGI is ready"
      Tasks: 10 (limit: 2317)
     Memory: 36.6M (peak: 36.8M)
     CGroup: /system.slice/guestbook_uwsgi.service
             ├─4050 /home/sergio/guestbook/bin/uwsgi --ini /home/sergio/guestbook_django/guestbook_proj>
             ├─4051 /home/sergio/guestbook/bin/uwsgi --ini /home/sergio/guestbook_django/guestbook_proj>
             ...

Dec 04 11:20:34 uwsgi-sergio uwsgi[4050]: spawned uWSGI master process (pid: 4050)
Dec 04 11:20:34 uwsgi-sergio uwsgi[4050]: spawned uWSGI worker 1 (pid: 4051, cores: 2)
...
Dec 04 11:20:34 uwsgi-sergio uwsgi[4050]: spawned uWSGI http 1 (pid: 4057)
```

El servicio esta `active (running)`, `enabled` (arrancará al iniciar la máquina) y con `Status: "uWSGI is ready"`, sin ningun error.

## 6. Acceso al puerto

Entro en `http://192.168.122.202:8000` y la aplicación responde, ahora ejecutada por el servicio de systemd:

![La aplicación funcionando en el puerto 8000](./imagenes/practica4-django/05-servicio-puerto-8000.png)

## 7. Proxy inverso con Apache

Ahora pongo Apache delante de uWSGI, para entrar con el nombre `guestbook.sergio.org` por el puerto 80 normal. Instalo Apache y activo los módulos de proxy:

```
sergio@uwsgi-sergio:~$ sudo apt install apache2
sergio@uwsgi-sergio:~$ sudo a2enmod proxy proxy_http
Enabling module proxy.
Considering dependency proxy for proxy_http:
Module proxy already enabled
Enabling module proxy_http.
```

Creo el virtualhost `/etc/apache2/sites-available/guestbook.conf`:

```
<VirtualHost *:80>
    ServerName guestbook.sergio.org

    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:8000/
    ProxyPassReverse / http://127.0.0.1:8000/

    ErrorLog ${APACHE_LOG_DIR}/guestbook_error.log
    CustomLog ${APACHE_LOG_DIR}/guestbook_access.log combined
</VirtualHost>
```

- `ProxyPass`: todo lo que llega a `guestbook.sergio.org` se lo pasa a uWSGI en el puerto 8000.
- `ProxyPassReverse`: corrige las redirecciones que devuelve la aplicación (por ejemplo, la que hace después de enviar un mensaje).
- `ProxyPreserveHost On`: le pasa a Django el nombre original que se ha escrito en el navegador.

```
sergio@uwsgi-sergio:~$ sudo a2ensite guestbook
Enabling site guestbook.
sergio@uwsgi-sergio:~$ sudo apache2ctl configtest
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, ...
Syntax OK
sergio@uwsgi-sergio:~$ sudo systemctl reload apache2
```

El aviso AH00558 no es un error, solo dice que Apache no tiene un nombre general configurado. Ahora entro con el nombre y sin puerto:

![Guestbook a través del proxy inverso de Apache](./imagenes/practica4-django/06-apache-proxy.png)

## 8. Proxy inverso con nginx

Apache y nginx no pueden usar el puerto 80 a la vez, así que primero paro y desactivo Apache y luego instalo nginx:

```
sergio@uwsgi-sergio:~$ sudo systemctl disable --now apache2
Removed '/etc/systemd/system/multi-user.target.wants/apache2.service'.
sergio@uwsgi-sergio:~$ sudo apt install nginx
...
Setting up nginx (1.26.3-3+deb13u12) ...
```

Creo el sitio `/etc/nginx/sites-available/guestbook`:

```
server {
    listen 80;
    server_name guestbook.sergio.org;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

`proxy_pass` hace lo mismo que el `ProxyPass` de Apache, y `proxy_set_header Host $host` es como el `ProxyPreserveHost On`. Las otras dos cabeceras le pasan a la aplicación la IP real del cliente.

```
sergio@uwsgi-sergio:~$ sudo ln -s /etc/nginx/sites-available/guestbook /etc/nginx/sites-enabled/
sergio@uwsgi-sergio:~$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
sergio@uwsgi-sergio:~$ sudo systemctl reload nginx
sergio@uwsgi-sergio:~$ sudo ss -tlnp | grep -E ':80 |:8000 '
LISTEN 0      511          0.0.0.0:80         0.0.0.0:*    users:(("nginx",pid=5256,fd=5),...)
LISTEN 0      100          0.0.0.0:8000       0.0.0.0:*    users:(("uwsgi",pid=4057,fd=5),...)
LISTEN 0      511             [::]:80            [::]:*    users:(("nginx",pid=5256,fd=6),...)
```

Ahora en el puerto 80 esta nginx y en el 8000 sigue uWSGI. Desde mi PC compruebo que quien contesta ya es nginx:

```
sergio@Sergio-PC:~$ curl -I http://guestbook.sergio.org
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html; charset=utf-8
...
```

Escribo un mensaje nuevo desde el navegador:

![Guestbook a través del proxy inverso de nginx](./imagenes/practica4-django/07-nginx-proxy.png)

Y en el panel de administración aparecen los dos mensajes, el escrito con uWSGI directamente y el escrito a través de nginx:

![Mensajes en el panel de administración](./imagenes/practica4-django/08-nginx-admin-entrys.png)

## Conclusión

uWSGI ejecuta la aplicación Django como un servicio independiente, controlado por systemd, y en modo HTTP ya puede atender peticiones él solo. Lo que no hace por defecto es servir los ficheros estáticos, que en desarrollo servía `runserver`; por eso hay que juntarlos con `collectstatic` y servirlos con `static-map`. Lo normal en producción es poner delante un servidor web como Apache o nginx que hace de proxy inverso: recibe las peticiones en el puerto 80 con el nombre de la aplicación y se las pasa a uWSGI. La configuración en los dos es muy parecida (`ProxyPass` en Apache y `proxy_pass` en nginx).
