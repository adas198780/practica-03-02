# Práctica 3.2: WordPress con Docker Compose y HTTPS

- **Repositorio:** https://github.com/adas198780/practica-03-02
- **URL del sitio:** https://prac15-adasmk.duckdns.org

En esta práctica he desplegado WordPress en una instancia EC2 de AWS usando Docker Compose, con MariaDB, phpMyAdmin y HTTPS-portal para el certificado de Let's Encrypt. Las imágenes de WordPress, MariaDB y phpMyAdmin son las Docker Hardened Images (`dhi.io`).

## Archivos del repositorio

```
docker-compose.yml
nginx/wordpress.conf
nginx/phpmyadmin.conf
.env.example
.gitignore
README.md
```

El archivo `.env` con las contraseñas solo está en el servidor (está en el `.gitignore`). En el repositorio se incluye `.env.example` con las variables necesarias:

```env
MARIADB_ROOT_PASSWORD=cambiar
MARIADB_DATABASE=wordpress
MARIADB_USER=wp_user
MARIADB_PASSWORD=cambiar
DOMAIN=ejemplo.duckdns.org
```

## Configuración del docker-compose.yml

Servicios:

| Servicio | Imagen | Redes | Puertos |
|---|---|---|---|
| mariadb | `dhi.io/mariadb:13.2` | backend | - |
| db-init | `dhi.io/mariadb:13.2` | backend | - |
| wordpress | `dhi.io/wordpress:7.1-php8.4-fpm` | frontend, backend | - |
| nginx-wordpress | `dhi.io/nginx:1` | frontend | - |
| phpmyadmin | `dhi.io/phpmyadmin:5.2-php-fpm` | frontend, backend | - |
| nginx-phpmyadmin | `dhi.io/nginx:1` | frontend | 8080 |
| https-portal | `steveltn/https-portal:1` | frontend | 80, 443 |

Algunos detalles:

- **Redes:** MariaDB solo está en `backend-network` y no publica ningún puerto, así que no se puede acceder a ella desde fuera. WordPress y phpMyAdmin están en las dos redes porque necesitan conectarse a la base de datos.
- **Variables:** todas se leen del `.env` con `${VARIABLE}`.
- **Volúmenes:** los datos de MariaDB, WordPress, phpMyAdmin y los certificados se guardan en volúmenes para no perderlos al recrear los contenedores.
- **Reinicio:** todos los servicios tienen `restart: always`, menos `db-init`, que solo se ejecuta una vez.
- **Orden de arranque:** MariaDB tiene un `healthcheck` (`healthcheck.sh --connect --innodb_initialized`). `db-init` espera a que MariaDB esté `healthy`, y WordPress y phpMyAdmin esperan a que `db-init` termine.
- **HTTPS-portal:** `DOMAINS: '${DOMAIN} -> http://nginx-wordpress:80'` y `STAGE: 'production'`.

### Por qué hay nginx y db-init

Al usar las imágenes `dhi.io` me encontré con dos cosas que no esperaba:

1. Las imágenes de WordPress y phpMyAdmin solo traen PHP-FPM (puerto 9000) y no tienen servidor web, así que he añadido un contenedor `dhi.io/nginx` delante de cada una. La configuración está en la carpeta `nginx/`.
2. La imagen de MariaDB solo usa `MARIADB_ROOT_PASSWORD` y no crea la base de datos ni el usuario. WordPress daba *Error establishing a database connection*. Para solucionarlo he añadido el servicio `db-init`, que crea la base de datos y el usuario con los datos del `.env` (y borra los usuarios anónimos y la base de datos `test`).

![Error de conexión](img/09-error-db.png)

![db-init](img/11-db-init-solucion.png)

## Pasos del despliegue

**1. Instancia EC2** t2.small con 20 GB e IP elástica.

![EC2](img/01-ec2-instancia.png)

**2. Grupo de seguridad** con los puertos 22, 80, 443 y 8080.

![Grupo de seguridad](img/02-security-group.png)

**3. Dominio** en DuckDNS apuntando a la IP elástica.

![DuckDNS](img/03-duckdns.png)

**4. Preparar el servidor** (Docker ya estaba instalado de la práctica anterior):

```bash
docker compose -p practica-https down      # parar la práctica anterior
git clone https://github.com/adas198780/practica-03-02.git
cd practica-03-02
cp .env.example .env
nano .env
```

**5. Descargar las imágenes:**

```bash
docker login dhi.io
docker pull dhi.io/mariadb:13.2
docker pull dhi.io/wordpress:7.1-php8.4-fpm
docker pull dhi.io/phpmyadmin:5.2-php-fpm
docker pull dhi.io/nginx:1
```

**6. Arrancar los contenedores:**

```bash
docker compose up -d
docker compose ps
```

![docker compose ps](img/07-compose-up-ps.png)

**7. Comprobar el certificado:**

```bash
docker compose logs https-portal
```

![Certificado](img/08-https-portal-certificado.png)

## Resultado

WordPress funcionando en https://prac15-adasmk.duckdns.org:

![WordPress](img/12-wordpress-instalado.png)

phpMyAdmin en el puerto 8080 con la base de datos `wordpress`:

![phpMyAdmin](img/13-phpmyadmin.png)
