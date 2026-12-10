# Práctica: Despliegue de WordPress con Docker Compose en AWS (HTTPS)

**Implantación de Aplicaciones Web · 2º DAW · Curso 2026/2027**

| | |
|---|---|
| **Repositorio** | https://github.com/adas198780/practica-03-02 |
| **Sitio web con HTTPS** | https://prac15-adasmk.duckdns.org |
| **phpMyAdmin** | `http://<IP_ELÁSTICA>:8080` |

---

## Índice

1. [Objetivo](#1-objetivo)
2. [Arquitectura](#2-arquitectura)
3. [Estructura del repositorio](#3-estructura-del-repositorio)
4. [Descripción del `docker-compose.yml`](#4-descripción-del-docker-composeyml)
5. [Configuración de nginx](#5-configuración-de-nginx)
6. [Pasos realizados en el despliegue](#6-pasos-realizados-en-el-despliegue)
7. [Problemas encontrados y solución](#7-problemas-encontrados-y-solución)
8. [Comprobaciones finales](#8-comprobaciones-finales)
9. [Posibles mejoras](#9-posibles-mejoras)

---

## 1. Objetivo

Desplegar un sitio **WordPress** en una instancia **Amazon EC2** usando **Docker Compose** con las imágenes endurecidas de Docker (**Docker Hardened Images**, `dhi.io`):

- **MariaDB** como base de datos.
- **WordPress** como gestor de contenidos.
- **phpMyAdmin** para administrar la base de datos.
- **HTTPS-portal** para servir WordPress por **HTTPS** con un certificado de **Let's Encrypt** bajo un nombre de dominio.

Requisitos cumplidos:

- [x] Instancia EC2 `t2.small` con 20 GB de disco.
- [x] Docker y Docker Compose instalados.
- [x] Imágenes `dhi.io` en su variante *runtime* (sin `-dev`).
- [x] Dos redes: `frontend-network` y `backend-network`. MariaDB solo en la red de backend.
- [x] Solo los servicios del frontend publican puertos. **MariaDB no es accesible desde el host ni desde Internet.**
- [x] Política de reinicio (`restart: always`).
- [x] Todas las variables en un archivo `.env`.
- [x] `depends_on` + `healthcheck` en MariaDB para controlar el orden de arranque.
- [x] WordPress accesible por HTTPS con un dominio.

---

## 2. Arquitectura

```mermaid
flowchart LR
    U((Usuario)) -- "HTTPS :443" --> HP[https-portal]
    U -- "HTTP :8080" --> NP[nginx-phpmyadmin]

    subgraph frontend-network
        HP --> NW[nginx-wordpress]
        NW -- "FastCGI :9000" --> WP[wordpress<br/>PHP-FPM]
        NP -- "FastCGI :9000" --> PMA[phpmyadmin<br/>PHP-FPM]
    end

    subgraph backend-network
        WP --> DB[(mariadb)]
        PMA --> DB
        INIT[db-init<br/>se ejecuta una vez] --> DB
    end
```

| Servicio | Imagen | Redes | Puertos publicados | Función |
|---|---|---|---|---|
| `mariadb` | `dhi.io/mariadb:13.2` | backend | **ninguno** | Base de datos |
| `db-init` | `dhi.io/mariadb:13.2` | backend | ninguno | Crea la BD y el usuario y después se detiene |
| `wordpress` | `dhi.io/wordpress:7.1-php8.4-fpm` | frontend + backend | ninguno | WordPress (PHP-FPM) |
| `nginx-wordpress` | `dhi.io/nginx:1` | frontend | ninguno | Servidor web delante de WordPress |
| `phpmyadmin` | `dhi.io/phpmyadmin:5.2-php-fpm` | frontend + backend | ninguno | phpMyAdmin (PHP-FPM) |
| `nginx-phpmyadmin` | `dhi.io/nginx:1` | frontend | `8080` | Servidor web delante de phpMyAdmin |
| `https-portal` | `steveltn/https-portal:1` | frontend | `80`, `443` | Proxy inverso + certificado Let's Encrypt |

> **¿Por qué hay nginx si la práctica no lo menciona?** Las imágenes endurecidas de WordPress y phpMyAdmin solo incluyen **PHP-FPM** (escuchan en el puerto 9000 por el protocolo FastCGI) y **no incluyen un servidor web**. Por eso se añaden dos contenedores `dhi.io/nginx` que reciben las peticiones HTTP y se las pasan a PHP. Ver [apartado 7](#7-problemas-encontrados-y-solución).

---

## 3. Estructura del repositorio

```
practica-03-02/
├── docker-compose.yml      # Definición de los servicios
├── nginx/
│   ├── wordpress.conf      # nginx → WordPress (PHP-FPM)
│   └── phpmyadmin.conf     # nginx → phpMyAdmin (PHP-FPM)
├── .env.example            # Variables necesarias (valores de ejemplo)
├── .gitignore              # Excluye el .env real
├── img/                    # Capturas de este documento
└── README.md
```

El archivo `.env` con las contraseñas reales **solo existe en el servidor** y está excluido del repositorio mediante `.gitignore`. Para desplegar se copia `.env.example` a `.env` y se rellenan los valores.

**`.env.example`**

```env
MARIADB_ROOT_PASSWORD=cambiar
MARIADB_DATABASE=wordpress
MARIADB_USER=wp_user
MARIADB_PASSWORD=cambiar
DOMAIN=ejemplo.duckdns.org
```

---

## 4. Descripción del `docker-compose.yml`

```yaml
services:

  mariadb:
    image: dhi.io/mariadb:13.2
    restart: always
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - backend-network
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  db-init:
    image: dhi.io/mariadb:13.2
    restart: "no"
    entrypoint: ["mariadb"]
    command:
      - "-hmariadb"
      - "-uroot"
      - "-p${MARIADB_ROOT_PASSWORD}"
      - "-e"
      - "CREATE DATABASE IF NOT EXISTS ${MARIADB_DATABASE}; CREATE USER IF NOT EXISTS '${MARIADB_USER}'@'%' IDENTIFIED BY '${MARIADB_PASSWORD}'; GRANT ALL PRIVILEGES ON ${MARIADB_DATABASE}.* TO '${MARIADB_USER}'@'%'; DELETE FROM mysql.global_priv WHERE User=''; DROP DATABASE IF EXISTS test; FLUSH PRIVILEGES;"
    depends_on:
      mariadb:
        condition: service_healthy
    networks:
      - backend-network

  wordpress:
    image: dhi.io/wordpress:7.1-php8.4-fpm
    restart: always
    environment:
      WORDPRESS_DB_HOST: mariadb
      WORDPRESS_DB_NAME: ${MARIADB_DATABASE}
      WORDPRESS_DB_USER: ${MARIADB_USER}
      WORDPRESS_DB_PASSWORD: ${MARIADB_PASSWORD}
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      db-init:
        condition: service_completed_successfully
    networks:
      - frontend-network
      - backend-network

  nginx-wordpress:
    image: dhi.io/nginx:1
    restart: always
    volumes:
      - wordpress_data:/var/www/html:ro
      - ./nginx/wordpress.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - wordpress
    networks:
      - frontend-network

  phpmyadmin:
    image: dhi.io/phpmyadmin:5.2-php-fpm
    restart: always
    environment:
      PMA_HOST: mariadb
    volumes:
      - phpmyadmin_data:/var/www/html
    depends_on:
      db-init:
        condition: service_completed_successfully
    networks:
      - frontend-network
      - backend-network

  nginx-phpmyadmin:
    image: dhi.io/nginx:1
    restart: always
    ports:
      - "8080:8080"
    volumes:
      - phpmyadmin_data:/var/www/html:ro
      - ./nginx/phpmyadmin.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - phpmyadmin
    networks:
      - frontend-network

  https-portal:
    image: steveltn/https-portal:1
    restart: always
    ports:
      - "80:80"
      - "443:443"
    environment:
      DOMAINS: '${DOMAIN} -> http://nginx-wordpress:80'
      STAGE: 'production'
    volumes:
      - https_portal_data:/var/lib/https-portal
    depends_on:
      - nginx-wordpress
    networks:
      - frontend-network

volumes:
  mariadb_data:
  wordpress_data:
  phpmyadmin_data:
  https_portal_data:

networks:
  frontend-network:
  backend-network:
```

### 4.1 Imágenes

Se usan las **Docker Hardened Images** (`dhi.io`): imágenes mínimas, sin shell ni gestor de paquetes en su variante *runtime*, que se ejecutan como usuario **no root**. Así se reduce la superficie de ataque. Se eligieron tags *runtime* (sin `-dev`, que incluye shell y se ejecuta como root) y sin `fips`, que pertenece al plan Enterprise.

### 4.2 Variables de entorno y `.env`

Todos los valores sensibles o configurables se leen del archivo `.env` con la sintaxis `${VARIABLE}`. De este modo el `docker-compose.yml` no contiene ninguna contraseña y se puede publicar en GitHub.

| Variable | Usada en |
|---|---|
| `MARIADB_ROOT_PASSWORD` | `mariadb` (contraseña de root) y `db-init` (para conectarse) |
| `MARIADB_DATABASE` | `db-init` (crea la BD) y `wordpress` (`WORDPRESS_DB_NAME`) |
| `MARIADB_USER` / `MARIADB_PASSWORD` | `db-init` (crea el usuario) y `wordpress` (credenciales de conexión) |
| `DOMAIN` | `https-portal` (dominio del certificado) |

`WORDPRESS_DB_HOST: mariadb` y `PMA_HOST: mariadb` funcionan porque, dentro de una red de Docker, **cada contenedor es accesible por el nombre de su servicio**.

### 4.3 Redes

- **`backend-network`**: red privada de la base de datos. En ella están `mariadb`, `db-init`, `wordpress` y `phpmyadmin`.
- **`frontend-network`**: red de los servicios que atienden peticiones web. En ella están `https-portal`, los dos `nginx`, `wordpress` y `phpmyadmin`.

`wordpress` y `phpmyadmin` están en **las dos redes** porque reciben peticiones de nginx (frontend) y además necesitan conectarse a MariaDB (backend). **MariaDB solo está en el backend** y **no tiene `ports:`**, por lo que no es accesible desde el host ni desde Internet.

### 4.4 Puertos

Solo publican puertos los servicios del frontend:

- `https-portal`: **80** (HTTP, necesario para la validación de Let's Encrypt y para redirigir a HTTPS) y **443** (HTTPS).
- `nginx-phpmyadmin`: **8080** (phpMyAdmin).

### 4.5 Volúmenes

Los volúmenes con nombre guardan los datos **fuera de los contenedores**, así que sobreviven aunque se borren o recreen:

| Volumen | Contenido |
|---|---|
| `mariadb_data` | Datos de la base de datos (`/var/lib/mysql`) |
| `wordpress_data` | Ficheros de WordPress (`/var/www/html`): temas, plugins, subidas… |
| `phpmyadmin_data` | Ficheros de phpMyAdmin |
| `https_portal_data` | Certificados de Let's Encrypt (evita volver a pedirlos en cada arranque) |

`wordpress_data` y `phpmyadmin_data` se **comparten** entre el contenedor PHP y su nginx. PHP los usa en lectura y escritura, y nginx los monta en **solo lectura** (`:ro`) para servir los ficheros estáticos (CSS, JS, imágenes).

### 4.6 Política de reinicio

`restart: always` hace que Docker vuelva a arrancar el contenedor si se detiene de forma inesperada y también cuando se reinicia el servidor. La excepción es `db-init` (`restart: "no"`): es una tarea que debe ejecutarse **una sola vez** y terminar.

### 4.7 Orden de arranque: `healthcheck` y `depends_on`

```
mariadb (healthy) ──► db-init (completed) ──► wordpress ──► nginx-wordpress ──► https-portal
                                          └─► phpmyadmin ──► nginx-phpmyadmin
```

- El **`healthcheck`** de MariaDB ejecuta cada 10 s el script `healthcheck.sh --connect --innodb_initialized`, que comprueba que el servidor **acepta conexiones** y que el motor InnoDB está inicializado. Hasta que no lo cumple, el contenedor no se marca como `healthy`.
- **`db-init`** espera a `condition: service_healthy`, es decir, a que MariaDB esté realmente lista y no solo arrancada.
- **`wordpress`** y **`phpmyadmin`** esperan a `condition: service_completed_successfully` de `db-init`, de modo que la base de datos y el usuario ya existen cuando arrancan.
- Los `nginx` y `https-portal` dependen del servicio al que reenvían las peticiones.

### 4.8 Servicio `db-init`

La imagen endurecida de MariaDB **solo aplica `MARIADB_ROOT_PASSWORD`** y no crea la base de datos ni el usuario a partir de `MARIADB_DATABASE`, `MARIADB_USER` y `MARIADB_PASSWORD` (ver [apartado 7](#7-problemas-encontrados-y-solución)). Por eso se añade un servicio que se ejecuta una vez y:

1. Crea la base de datos `wordpress` (`CREATE DATABASE IF NOT EXISTS`).
2. Crea el usuario `wp_user` y le da permisos solo sobre esa base de datos.
3. **Elimina los usuarios anónimos** y la **base de datos `test`** que MariaDB crea por defecto (endurecimiento, equivalente a `mariadb-secure-installation`).

Al usar `IF NOT EXISTS`, se puede ejecutar varias veces sin errores.

### 4.9 HTTPS-portal

- `DOMAINS: '${DOMAIN} -> http://nginx-wordpress:80'`: atiende las peticiones a `prac15-adasmk.duckdns.org` y las reenvía al contenedor `nginx-wordpress`.
- `STAGE: 'production'`: solicita un certificado **válido** de Let's Encrypt. Durante las pruebas se puede usar `staging` para no alcanzar los límites de Let's Encrypt.
- Renueva el certificado automáticamente antes de que caduque.

---

## 5. Configuración de nginx

### `nginx/wordpress.conf`

```nginx
pid /tmp/nginx.pid;
events { worker_connections 1024; }

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    client_max_body_size 64M;

    # Si https-portal indica que el visitante llegó por HTTPS, se lo decimos a WordPress
    map $http_x_forwarded_proto $fwd_https {
        https   on;
        default "";
    }

    server {
        listen 80;
        root  /var/www/html;
        index index.php;

        location / {
            try_files $uri $uri/ /index.php?$args;
        }

        location ~ \.php$ {
            include fastcgi_params;
            fastcgi_pass wordpress:9000;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param HTTPS $fwd_https;
        }

        location ~ /\.ht { deny all; }
    }
}
```

- `pid /tmp/nginx.pid`: la imagen de nginx se ejecuta como **no root** y no puede escribir en la ruta por defecto.
- `try_files … /index.php?$args`: permite los enlaces permanentes de WordPress.
- `fastcgi_pass wordpress:9000`: envía los `.php` al contenedor de WordPress (PHP-FPM).
- `map` + `fastcgi_param HTTPS`: https-portal recibe el tráfico cifrado y lo reenvía en HTTP con la cabecera `X-Forwarded-Proto: https`. Así WordPress sabe que la visita es por HTTPS y **no genera redirecciones infinitas ni contenido mixto**.
- `client_max_body_size 64M`: permite subir ficheros de hasta 64 MB.

### `nginx/phpmyadmin.conf`

Misma idea, escuchando en el puerto **8080** y enviando los `.php` a `phpmyadmin:9000`.

---

## 6. Pasos realizados en el despliegue

### 6.1 Instancia EC2

Instancia **Ubuntu**, tipo **t2.small**, **20 GB** de disco y una **IP elástica** asociada para que la IP no cambie al detener y arrancar la instancia.

![Instancia EC2](img/01-ec2-instancia.png)

### 6.2 Grupo de seguridad

Puertos de entrada abiertos: **22** (SSH), **80** (HTTP), **443** (HTTPS) y **8080** (phpMyAdmin). El **3306 no se abre**.

![Grupo de seguridad](img/02-security-group.png)

### 6.3 Dominio

Se registra el subdominio `prac15-adasmk.duckdns.org` en **DuckDNS** apuntando a la IP elástica de la instancia.

![DuckDNS](img/03-duckdns.png)

### 6.4 Docker y repositorio

```bash
# Instalar Docker y Docker Compose
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER      # volver a iniciar sesión después

# Detener la práctica anterior que usaba los puertos 80/443/8080
docker compose -p practica-https down

# Clonar el repositorio y crear el .env
git clone https://github.com/adas198780/practica-03-02.git
cd practica-03-02
cp .env.example .env
nano .env                          # contraseñas reales y DOMAIN
```

### 6.5 Imágenes endurecidas

```bash
docker login dhi.io                # cuenta de Docker Hub
```

Los tags se eligieron en el catálogo de *Hardened Images* de Docker Hub, escogiendo siempre la variante **sin `fips` y sin `dev`**:

![Catálogo DHI - MariaDB](img/04-dhi-mariadb-tag.png)

```bash
docker pull dhi.io/mariadb:13.2
docker pull dhi.io/wordpress:7.1-php8.4-fpm
docker pull dhi.io/phpmyadmin:5.2-php-fpm
docker pull dhi.io/nginx:1
```

Como las imágenes *runtime* no tienen shell, se comprobó con `docker image inspect` cómo arranca MariaDB y con `docker export` que incluye el script `healthcheck.sh` que usa el `healthcheck`:

```bash
docker image inspect dhi.io/mariadb:13.2 --format 'Entrypoint={{json .Config.Entrypoint}} Cmd={{json .Config.Cmd}}'
docker create --name tmp dhi.io/mariadb:13.2
docker export tmp | tar -t | grep -E 'healthcheck|mariadb-admin'
docker rm tmp
```

![Comprobaciones de la imagen de MariaDB](img/05-mariadb-comprobaciones.png)

Resultado: `Cmd=["mariadbd"]` (arranca el servidor por sí sola, no hace falta `command:`) y `healthcheck.sh` está incluido.

### 6.6 Validación y arranque

```bash
docker compose config > /dev/null && echo "YAML OK"
docker compose up -d
docker compose ps
```

![Tags y validación del YAML](img/06-compose-tags.png)

![docker compose up y ps](img/07-compose-up-ps.png)

En `docker compose ps` se ve que **MariaDB solo expone `3306/tcp` internamente** (sin `0.0.0.0:`), mientras que `https-portal` publica 80 y 443 y `nginx-phpmyadmin` publica 8080.

### 6.7 Certificado HTTPS

```bash
docker compose logs -f https-portal
```

![Certificado de Let's Encrypt](img/08-https-portal-certificado.png)

Let's Encrypt verifica el dominio (`prac15-adasmk.duckdns.org verified!`) y firma el certificado (`Certificate signed!`).

---

## 7. Problemas encontrados y solución

### 7.1 Las imágenes de WordPress y phpMyAdmin no tienen servidor web

Las imágenes `dhi.io/wordpress` y `dhi.io/phpmyadmin` solo ejecutan **PHP-FPM** en el puerto 9000 (protocolo FastCGI, no HTTP). HTTPS-portal y el navegador hablan HTTP, así que no pueden comunicarse con ellas directamente.

**Solución:** añadir dos contenedores `dhi.io/nginx` (también endurecidos) que actúan de servidor web. Sirven los ficheros estáticos desde el volumen compartido y pasan los `.php` a PHP-FPM.

### 7.2 *Error establishing a database connection*

Tras el primer arranque, WordPress mostraba este error:

![Error de conexión a la base de datos](img/09-error-db.png)

Diagnóstico:

```bash
# El usuario de WordPress no puede conectarse
docker compose exec mariadb mariadb -u wp_user -p****** -e "SHOW DATABASES;"
# Como root sí, pero no existen ni la base de datos 'wordpress' ni el usuario 'wp_user'
docker compose exec mariadb mariadb -uroot -p****** -e "SELECT user,host FROM mysql.user; SHOW DATABASES;"
# Variables que conoce la imagen
docker image inspect dhi.io/mariadb:13.2 --format '{{json .Config.Env}}'
```

![Diagnóstico de MariaDB](img/10-diagnostico-mariadb.png)

Conclusiones:

- La imagen **sí aplica** `MARIADB_ROOT_PASSWORD`, porque root entra con la contraseña del `.env`.
- **No crea** la base de datos ni el usuario indicados en `MARIADB_DATABASE`, `MARIADB_USER` y `MARIADB_PASSWORD`.
- Además, quedan los **usuarios anónimos** (filas con *User* vacío) y la base de datos **`test`** que MariaDB crea por defecto, lo cual es inseguro.

**Solución:** el servicio **`db-init`** ([apartado 4.8](#48-servicio-db-init)), que crea la base de datos y el usuario con los valores del `.env`, elimina los usuarios anónimos y la base de datos `test`, y hace que WordPress y phpMyAdmin no arranquen hasta que haya terminado.

![db-init funcionando](img/11-db-init-solucion.png)

`db-init` aparece como **Exited** (terminó correctamente) y `wp_user` ya puede ver la base de datos `wordpress`.

---

## 8. Comprobaciones finales

### WordPress por HTTPS

**https://prac15-adasmk.duckdns.org**

![WordPress instalado](img/12-wordpress-instalado.png)

### phpMyAdmin

`http://<IP_ELÁSTICA>:8080`: conexión al servidor `mariadb` por TCP/IP. Aparece la base de datos `wordpress` y ya no aparece la base de datos `test`. El servidor web es **nginx**.

![phpMyAdmin](img/13-phpmyadmin.png)

### Resumen

| Comprobación | Resultado |
|---|---|
| WordPress accesible por HTTPS con certificado válido | ✅ |
| phpMyAdmin conecta con MariaDB | ✅ |
| MariaDB sin puertos publicados (no accesible desde fuera) | ✅ |
| MariaDB `healthy` antes de arrancar el resto | ✅ |
| Contenedores con `restart: always` | ✅ |
| Contraseñas solo en `.env` (no en GitHub) | ✅ |

---

## 9. Posibles mejoras

- **phpMyAdmin por HTTPS** o accesible solo desde la IP del administrador (regla del grupo de seguridad) en lugar de dejar el puerto 8080 abierto a todo el mundo.
- Usar **Docker secrets** en lugar de variables de entorno para las contraseñas.
- **Copias de seguridad** periódicas del volumen `mariadb_data` (por ejemplo con `mariadb-dump`).
- Fijar las imágenes por **digest** (`@sha256:…`) para que el despliegue sea totalmente reproducible.
