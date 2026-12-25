# Docker Data Persistence — Quick Handbook

How to discover which files and directories in a Docker container need persistent storage, and how to configure them on Windows Docker Desktop and Linux.

## 1. Why persistence matters

A container has a writable filesystem layer. Files written there normally survive stops and restarts of that same container, but disappear when the container is removed or replaced.

A volume or bind mount stores data separately from the container's writable layer.

| Storage | Survives container removal? | Typical use |
|---|---|---|
| Container writable layer | No | Temporary application files |
| Named volume | Yes, unless the volume itself is deleted | Database data, uploaded files |
| Bind mount | Yes, while the host files remain | Configuration, source code, selected data |
| tmpfs | No | Temporary in-memory files on supported Linux containers |

Persistence is not a backup. A volume can still be deleted, corrupted or lost with its host.

## 2. Discover declared volume paths from an image

~~~bash
docker image inspect mariadb:11 --format '{{json .Config.Volumes}}'
~~~

Use the image and tag you actually intend to deploy. Pull the image first if it is not present locally.

Example output:

~~~json
{"/var/lib/mysql":{}}
~~~

This means that the image declares /var/lib/mysql as a volume destination. These paths are useful clues, but an image may not declare every important directory. A null result does not mean the application has no persistent data.

| Part | Meaning |
|---|---|
| docker image inspect | Read image metadata. |
| --format | Choose a specific output format using a Go template. |
| .Config.Volumes | Volumes declared in image configuration. |
| json | Format the selected value as JSON. |

Also read the documentation for your exact image version and any settings that change data locations.

## 3. Discover where a running application has written files

Find its container name:

~~~bash
docker ps -a
~~~

Inspect changes:

~~~bash
docker diff my-container
~~~

Example output:

~~~text
C /var
C /var/lib
A /var/lib/myapp
A /var/lib/myapp/database.db
D /tmp/oldfile
~~~

| Letter | Meaning |
|---|---|
| A | Added |
| C | Changed |
| D | Deleted |

Run your application normally, create some test data, and compare docker diff output before and after. This reveals changes in the container writable layer.

Important: docker diff does not show every file written inside mounted volumes. A path appearing in docker diff does not automatically need persistence. Caches, temporary files, logs and generated runtime files may not need to be saved.

## 4. Inspect the mounts already in use

~~~bash
docker inspect my-container --format '{{json .Mounts}}'
~~~

For a simpler view:

~~~bash
docker inspect my-container --format '{{range .Mounts}}{{println .Type .Name .Source "->" .Destination}}{{end}}'
~~~

The exact quoting can differ in older PowerShell versions; the JSON command above is the most portable starting point.

| Field | Meaning |
|---|---|
| Type | volume, bind or another mount type |
| Name | Named volume name, if applicable |
| Source | Host or Docker-managed storage location |
| Destination | Path where the mount appears inside the container |
| RW | Whether the mount is writable |

A mount's Destination is the path to use on the container side of your Docker or Compose configuration.

## 5. Inspect the container filesystem manually

~~~bash
docker exec -it my-container sh
~~~

Inside the container:

