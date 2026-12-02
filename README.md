# phpIPAM con Docker Compose

phpIPAM es una aplicación web de código abierto para gestionar direcciones IP (IPAM), subredes y descubrimiento de red. Este proyecto usa las imágenes mantenidas por el proyecto phpipam para la web y cron, y la imagen oficial de MariaDB para almacenar sus datos.

## Enlaces oficiales

- Aplicación phpIPAM: https://phpipam.net/
- Código fuente de phpIPAM: https://github.com/phpipam/phpipam
- Documentación y origen de las imágenes Docker phpipam: https://github.com/phpipam-docker/phpipam-docker
- Imagen web: https://hub.docker.com/r/phpipam/phpipam-www
- Imagen cron: https://hub.docker.com/r/phpipam/phpipam-cron
- Imagen oficial MariaDB: https://hub.docker.com/_/mariadb

Las imágenes `phpipam/phpipam-www` y `phpipam/phpipam-cron` las mantiene el proyecto phpipam; MariaDB es una imagen oficial de Docker. Se conserva `latest` como en la configuración solicitada. Para despliegues controlados, evalúe fijar tags versionados y actualizar deliberadamente.

## Requisitos y puertos

- Docker Engine y Docker Compose v2.
- Para publicar mediante un proxy tipo NGINX Proxy Manager o Cloudflare Tunnel, la red Docker externa `proxy` debe existir. `compose.override.yaml` conecta allí el frontend, quita la publicación directa del puerto y activa `IPAM_TRUST_X_FORWARDED=true` para respetar el esquema HTTPS indicado por el proxy.
- Activa esa opción solo cuando el acceso pase por un proxy de confianza que controle o reescriba los encabezados `X-Forwarded-*`; aceptarlos de clientes no confiables puede permitir suplantar información de la solicitud.
- `compose.override.example.yaml` es la plantilla versionada en Git. Cópiala como `compose.override.yaml` y adapta la red según la instalación local; el archivo local `compose.override.yaml` no se sincroniza en Git.
- Sin proxy, usa `docker compose -f compose.yaml ...` para omitir el override y publicar el puerto del archivo base.
- El puerto interno web es `80`. El archivo base lo publica como `8002:80`; el override lo elimina para que el acceso sea solo a través de `proxy`.
- MariaDB escucha internamente en `3306`; no se publica al host.
- phpIPAM requiere las capacidades `NET_ADMIN` y `NET_RAW` para las funciones de ping y SNMP. Las imágenes documentan que Docker rootless no está soportado.

## Despliegue clonando con Git

Cuando este repositorio esté disponible en un remoto Git autorizado, clone su URL y entre en la carpeta:

```sh
git clone https://github.com/groales/phpipam phpipam
cd phpipam
cp .env.example .env
```

Edite `.env` y configure contraseñas robustas y diferentes en `DB_PASSWORD` y `DB_ROOT_PASSWORD`. Para publicar con NGINX Proxy Manager o Cloudflare Tunnel, copie la plantilla versionada del override:

```sh
cp compose.override.example.yaml compose.override.yaml
```

Asegúrese de que la red externa `proxy` exista y conecte a ella el contenedor del proxy. Sin proxy, omita la creación del override para conservar la publicación directa `8002:80`. A continuación:

```sh
docker compose config --quiet
docker compose up -d --pull always
```

## Despliegue manual sin Git

Copie `compose.yaml`, `compose.override.example.yaml` y `.env.example` en una carpeta de proyecto. Cree `.env` a partir del ejemplo y configure contraseñas diferentes en `DB_PASSWORD` y `DB_ROOT_PASSWORD`. Si publicará mediante NGINX Proxy Manager o Cloudflare Tunnel, cree el override local y la red externa:

```sh
cp compose.override.example.yaml compose.override.yaml
docker network create proxy
```

Si la red ya existe, no es necesario volver a crearla. Si no usará proxy, no cree `compose.override.yaml`: el archivo base publicará `8002:80`. Valide y levante los servicios:

```sh
docker compose config --quiet
docker compose up -d --pull always
docker compose ps
```

Con el override activo, configure NGINX Proxy Manager o Cloudflare Tunnel para enrutar a `phpipam-www:80` por la red `proxy`; no se publica `8002` en el host. Sin override, acceda directamente por `http://<host>:8002`.

En una base vacía, abra phpIPAM y complete el asistente de instalación automática. Use `root` como usuario MariaDB y `DB_ROOT_PASSWORD` como contraseña; mantenga seleccionadas las opciones para crear la base de datos y los permisos. `DB_USER` y `DB_PASSWORD` definen la cuenta de aplicación que el asistente creará. Tras instalar, cambie `IPAM_DISABLE_INSTALLER=true` en `.env` y aplíquelo con `docker compose up -d`. La contraseña root permite administración desde la red interna Compose; MariaDB no publica su puerto al host. Durante la instalación, limite el acceso al asistente a una red privada o HTTPS confiable.

## Variables de entorno

- `DB_NAME`: base de datos; valor predeterminado `phpipam`.
- `DB_USER`: usuario de la aplicación; valor predeterminado `phpipam`.
- `DB_PASSWORD`: contraseña de la cuenta de aplicación que crea el asistente; obligatoria y nunca debe añadirse al repositorio.
- `DB_ROOT_PASSWORD`: contraseña administrativa que usa el asistente para crear el esquema y conceder permisos; usa una contraseña distinta, robusta y nunca la añadas al repositorio.
- `SCAN_INTERVAL`: frecuencia del cron; valor predeterminado `1h`.
- `IPAM_DISABLE_INSTALLER`: `false` inicialmente; cambie a `true` al terminar el asistente de instalación.
- `IPAM_TRUST_X_FORWARDED`: lo habilita el override para el proxy de confianza; no se aplica al despliegue directo sin proxy.

