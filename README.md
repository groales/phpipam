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
- La red Docker externa `proxy` ya debe existir, porque `compose.override.yaml` conecta allí el frontend. Si se usa un proxy inverso, únalo también a esta red.
- Sin proxy, use `docker compose -f compose.yaml ...` para omitir el override.
- El puerto interno web es `80`. El archivo base lo publica como `8002:80`; el override lo elimina para que el acceso sea solo a través de `proxy`.
- MariaDB escucha internamente en `3306`; no se publica al host.
- phpIPAM requiere las capacidades `NET_ADMIN` y `NET_RAW` para las funciones de ping y SNMP. Las imágenes documentan que Docker rootless no está soportado.

## Despliegue clonando con Git

Cuando este repositorio esté disponible en un remoto Git autorizado, clone su URL y entre en la carpeta:

```sh
git clone <URL_DEL_REPOSITORIO> phpipam
cd phpipam
cp .env.example .env
```

Edite `.env`, configure una contraseña única y robusta en `DB_PASSWORD`, y compruebe que la red `proxy` existe. A continuación:

```sh
docker compose config --quiet
docker compose up -d --pull always
```

No se configura ni publica un remoto desde este proyecto local.

## Despliegue manual sin Git

Copie `compose.yaml`, `compose.override.yaml` y `.env.example` en una carpeta de proyecto. Cree `.env` a partir del ejemplo, edite `DB_PASSWORD` y cree la red externa si todavía no existe:

```sh
docker network create proxy
```

Si ya existe, no es necesario volver a crearla. Valide y levante los servicios:

```sh
docker compose config --quiet
docker compose up -d --pull always
docker compose ps
```

Con el override predeterminado, configure el proxy inverso para enrutar a `phpipam-www:80` dentro de la red `proxy`. Para acceder directamente por `http://<host>:8002`, omita el override en los comandos Compose, por ejemplo `docker compose -f compose.yaml up -d --pull always`.

Al primer arranque, abra phpIPAM y complete el asistente de instalación. Después cambie `IPAM_DISABLE_INSTALLER=true` en `.env` y aplique el cambio con `docker compose up -d`.

## Variables de entorno

- `DB_NAME`: base de datos; valor predeterminado `phpipam`.
- `DB_USER`: usuario de la aplicación; valor predeterminado `phpipam`.
- `DB_PASSWORD`: contraseña de la base de datos; obligatoria y nunca debe añadirse al repositorio.
- `SCAN_INTERVAL`: frecuencia del cron; valor predeterminado `1h`.
- `IPAM_DISABLE_INSTALLER`: `false` inicialmente; cambie a `true` al terminar el asistente de instalación.

Compose lee automáticamente el archivo local `.env`. También se pueden pasar variables con `docker compose run -e ...` o usando `env_file:`/`environment:` en Compose. No introduzca contraseñas en imágenes, repositorios ni registros; la documentación de las imágenes también admite variables terminadas en `_FILE` para cargar secretos desde archivos.

## Persistencia y operación

- `./data/mariadb`: archivos de la base de datos MariaDB.
- `./data/logo`: logos personalizados de phpIPAM.
- `./data/ca-certs`: certificados raíz personalizados de confianza, montados en solo lectura.
- `.env`: configuración sensible local, excluida de Git.

Haga copias de seguridad coherentes de la base de datos y guarde una copia segura de `.env`. No borre `data/mariadb` al actualizar o recrear contenedores: contiene la información de phpIPAM. Solo debe ejecutarse una instancia del servicio `phpipam-cron`.

Comandos comunes:

```sh
docker compose ps
docker compose logs -f phpipam-www phpipam-db
docker compose pull
docker compose up -d --pull always
docker compose down
```

`docker compose down` conserva los archivos de `data/`. No use `docker compose down -v` salvo que quiera eliminar explícitamente los volúmenes Docker asociados; los datos principales aquí se almacenan en la carpeta del proyecto.

## Actualización y seguridad

Revise las notas de la versión de phpIPAM y haga una copia de seguridad antes de actualizar. La etiqueta `latest` puede incorporar una nueva versión al descargar imágenes; valide los cambios en un entorno de pruebas si la instancia es crítica. Las variables de inicialización de MariaDB no cambian automáticamente usuarios ni contraseñas en una base ya creada.

Proteja `.env` con permisos adecuados y use una contraseña única. No exponga MariaDB directamente al host. En producción, publique la interfaz mediante un proxy inverso con HTTPS y restrinja quién puede acceder a la red `proxy`. Tras completar el asistente, desactive el instalador con `IPAM_DISABLE_INSTALLER=true`. Las capacidades de red se conceden porque las funciones de ping/SNMP las requieren; valore si esas funciones son necesarias para su uso.