~~~sh
pwd
ls -lah
ls -lah /var/lib
du -sh /var/lib/* 2>/dev/null
exit
~~~

- ls lists files and directories.
- du shows disk usage; -s summarizes and -h uses readable sizes.
- 2>/dev/null hides error messages in a Unix shell.

Some minimal or distroless images do not contain sh, ls or du. Do not modify a production image just to install diagnostic tools. Prefer its documented data paths and application commands.

## 6. A short, reusable inspection script

This script inspects an existing container. It does not change files, stop containers, delete volumes or print the complete container environment, which may contain credentials.

### Windows PowerShell — inspect-persistence.ps1

~~~powershell
param([Parameter(Mandatory=$true)][string]$Container)

Write-Host "=== Image ==="
$imageId = docker inspect --type container --format '{{.Image}}' $Container
if ($LASTEXITCODE -ne 0) { exit 1 }
docker image inspect $imageId --format '{{json .Config.Volumes}}'

Write-Host "=== Existing mounts ==="
docker inspect --type container $Container --format '{{json .Mounts}}'

Write-Host "=== Writable-layer changes ==="
docker diff $Container
~~~

Usage:

~~~powershell
.\inspect-persistence.ps1 -Container my-container
~~~

If execution policy blocks your local script, use the individual commands instead or follow your organization's approved script policy. Do not lower system-wide security settings just for this script.

### Linux Bash — inspect-persistence.sh

~~~bash
#!/usr/bin/env bash
set -euo pipefail

container="${1:?Usage: bash inspect-persistence.sh CONTAINER}"

echo "=== Image-declared volumes ==="
image_id=$(docker inspect --type container --format '{{.Image}}' "$container")
docker image inspect "$image_id" --format '{{json .Config.Volumes}}'

echo "=== Existing mounts ==="
docker inspect --type container "$container" --format '{{json .Mounts}}'

echo "=== Writable-layer changes ==="
docker diff "$container"
~~~

Usage:

~~~bash
bash inspect-persistence.sh my-container
~~~

Run only against an authorized local or remote Docker engine. The output is a list of clues to review, not an automatic list of required persistent directories.

## 7. Common application data paths

| Application / image | Typical container destination |
|---|---|
| MariaDB official image | /var/lib/mysql |
| MySQL official image | /var/lib/mysql |
| MongoDB official image | /data/db (also /data/configdb where needed) |
| Redis official image | /data (configure Redis persistence if required) |
| PostgreSQL official image 17 and older | /var/lib/postgresql/data |
| PostgreSQL official image 18 and newer | /var/lib/postgresql |
| Jenkins | /var/jenkins_home |
| Grafana | /var/lib/grafana |
| Django user uploads | Configured MEDIA_ROOT; e.g. /app/media |
| SQLite-backed application | Directory containing database and associated files |
| NGINX static files/configuration | Chosen document root/config path, commonly supplied by image or read-only bind mount |

Paths depend on exact image, tag and configuration. PostgreSQL 18 changed the official image volume layout; do not use a new image's directory path for an older database without a proper migration.

React production assets and Django static assets can usually be rebuilt. User-uploaded media generally needs persistent storage. Object storage such as S3 may replace the need for a local media volume.

## 8. Make a named volume persistent

Command-line version:

~~~bash
docker volume create app-data
docker run --name app-test --mount type=volume,source=app-data,target=/data busybox:1.36 sh -c 'echo hello > /data/example.txt'
~~~

The same mount using short syntax:

~~~bash
docker run --rm -v app-data:/data busybox:1.36 cat /data/example.txt
~~~

| Component | Meaning |
|---|---|
| app-data | Custom volume name |
| /data | Container destination |
| type=volume | Docker-managed persistent volume |
| --rm | Remove the temporary container when it exits, not the named volume |

After you remove the stopped app-test container, the volume data remains:

~~~bash
docker rm app-test
docker run --rm -v app-data:/data:ro busybox:1.36 cat /data/example.txt
~~~

Expected output: hello. The :ro suffix makes this test mount read-only. Use a unique disposable volume/container name if these names already exist.

## 9. Docker Compose usage

Example MariaDB configuration:

~~~yaml
services:
  mariadb:
    image: mariadb:11
    env_file:
      - .env
    volumes:
      - database-data:/var/lib/mysql

volumes:
  database-data:
~~~

Create a private .env file with the required MariaDB initialization settings, including MARIADB_ROOT_PASSWORD and any needed application user/database settings. Keep credentials out of Git; prefer supported secret-management methods for production. No public database port is required for communication between Compose services.

The first volumes key attaches the storage to the service. The top-level volumes key declares the named volume. Compose normally prefixes the actual volume name with the project name.

Long syntax alternative (inside the service):

~~~yaml
volumes:
  - type: volume
    source: database-data
    target: /var/lib/mysql
~~~

## 10. Bind mounts — Windows and Linux

A bind mount maps a specific directory from the Docker host into a container. Useful when you want to manage files directly.

Linux example:

~~~bash
mkdir -p "$HOME/app-data"
docker run --rm --mount "type=bind,source=$HOME/app-data,target=/data" busybox:1.36 ls /data
~~~

Windows PowerShell example with Docker Desktop running Linux containers:

~~~powershell
New-Item -ItemType Directory -Force "$HOME\app-data"
docker run --rm --mount "type=bind,source=$HOME\app-data,target=/data" busybox:1.36 ls /data
~~~

Compose relative directory:

~~~yaml
volumes:
  - ./data:/data
  - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
~~~

The second entry is a read-only configuration file mount; ensure the file exists. On Linux, check ownership, permissions and SELinux labels rather than using chmod 777. Bind paths belong to the Docker daemon's host, not necessarily the client machine when connecting remotely.

Named volumes on native Linux commonly reside below Docker's data root; inspect rather than assuming a fixed path. On Docker Desktop they are generally managed inside its Linux environment. Do not manipulate Docker's internal storage directories directly.

## 11. Manage and protect your volumes

~~~bash
docker volume ls
docker volume inspect app-data
docker system df -v
~~~

- volume ls lists volumes.
- volume inspect shows metadata, including its mountpoint.
- system df -v shows storage usage.

docker compose down normally retains named volumes. docker compose down -v removes volumes covered by that command, so do not use -v when you want to preserve your database.

docker volume rm and docker volume prune can delete data. Review exact volumes and backups before deleting anything. Removing a container is not the same as removing its named volume.

For existing databases, take a consistent database-native backup before migrating data to a new volume. Mounting over an existing directory can hide its old contents. Do not assume mounting a volume automatically migrates a previously populated container's writable layer. Test restoration before deleting the old container.

## 12. Final decision checklist

1. Read the specific image version's documentation.
2. Inspect image-declared volumes.
3. Inspect existing mounts.
4. Exercise the application and inspect writable-layer changes.
5. Identify data that actually must survive container replacement.
6. Choose a named volume, bind mount or external persistent storage.
7. Configure the correct container destination.
8. Create a small test, recreate the test container, verify data remains.
9. Back up valuable data and test restoration.

Official references:

- Docker container diff: https://docs.docker.com/reference/cli/docker/container/diff/
- Docker image inspect: https://docs.docker.com/reference/cli/docker/image/inspect/
- Docker volumes: https://docs.docker.com/engine/storage/volumes/
- Docker bind mounts: https://docs.docker.com/engine/storage/bind-mounts/
- PostgreSQL official image: https://hub.docker.com/_/postgres

Examples are for learning; they have not been executed on your Docker engine.