Compose lee automáticamente el archivo local `.env`. 

## Archivos de configuración

Los siguientes archivos están incluidos en secciones desplegables para consultar o copiar su contenido. `.env.example` es una plantilla; copia a `.env` y reemplaza los valores de `DB_PASSWORD` y `DB_ROOT_PASSWORD` por contraseñas distintas y seguras. No guardes el `.env` real en Git.

<details>
<summary>compose.yaml</summary>

```yaml
services:
  phpipam-www:
    container_name: phpipam-www
    image: phpipam/phpipam-www:latest
    ports:
      - "8002:80"
    restart: unless-stopped
    environment:
      TZ: ${TZ:-Europe/Madrid}
      IPAM_DATABASE_HOST: phpipam-db
      IPAM_DATABASE_USER: ${DB_USER:-phpipam}
      IPAM_DATABASE_PASS: ${DB_PASSWORD:?Define DB_PASSWORD en .env}
      IPAM_DATABASE_NAME: ${DB_NAME:-phpipam}
      IPAM_DATABASE_PORT: 3306
      IPAM_DATABASE_WEBHOST: "%"
      IPAM_DISABLE_INSTALLER: ${IPAM_DISABLE_INSTALLER:-false}
    cap_add:
      - NET_ADMIN
      - NET_RAW
    depends_on:
      phpipam-db:
        condition: service_healthy

  phpipam-cron:
    container_name: phpipam-cron
    image: phpipam/phpipam-cron:latest
    restart: unless-stopped
    environment:
      TZ: ${TZ:-Europe/Madrid}
      IPAM_DATABASE_HOST: phpipam-db
      IPAM_DATABASE_USER: ${DB_USER:-phpipam}
      IPAM_DATABASE_PASS: ${DB_PASSWORD:?Define DB_PASSWORD en .env}
      IPAM_DATABASE_NAME: ${DB_NAME:-phpipam}
      IPAM_DATABASE_PORT: 3306
      IPAM_DATABASE_WEBHOST: "%"
      SCAN_INTERVAL: ${SCAN_INTERVAL:-1h}
    cap_add:
      - NET_ADMIN
      - NET_RAW
    depends_on:
      phpipam-db:
        condition: service_healthy

  phpipam-db:
    container_name: phpipam-db
    image: mariadb:12
    restart: unless-stopped
    environment:
      TZ: ${TZ:-Europe/Madrid}
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?Define DB_ROOT_PASSWORD en .env}
      MARIADB_ROOT_HOST: "%"
    volumes:
      - phpipam_db:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

volumes:
  phpipam_db:
    name: phpipam_db
```

</details>

<details>
<summary>.env.example</summary>

```dotenv
# Configuración general
TZ=Europe/Madrid

# Base de datos: contraseñas distintas, largas y únicas.
DB_NAME=phpipam
DB_USER=phpipam
DB_PASSWORD=CAMBIAR_POR_PASSWORD_SEGURO
DB_ROOT_PASSWORD=CAMBIAR_POR_OTRO_PASSWORD_SEGURO

# Intervalo de escaneo del contenedor cron.
SCAN_INTERVAL=1h

# Cambiar a true después de completar la instalación web.
IPAM_DISABLE_INSTALLER=false
```

</details>

<details>
<summary>compose.override.example.yaml</summary>

```yaml
# Plantilla versionada para publicar phpIPAM mediante un proxy inverso,
# por ejemplo NGINX Proxy Manager o Cloudflare Tunnel.
# Copiar a compose.override.yaml y ajustar la red externa si es necesario.
services:
  phpipam-www:
    environment:
      IPAM_TRUST_X_FORWARDED: "true"
    ports: !reset []
    networks:
      - proxy
      - default

networks:
  default:
  proxy:
    external: true
```

</details>

## Persistencia y operación

- `phpipam_db` (volumen Docker nombrado): archivos de la base de datos MariaDB, montados en `/var/lib/mysql`.
- `.env`: configuración sensible local, excluida de Git.

Haga copias de seguridad coherentes de la base de datos y guarde una copia segura de `.env`. El volumen `phpipam_db` sobrevive a `docker compose down` y a la recreación de contenedores. No lo elimine si necesita conservar la base de datos. Solo debe ejecutarse una instancia del servicio `phpipam-cron`.

Comandos comunes:

```sh
docker compose ps
docker compose logs -f phpipam-www phpipam-db
docker compose pull
docker compose up -d --pull always
docker compose down
```

`docker compose down` conserva los datos del directorio `data/` y del volumen nombrado `phpipam_db`. No use `docker compose down -v` ni `docker volume rm phpipam_db` salvo que quiera borrar deliberadamente los datos de MariaDB.

## Actualización y seguridad

Revise las notas de la versión de phpIPAM y haga una copia de seguridad antes de actualizar. La etiqueta `latest` puede incorporar una nueva versión al descargar imágenes; valide los cambios en un entorno de pruebas si la instancia es crítica. Las variables de inicialización de MariaDB no cambian automáticamente usuarios ni contraseñas en una base ya creada.

Proteja `.env` con permisos adecuados y use una contraseña única. No exponga MariaDB directamente al host. En producción, publique la interfaz mediante un proxy inverso con HTTPS y restrinja quién puede acceder a la red `proxy`. Tras completar el asistente, desactive el instalador con `IPAM_DISABLE_INSTALLER=true`. Las capacidades de red se conceden porque las funciones de ping/SNMP las requieren; valore si esas funciones son necesarias para su uso.
