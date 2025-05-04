# Ejecutar un contenedor Nginx en Docker

1. Creé un fichero `Dockefile` con el siguiente contenido:

```docker
FROM nginx

COPY nginx.conf /etc/nginx/nginx.conf 
```

2. Copie y cree el fichero de configuración de `nginx.conf`: 

```nginx

user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  escape=json '{"remote_addr":"$remote_addr","remote_user":"$remote_user","time":"[$time_local]","request":"$request",'
                      '"status":"$status","body_bytes_sent":"$body_bytes_sent","http_referer":"$http_referer",'
                      '"http_user_agent":"$http_user_agent","http_x_forwarded_for":"$http_x_forwarded_for"}';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
```

3. Ahora creé un directorio llamado `static-site` y dentro de el mismo un fichero llamado `index.html` con el siguiente contenido:

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Hola Docker Compose/title>
    </head>
    <body>
        <p>Hola Docker Compose!!!</p>
    </body>
</html>
```

4. Construya la imagen de **Nginx** ejecutando el siguiente comando:

```bash
docker build . -t webserver
```

5. Ahora cree un fichero llamado `docker-compose.yaml` con la siguiente configuración:

```yaml
services:
  nginx:
    image: custom-nginx:0.1
    ports:
      - 8080:80
    volumes:
      - ./static-site:/usr/share/nginx/html
```

6. Levante el **Docker Compose** con el siguiente comando:

```bash
docker compose up
```

7. Comprube en el navegador que efecivamente está todo OK, navegando a `http://localhost:8080`

8. Detenga todo con el siguiente comando: 

```bash
docker compose down
```
 