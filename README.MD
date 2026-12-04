# 3.2.-Despliegue de WordPress usando contenedores Docker y Docker Compose

Para esta práctica se implantará wordpress en aws haciendo uso de Docker y Docker Compose

Para esta práctica, nuestro compose.yml debe quedar de esta manera:

```
services:
  mariadb:
    image: dhi.io/mariadb:11.8.9-debian13
    container_name: wordpress-db
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - backend-network
    healthcheck:
      test:
        - CMD
        - mariadb-admin
        - ping
        - --host=127.0.0.1
        - --user=root
        - --password=${MARIADB_ROOT_PASSWORD}
      interval: 10s
      timeout: 5s
      retries: 10

  db-init:
    image: dhi.io/mariadb:11.8.9-debian13
    container_name: wordpress-db-init
    restart: "no"
    entrypoint: ["mariadb"]
    command:
      - --host=mariadb
      - --user=root
      - --password=${MARIADB_ROOT_PASSWORD}
      - --execute
      - "CREATE DATABASE IF NOT EXISTS wordpress; CREATE USER IF NOT EXISTS 'wordpress'@'%' IDENTIFIED BY '${MARIADB_PASSWORD}'; GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'%'; FLUSH PRIVILEGES;"
    depends_on:
      mariadb:
        condition: service_healthy
    networks:
      - backend-network
  
  wordpress:
    image: dhi.io/wordpress:6.9.11-alpine3.23-php8.3-fpm
    container_name: wordpress
    restart: unless-stopped
    environment:
      WORDPRESS_DB_HOST: mariadb
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: ${MARIADB_PASSWORD}
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      db-init:
        condition: service_completed_successfully
    networks:
      - frontend-network
      - backend-network

  phpmyadmin:
    image: dhi.io/phpmyadmin:5.2.3-php-fpm
    container_name: wordpress-phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: mariadb
    depends_on:
      mariadb:
        condition: service_healthy
    networks:
      - frontend-network
      - backend-network
    volumes:
      - phpmyadmin_data:/var/www/html
  nginx:
    image: nginx:latest
    container_name: wordpress-nginx
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - wordpress_data:/var/www/html:ro
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - phpmyadmin_data:/var/www/phpmyadmin:ro
    depends_on:
      - wordpress
      - phpmyadmin
    networks:
      - frontend-network
  
  https-portal:
    image: steveltn/https-portal:1
    container_name: wordpress-https-portal
    restart: unless-stopped
    ports:
      - "443:443"
      - "80:80"
    environment:
      DOMAINS: "${DOMAIN} -> http://nginx:80"
      STAGE: production
    volumes:
      - https_portal_data:/var/lib/https-portal
    depends_on:
      - nginx
    networks:
      - frontend-network
volumes:
  mariadb_data:
  wordpress_data:
  https_portal_data:
  phpmyadmin_data:
  

networks:
  frontend-network:
  backend-network:
    internal: true
```

Esta vez en vez de mysql usamos mariaDB para la base de datos, y wordpress en vez de prestashop.

Nuestro .env quedará con la siguiente estructura:

```
# MariaDB
MARIADB_ROOT_PASSWORD=
MARIADB_DATABASE=
MARIADB_USER=
MARIADB_PASSWORD=

# WordPress
WORDPRESS_DB_HOST=
WORDPRESS_DB_NAME=
WORDPRESS_DB_USER=
WORDPRESS_DB_PASSWORD=

# phpMyAdmin
PMA_HOST=

# Dominio
DOMAIN=acsprestashop.ddns.net
```

Se ha establecido frontend_network para wordpress, phpmyadmin y htpps portal y bakend para mariadb, al igual que el depends_on mariadb para asegurar que se inicia antes la base de datos y luego los demás servicios.

Para descargar las imagenes nos logueamos en docker hub con nuestras credenciales y descargamos las imagenes:

dhi.io/mariadb:11.8.9-debian13

dhi.io/wordpress:6.9.11-alpine3.23-php8.3-fpm

dhi.io/phpmyadmin:5.2.3-php-fpm

Dentro del yml hemos asignado la imagen de phpmyadmin con
```
image: dhi.io/phpmyadmin:5.2.3-php-fpm
```

Y el servidor de base de datos con:

```
environment:
  PMA_HOST: mariadb
```

Nginx está confiurado como servidor web y punto de acceso a wordpress y phpmyadmin. Para acceder a phpmyadmin usamos el puerto 8080.

En el archivo nginx.conf está la configuración para el funcionamiento de la web:

```

pid /tmp/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # WordPress
    server {
        listen 80;
        server_name _;

        root /var/www/html;
        index index.php;

        location / {
            try_files $uri $uri/ /index.php?$args;
        }

        location ~ \.php$ {
            fastcgi_pass wordpress:9000;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param HTTP_AUTHORIZATION $http_authorization;
            include fastcgi_params;
        }

        location ~ /\.ht {
            deny all;
        }
    }

# phpMyAdmin
server {
    listen 8080;
    server_name _;

    root /var/www/phpmyadmin;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_pass phpmyadmin:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT /var/www/html;
    }
}
}

```

Vamos a comprobar que todo funciona correctamente.
Si entramos en el dominio vemos la página de install de wordpress:

![alt text](capturas/wordpress.png)

Conexión segura y certificado:
![alt text](capturas/certi.png)

Acceso a phpmyadmin:
![alt text](capturas/phplogin.png)
![alt text](capturas/phpinicio.png)

