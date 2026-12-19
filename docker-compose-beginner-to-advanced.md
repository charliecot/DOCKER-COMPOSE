# Docker Compose — Beginner to Advanced

A progressive, practical reference for Charles (Windows Docker Desktop, Linux, Django/FastAPI, Redis, relational databases, Nginx and Kubernetes).

**Learning approach:** We start a single MySQL service, preserve its data, add Adminer (a database UI), Redis, a Python API and Nginx. Every numbered stage either gives a complete replacement Compose file or explicitly identifies which part of the preceding file to change. Alternative options are marked so you do not accidentally paste conflicting keys together. The final section combines the concepts into one complete lab.

Examples are for Linux containers. Run Compose from the project directory, using PowerShell on Windows or Bash on Linux. Replace example values, check supported image versions, and use a disposable lab. This is a single-host educational stack, not a complete production platform. The examples were syntax-checked where possible, but not started on your Docker Desktop machine.

## Table of contents

1. What Compose does, YAML and project naming
2. Stage 1: image, environment, container names, restart
3. Stage 2: volumes, persistence, data paths, reuse and backup
4. Stage 3: ports, Adminer and service discovery
5. Stage 4: networks and Redis
6. Stage 5: health checks and dependencies
7. Stage 6: environment files and interpolation
8. Stage 7: build a Python API
9. Stage 8: Nginx reverse proxy, configuration and secrets
10. Stage 9: security, resources, logs and lifecycle
11. Stage 10: overrides, profiles, anchors and Compose Watch
12. Stage 11: scaling, deployment and CI/CD
13. Final combined project
14. CLI commands and Docker run equivalents
15. Advanced options reference, troubleshooting and links

---

# 1. What is Docker Compose?

Docker Compose is a tool for describing and operating related containers as one application. You define the desired services, networks, volumes, configuration, build options and dependencies in YAML.

Instead of manually issuing five docker run commands, define services and run:

```bash
docker compose up -d
```

| Concept | Meaning |
|---|---|
| Dockerfile | Instructions for building an image |
| Image | Packaged application and dependencies |
| Container | Running or stopped instance of an image |
| Service | Definition of a workload in Compose, potentially multiple containers |
| Project | Group of related Compose resources |
| Volume | Storage managed by Docker |
| Network | Communication boundary and service discovery |
| Registry | Store for images, such as Docker Hub or GHCR |
| Compose file | Declarative application definition |

Compose is not Kubernetes and does not provide multi-node scheduling, cluster high availability or autoscaling by itself.

## 1.1 Install / check

Docker Desktop bundles Compose. On Linux, use your distribution-specific official Docker installation instructions and install the Compose plugin. Check:

```bash
docker version
docker compose version
docker info
docker context ls
```

Use modern `docker compose` (space), not legacy standalone `docker-compose` (hyphen). Old tutorials may use the legacy spelling.

## 1.2 File names

Recommended: compose.yaml. Supported legacy names include compose.yml, docker-compose.yaml and docker-compose.yml. Use the explicit file flag when needed:

```bash
docker compose -f compose.yaml up -d
```

Compose's project directory affects relative paths and resource names. With multiple -f files, paths are normally based on the first file. Prefer one consistent project root.

## 1.3 YAML fundamentals

```yaml
name: shoplab
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: shop
      MYSQL_USER: shop
    ports:
      - "127.0.0.1:3307:3306"
    restart: unless-stopped
```

This fragment explains YAML; Stage 1 adds required passwords.

- Indent with spaces, typically two per level; never tabs.
- A colon separates a key from its value.
- A dash introduces a sequence item.
- A mapping is key/value pairs. A sequence is a list.
- Quote ports, boolean-like environment strings and ambiguous values.
- # starts a comment outside quotes.
- Do not duplicate YAML keys; duplicates can hide an earlier value.
- A service name is indented beneath services.
- Top-level definitions are not nested inside services unless the specification requires it.

## 1.4 version — historical and obsolete

Older files:

```yaml
version: "3.9"
services:
  db:
    image: mysql:8.4
```

Historical versions 2.x and 3.x had different features. Modern Docker Compose uses the Compose Specification. The version key is obsolete, informational and may cause a warning. It does not select a parser or enable Swarm features. Omit it in new files.

## 1.5 name — project identity

```yaml
name: shoplab
services:
  db:
    image: mysql:8.4
```

A service called db normally becomes a container such as shoplab-db-1. A network called backend becomes shoplab_backend. A non-external volume called db_data becomes shoplab_db_data.

Project name priority, highest first:
1. `docker compose -p othername ...`
2. COMPOSE_PROJECT_NAME environment variable
3. Top-level name (last applicable name across merged files)
4. Basename of project directory / base Compose file directory
5. Current directory basename when no file specified

Changing the project name may create different volumes; your database can appear empty even though the old data still exists.

```bash
docker compose ls
docker compose -p shoplab-dev up -d
docker compose -p shoplab-dev ps
```

Use -p consistently on subsequent commands. Do not reuse the same global container_name or host port in two projects.

## 1.6 Top-level feature map

| Key | Purpose |
|---|---|
| name | Project name |
| version | Legacy only; omit |
| services | Workloads |
| volumes | Named storage |
| networks | Shared communication |
| configs | Non-secret file configuration |
| secrets | Sensitive input presented as files |
| x-* | Reusable YAML extension fields |
| include | Modular application files |
| models / jobs | Newer or specialized features; verify installed support |

---

# 2. Stage 1 — MySQL service

Create a directory called shoplab, then create .env:

```dotenv
DB_ROOT_PASSWORD=replace-with-strong-local-root-password
DB_PASSWORD=replace-with-strong-local-app-password
DB_NAME=shop
DB_USER=shop
```

These values are placeholders; set your own. Do not commit .env. A development env file is plain text, not a security vault.

**Complete compose.yaml (Stage 1):**

```yaml
name: shoplab

services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?Set DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME:-shop}
      MYSQL_USER: ${DB_USER:-shop}
      MYSQL_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD}
    restart: unless-stopped
```

Run:

```bash
docker compose config -q
docker compose up -d
docker compose ps
docker compose logs -f db
```

config -q validates configuration without printing secrets. up creates services and resources, starts containers and may recreate changed services. -d detaches. Ctrl+C exits logs -f, not the detached service.

MySQL initialization may take time. No host port is exposed; you can connect inside the container:

```bash
docker compose exec db mysql -u shop -p shop
```

Enter the configured app password interactively. In MySQL:

```sql
CREATE TABLE IF NOT EXISTS notes (id INT PRIMARY KEY, body VARCHAR(100));
INSERT INTO notes VALUES (1, 'Docker Compose lab');
SELECT * FROM notes;
EXIT;
```

### image options

| Syntax | Meaning |
|---|---|
| mysql:8.4 | Tagged official image; tag may move |
| mysql | Implicit latest tag |
| registry.example.org/team/api:1.0 | Image in private registry |
| mysql@sha256:ACTUAL_DIGEST | Immutable exact image content |

Pin reviewed tags/digests for repeatability. Verify image platform support and database upgrade requirements before changing major versions.

### pull_policy alternatives

Add ONE of these under db (not all):

| Value | Behavior |
|---|---|
| always | Attempt registry pull each time |
| missing | Pull if absent (latest has special pulling behavior) |
| never | Use local image; fail if missing |
| build | Build the image (requires applicable build configuration) |
| daily / weekly / every_12h | Time-based refresh, where supported by your Compose version |

Example:

```yaml
    pull_policy: missing
```

### container_name and hostname

Optional under db:

```yaml
    container_name: shoplab-mysql
    hostname: mysql-host
```

container_name gives a fixed Docker name; hostname changes the hostname inside the container. Neither is necessary for Compose DNS. The service name db is the preferred connection name. container_name prevents scaling that service beyond one container and can cause cross-project conflicts. Do not add this optional setting to our cumulative file.

### restart options

| Value | Behavior |
|---|---|
| "no" | Do not automatically restart |
| always | Restart after exits, subject to manual-stop behavior |
| on-failure | Restart on nonzero exit; optionally on-failure:3 |
| unless-stopped | Restart after exits unless intentionally stopped |

These policies react to the main process exiting, not to an unhealthy status alone. A restart policy is not a backup or HA strategy.

### command vs entrypoint

The image defines ENTRYPOINT (startup program) and CMD (default command/arguments). To change the MySQL server options while keeping its initialization logic, add under db:

```yaml
    command: ["--max-connections=100"]
```

A command list preserves argument boundaries. A string command is not guaranteed to run through a shell. For shell expansion explicitly use /bin/sh -c when the image provides a shell. entrypoint overrides the image's startup entrypoint and can bypass initialization; avoid replacing MySQL's entrypoint casually. null retains the image default; an empty list/string can clear the corresponding default.

---

# 3. Stage 2 — Persistent storage

MySQL's image declares a data volume. An anonymous volume may already exist from Stage 1. Before changing the mount, preserve any existing test data if needed: back it up using the database client and restore into the chosen new volume. Adding a new named volume does not automatically migrate data in a previous anonymous volume.

Our cumulative example uses a dedicated named volume. Add the following service-level key to db, and a new top-level volumes key:

```yaml
    volumes:
      - db_data:/var/lib/mysql
```

```yaml
volumes:
  db_data:
```

**Complete Stage 2 file:**

```yaml
name: shoplab
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?Set DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME:-shop}
      MYSQL_USER: ${DB_USER:-shop}
      MYSQL_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD}
    restart: unless-stopped
    volumes:
      - db_data:/var/lib/mysql
volumes:
  db_data:
```

```bash
docker compose up -d
docker volume ls
docker volume inspect shoplab_db_data
docker compose exec db mysql -u shop -p shop
```

Recreate the sample notes table in the new database if necessary. Then test persistence:

```bash
docker compose down
docker compose up -d
docker compose exec db mysql -u shop -p shop
```

Run SELECT * FROM notes; after it is ready. down removes the project containers and default networks but normally preserves named volumes. A volume is separate from a container.

### 3.1 Discover the correct destination

```bash
docker image inspect mysql:8.4 --format '{{json .Config.Volumes}}'
docker inspect shoplab-db-1 --format '{{json .Mounts}}'
docker compose exec db sh
```

Inside a Linux container:

```bash
ls -lah /var/lib
du -sh /var/lib/* 2>/dev/null
df -h
cat /proc/self/mountinfo
```

Inside MySQL: SHOW VARIABLES LIKE 'datadir';. For PostgreSQL: SHOW data_directory; or printenv PGDATA. For Redis: redis-cli CONFIG GET dir. For Nginx: nginx -T. Image documentation and application configuration are authoritative. A null Config.Volumes does not mean the app has no data.

| Official/common image | Typical destination or configuration |
|---|---|
| MySQL/MariaDB | /var/lib/mysql |
| PostgreSQL <=17 | /var/lib/postgresql/data |
| PostgreSQL >=18 | /var/lib/postgresql (version-specific PGDATA beneath it) |
| Redis | /data, configure RDB/AOF as needed |
| MongoDB | /data/db; review config-server needs separately |
| RedisInsight | /data |
| Nginx | /etc/nginx/conf.d and /usr/share/nginx/html |
| Apache HTTPD official | /usr/local/apache2/conf and /usr/local/apache2/htdocs |
| Grafana | /var/lib/grafana |
| Jenkins | /var/jenkins_home |
| Django | Actual MEDIA_ROOT; database is separate |

Never blindly mount /etc, /var or the entire root filesystem.

### 3.2 Four mount types

Replace the db_data mount only when experimenting in a separate lab. Do not switch production database storage without a migration plan.

| Syntax inside service volumes | Type | Persistence |
|---|---|---|
| db_data:/var/lib/mysql | Named volume | Survives container deletion |
| ./db/data:/var/lib/mysql | Bind mount | Host directory persists |
| /var/lib/mysql | Anonymous volume | Persists, but not reliably reused after down/up |
| type: tmpfs, target: /tmp | Memory-backed tmpfs | Lost when stopped |

Without a mount, ordinary writable-layer files survive a container restart but are lost on removal; an image VOLUME may create an anonymous volume automatically. tmpfs may be swapped by the host; do not treat it as cryptographic secure erase.

Named volume in Docker Desktop lives in its managed Linux storage, not your ordinary Windows project directory. Bind mount data is visible in File Explorer. Named volumes usually perform better for Linux databases on Docker Desktop.

### Long syntax (alternative equivalent to named volume)

```yaml
    volumes:
      - type: volume
        source: db_data
        target: /var/lib/mysql
        read_only: false
        volume:
          nocopy: false
```

type selects mount kind; source is a named volume or path; target is inside the container; read_only controls writes. nocopy prevents initial copying of image-directory contents into an empty volume; not a database migration.

### Bind mount alternative

```yaml
    volumes:
      - type: bind
        source: ./db/data
        target: /var/lib/mysql
        bind:
          create_host_path: false
```

Create ./db/data first. create_host_path false helps catch typos. On Windows prefer ./db/data or D:/Lab/data rather than backslashes; quote absolute paths when needed. Linux permissions/ownership must suit the image user. A bind mount obscures pre-existing files at the destination. On SELinux systems use appropriate labels (z/Z when supported and safe), not chmod 777 or disabling SELinux.

Read-only configuration example, later used for Nginx:

```yaml
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
```

### tmpfs, non-persistent storage

```yaml
    tmpfs:
      - /tmp
```

Alternative long syntax:

```yaml
    volumes:
      - type: tmpfs
        target: /tmp
        tmpfs:
          size: 67108864
          mode: 01777
```

64 MiB limit, sticky-bit mode (octal). Verify supported syntax. Do not put real database data in tmpfs unless intentional disposable tests.

### 3.3 Top-level volumes options

```yaml
volumes:
  db_data:
    driver: local
    labels:
      purpose: mysql-storage
      environment: lab
```

| Option | Purpose |
|---|---|
| driver | Storage driver, normally local |
| driver_opts | Driver-specific parameters, e.g. NFS configuration |
| labels | Metadata for management |
| name | Exact volume name, not prefixed by project |
| external | Reference a pre-existing volume; lifecycle external to Compose |

NFS driver_opts are host/platform dependent. Verify database support, locking, durability and latency before remote DB storage.

### 3.4 Reuse an existing volume after deletion

```bash
docker compose down
docker volume ls
docker volume inspect shoplab_db_data
```

To use the same data from another Compose project, replace its top-level volume definition (the service mount remains db_data:/var/lib/mysql):

```yaml
volumes:
  db_data:
    external: true
    name: shoplab_db_data
```

Do not use driver/labels alongside external: true. Ensure the actual volume exists, use compatible database versions, and stop any other database process using that data directory. Initialized credentials live in the database; changing MYSQL_ROOT_PASSWORD does not reset them.

### 3.5 Backup and restore

Persistence is not backup. A volume can be deleted, corrupted or lost with the host. Use logical DB tools and off-host backup storage.

For this lab, open an interactive container shell and generate a SQL dump:

```bash
docker compose exec db sh
mysqldump -u root -p --single-transaction --no-tablespaces --databases shop > /tmp/shop.sql
exit
docker compose cp db:/tmp/shop.sql ./shop.sql
docker compose exec db rm /tmp/shop.sql
```

Use the actual DB name, protect the dump (contains sensitive data), and test restore. --single-transaction mainly gives a consistent snapshot of transactional tables; concurrent schema changes or nontransactional tables need additional planning. Example restore into a separate disposable DB instance with compatible permissions/version:

```bash
docker compose cp ./shop.sql db:/tmp/shop.sql
docker compose exec db sh
mysql -u root -p < /tmp/shop.sql
rm /tmp/shop.sql
exit
```

The dump includes the shop database name and can overwrite objects; do not restore over live data without approval, a backup and a recovery plan. For Windows this copy approach avoids text encoding issues with shell redirection of database exports.

| Command | Data effect |
|---|---|
| docker compose stop | Stops services; retains storage |
| docker compose down | Removes service containers/networks; named volumes retained |
| docker compose down -v | Removes declared nonexternal named volumes and attached anonymous volumes |
| docker volume rm NAME | Deletes specified unused volume |
| docker volume prune | Removes eligible unused volumes; review flags |
| docker system prune --volumes | Broad cleanup; may remove eligible unused volumes |

Always inspect and back up before destructive commands.

---

# 4. Stage 3 — Ports and Adminer

Add the following service under services (same indentation as db). Keep the Stage 2 db and volumes.

```yaml
  adminer:
    image: adminer:4
    restart: unless-stopped
    environment:
      ADMINER_DEFAULT_SERVER: db
    ports:
      - "127.0.0.1:8081:8080"
    depends_on:
      - db
```

Run docker compose up -d. Browse http://127.0.0.1:8081. Select MySQL, server db, username shop, password from .env, database shop. The DB is not published to the host. Adminer talks to db:3306 on the default project network. Use Adminer only as a protected lab/admin tool, not a public endpoint.

### 4.1 ports options (alternatives for adminer)

| Syntax | Meaning |
|---|---|
| "8081:8080" | Host port 8081 -> container 8080; default bind addresses |
| "127.0.0.1:8081:8080" | Localhost-only host binding |
| "8080" | Publish container 8080 to dynamically assigned host port |
| "3000-3002:3000-3002" | Example equal-sized port range |
| "5353:5353/udp" | UDP instead of TCP (not for Adminer) |

Published ports make a service reachable from outside Docker's network subject to bind addresses, networking and firewall. Prefer localhost for admin UIs. Do not publish MySQL merely because the API needs it.

Long syntax equivalent:

```yaml
    ports:
      - target: 8080
        published: "8081"
        host_ip: 127.0.0.1
        protocol: tcp
```

Additional long fields: name, app_protocol (hint), mode (Swarm host/ingress where relevant). Check installed support.

### expose vs ports

```yaml
    expose:
      - "3306"
```

Optional on db: documents internal port exposure; does not publish it to host. Other containers sharing the network can generally access listening ports even without expose. It is not a firewall.

```bash
docker compose port adminer 8080
docker compose ps
```

From Windows, localhost refers to your host. From inside Adminer, localhost refers to Adminer's own container. Use db as DB host.

---

# 5. Stage 4 — Networks and Redis

Initially Compose creates a default bridge network. Now explicitly segment frontend and backend.

Add the following under db (alongside image and volumes):

```yaml
    networks: [backend]
```

Add the following under adminer:

```yaml
    networks: [frontend, backend]
```

Then add cache under services:

```yaml
  cache:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    restart: unless-stopped
    volumes:
      - cache_data:/data
    networks:
      - backend
```

Add cache_data under top-level volumes (keep db_data):

```yaml
volumes:
  db_data:
  cache_data:
networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true
```

Here Redis is writable, uses AOF persistence, and is only accessible on backend. This is an isolated lab example without Redis authentication; it must not be exposed to untrusted workloads. Add ACLs/authentication and TLS as appropriate for production. A cache does not necessarily need persistence at all. Do not publish Redis port 6379.

Adminer joins both networks so its published port has non-internal connectivity. db and cache remain on backend only.

```text
Windows browser -> :8081 -> Adminer (frontend + backend)
                                       |
                          backend internal network
                          |                     |
                      db:3306               cache:6379
```

### Network options and drivers

| Setting | Meaning |
|---|---|
| bridge | Standard single-host isolated networks |
| overlay | Multi-host Swarm networking, not ordinary local bridge |
| host | Share host network namespace where supported; no port mapping |
| none | Disable normal networking for a container |
| macvlan / ipvlan | Advanced direct network integration; platform dependent |
| internal: true | Restrict external routing on network |
| attachable | Permit standalone attachments where applicable |
| external: true | Use pre-created network |
| name | Exact custom network name |
| driver_opts | Driver-specific settings |
| ipam | Address allocation config |
| enable_ipv6 | IPv6 where supported |

Host networking example alternative: network_mode: host. It conflicts with service networks and published ports; behavior differs across Docker Desktop/Engine platforms. Avoid it for this lab.

External shared network example (only when intentionally linking projects):

```bash
docker network create shared-backend
```

```yaml
networks:
  backend:
    external: true
    name: shared-backend
```

This replaces the internal network definition, not an additional duplicate. External network security depends on its configuration; unrelated projects may reach one another.

Advanced alternative for a disposable custom network:

```yaml
networks:
  backend:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.29.50.0/24
          gateway: 172.29.50.1
```

Per-service static address requires matching IPAM:

```yaml
    networks:
      backend:
        ipv4_address: 172.29.50.10
        aliases:
          - mysqlserver
```

Only choose subnets after checking LAN/VPN and existing Docker networks for overlap. Prefer DNS service names instead of hardcoded IPs. aliases are network scoped; multiple services sharing an alias may produce ambiguous resolution.

Other options: extra_hosts adds /etc/hosts mappings; dns, dns_search and dns_opt override DNS settings. Example extra_hosts: ["host.docker.internal:host-gateway"] when supported on Linux; Docker Desktop commonly provides host.docker.internal. Use only when accessing an intentional host service.

```bash
docker network ls
docker network inspect shoplab_backend
docker compose exec cache redis-cli ping
docker compose exec cache redis-cli CONFIG GET dir
```

---

# 6. Stage 5 — Health checks and dependency conditions

Short depends_on starts dependencies first, but does not wait for the application to become ready.

Add to db:

```yaml
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 --silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s
```

mysqladmin ping checks that a server responds; it can succeed even when authentication is denied, so do not mistake this for a full application query. Use application-level checks where credentials and database access must be validated.

Add to cache:

```yaml
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
```

Replace Adminer's short depends_on with:

```yaml
    depends_on:
      db:
        condition: service_healthy
```

| Healthcheck field | Purpose |
|---|---|
| test: ["CMD", ...] | Invoke executable without shell expansion |
| test: ["CMD-SHELL", ...] | Execute shell test |
| interval | Time between checks |
| timeout | Max check duration |
| retries | Consecutive failures before unhealthy |
| start_period | Grace period for startup failures |
| start_interval | Check cadence during startup, where supported |
| disable: true | Disable inherited image healthcheck |

### depends_on long syntax options

```yaml
    depends_on:
      db:
        condition: service_healthy
        restart: true
        required: true
```

| condition | Behavior |
|---|---|
| service_started | Dependency container started |
| service_healthy | Wait for healthcheck success |
| service_completed_successfully | Wait for one-shot service to exit 0 |

restart: true here means Compose restarts a dependent after explicit Compose-controlled updates to its dependency, not automatic engine restart on crash. required: false permits a warning for optional unavailable dependency (version dependent). It is not the same as restart policy. A healthy DB can later fail; implement retry/backoff in your API.

Example one-shot Django migration service (alternative for a real Django image; not added to FastAPI lab):

```yaml
  migrate:
    image: your-django-image:approved-tag
    command: ["python", "manage.py", "migrate", "--noinput"]
    restart: "no"
    depends_on:
      db:
        condition: service_healthy
    networks: [backend]
  # Add migration-related settings/secrets to migrate and API.
  # In api.depends_on add:
  # migrate:
  #   condition: service_completed_successfully
```

The service must receive correct Django settings and DB credentials. Coordinate migrations separately in production and avoid incompatible changes/parallel migrations.

```bash
docker compose up -d --wait --wait-timeout 180
docker compose ps
docker inspect shoplab-db-1 --format '{{json .State.Health}}'
```

up --wait checks running/healthy states for supported services; it does not guarantee all business functions.


# 7. Stage 6 — Environment files and interpolation

We already use .env for database initialization. Now add:

```dotenv
API_IMAGE=shoplab/api:dev
WEB_PORT=8080
APP_ENV=development
```

Create api.env (non-secret default application settings):

```dotenv
DB_HOST=db
DB_PORT=3306
CACHE_HOST=cache
CACHE_PORT=6379
LOG_LEVEL=INFO
```

These files have different purposes:

| Mechanism | What it does |
|---|---|
| .env or --env-file | Supplies Compose interpolation values |
| services.api.env_file | Loads variables into the API container |
| services.api.environment | Explicit container variables, overrides env_file |
| Dockerfile ENV | Image default environment |
| docker compose run -e | Override for one-off container |
| build.args | Build-time ARG values, not runtime secrets |
| secrets | Files explicitly shared with selected services |

The default .env file is not automatically injected into all containers. Our db.environment specifically maps DB_PASSWORD into MYSQL_PASSWORD.

### 7.1 Environment syntax options

Mapping form (preferred):

```yaml
    environment:
      APP_ENV: development
      DEBUG: "false"
      DB_PORT: "3306"
```

Equivalent list:

```yaml
    environment:
      - APP_ENV=development
      - DEBUG=false
      - DB_PORT=3306
```

Pass through a host variable:

```yaml
    environment:
      - APP_ENV
```

Use explicit required variables for crucial configuration instead of silently passing missing values.

### env_file multiple options

```yaml
    env_file:
      - ./api.env
      - path: ./api.local.env
        required: false
```

Later files override earlier ones; explicit environment overrides both. Long form required: false is version dependent. format: raw (on supported releases) avoids ordinary interpolation/quoting parsing for literal values.

### 7.2 Interpolation option reference

| Expression | Meaning |
|---|---|
| ${VAR} | Value or warning/empty if unset |
| ${VAR:-default} | Default when unset or empty |
| ${VAR-default} | Default only when unset |
| ${VAR:?message} | Fail when unset or empty |
| ${VAR?message} | Fail only when unset |
| ${VAR:+replacement} | Replacement when set and nonempty |
| ${VAR+replacement} | Replacement when set |
| $$VAR | Literal dollar expression for container-side processing |

Example:

```yaml
    image: ${API_IMAGE:-shoplab/api:dev}
    environment:
      APP_ENV: ${APP_ENV:-development}
```

Host shell variables have precedence over .env for interpolation. Explicit --env-file selects another interpolation file; multiple --env-file options can be used, later values override earlier files, subject to shell precedence. For actual container environment, run -e overrides, environment generally wins over env_file, then image ENV. See official precedence reference for interpolated values and edge cases.

PowerShell:

```powershell
$env:APP_ENV = "development"
docker compose config -q
Remove-Item Env:APP_ENV
```

Bash:

```bash
APP_ENV=development docker compose config -q
docker compose --env-file .env config -q
```

docker compose config and config --environment can print resolved secrets. Do not share the output publicly.

Compose's own variables include COMPOSE_PROJECT_NAME, COMPOSE_FILE, COMPOSE_PROFILES, COMPOSE_PARALLEL_LIMIT and COMPOSE_IGNORE_ORPHANS. Use them knowingly, and prefer explicit command options when learning.

---

# 8. Stage 7 — Build your own API

Our lab now grows beyond a database admin interface. We will build a deliberately small FastAPI backend that checks MySQL and Redis. It uses the same db and cache services. The example requires Internet access during image build to install public Python dependencies.

Create:

```text
shoplab/
├── .env
├── api.env
├── compose.yaml
└── api/
    ├── Dockerfile
    ├── .dockerignore
    ├── requirements.txt
    └── main.py
```

api/requirements.txt (illustrative pinned dependencies; review/update for your environment and security policy):

```text
fastapi==0.115.12
uvicorn==0.34.2
PyMySQL[rsa]==1.1.1
redis==5.2.1
```

api/main.py:

```python
import os
from pathlib import Path
import pymysql
import redis
from fastapi import FastAPI, HTTPException

app = FastAPI()

def password():
    secret_file = os.getenv("DB_PASSWORD_FILE")
    if secret_file:
        return Path(secret_file).read_text().rstrip("\r\n")
    return os.environ["DB_PASSWORD"]

@app.get("/")
def home():
    return {"service": "shoplab-api"}

@app.get("/healthz")
def health():
    return {"status": "alive"}

@app.get("/readyz")
def ready():
    try:
        with pymysql.connect(
            host=os.getenv("DB_HOST", "db"),
            port=int(os.getenv("DB_PORT", "3306")),
            user=os.environ["DB_USER"],
            password=password(),
            database=os.environ["DB_NAME"],
            connect_timeout=3,
            read_timeout=3,
            write_timeout=3,
        ) as conn:
            with conn.cursor() as cursor:
                cursor.execute("SELECT 1")
        client = redis.Redis(
            host=os.getenv("CACHE_HOST", "cache"),
            port=int(os.getenv("CACHE_PORT", "6379")),
            socket_connect_timeout=3,
            socket_timeout=3,
        )
        try:
            client.ping()
        finally:
            client.close()
    except (pymysql.MySQLError, redis.RedisError, OSError, KeyError):
        raise HTTPException(503, "Dependency unavailable")
    return {"status": "ready"}
```

The app intentionally does not expose DB error details to clients. Liveness only checks the API process; readiness checks two dependencies. This is an educational connectivity example, not a full CRUD/authentication application.

api/Dockerfile:

```dockerfile
FROM python:3.13-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
RUN groupadd -g 10001 app && useradd -u 10001 -g app -M app
COPY --chown=10001:10001 main.py .
USER 10001:10001
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

FROM selects base; ENV controls Python bytecode/buffering; WORKDIR sets working directory; COPY transfers only needed files; RUN installs dependencies and creates a non-root account; USER reduces privilege; EXPOSE documents container port; CMD runs Uvicorn. For real projects use uv.lock or another reproducible lockfile including transitive dependencies, scan base images and pin reviewed digests.

api/.dockerignore:

```text
.git
.env
*.env
.venv
__pycache__
*.pyc
secrets/
```

Add api under services (keep previous db, cache and adminer):

```yaml
  api:
    image: ${API_IMAGE:-shoplab/api:dev}
    build:
      context: ./api
      dockerfile: Dockerfile
      target: runtime
    env_file:
      - ./api.env
    environment:
      DB_NAME: ${DB_NAME:-shop}
      DB_USER: ${DB_USER:-shop}
      DB_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD}
      APP_ENV: ${APP_ENV:-development}
    restart: unless-stopped
    networks: [frontend, backend]
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/readyz', timeout=8)"]
      interval: 15s
      timeout: 10s
      retries: 4
      start_period: 15s
    ports:
      - "127.0.0.1:8001:8000"
```

This temporarily publishes API for testing. The next stage removes its published port and routes through Nginx.

```bash
docker compose build api
docker compose up -d --wait
curl http://127.0.0.1:8001/healthz
curl http://127.0.0.1:8001/readyz
```

On PowerShell use curl.exe or Invoke-RestMethod. If API returns 503, inspect DB and Redis readiness and logs. Verify actual .env credentials match the initialized volume. Use actual curl or browser to access /docs.

### 8.1 Build options

| Field | Meaning |
|---|---|
| build: ./api | Short context-only syntax |
| context | Files available to build (filtered by .dockerignore) |
| dockerfile | File path relative to build context |
| target | Named multi-stage build target |
| args | Build-time variables declared by Dockerfile ARG |
| cache_from / cache_to | Build cache import/export, builder-dependent |
| no_cache | Disable layer reuse for build |
| pull | Refresh base images during build |
| platforms | Target architectures, builder supports them |
| additional_contexts | Extra named contexts (supported versions) |
| ssh | Forward authorized SSH agent for private dependencies |
| secrets | Build-time secret mounts granted to build |
| labels | Image metadata |
| tags | Add extra image tags |
| provenance / sbom | Build attestations where supported |

Example alternative build configuration for same API:

```yaml
    build:
      context: ./api
      dockerfile: Dockerfile
      target: runtime
      args:
        PYTHON_VERSION: "3.13"
      pull: true
```

To make PYTHON_VERSION effective, change the first Dockerfile line to ARG PYTHON_VERSION=3.13, followed by FROM python:${PYTHON_VERSION}-slim AS runtime. ARG is not secure secret storage; for private dependencies use supported BuildKit RUN --mount=type=secret instead.

### 8.2 Image and build together

image gives built artifact a tag and can identify a registry image. If image and build both specified, Compose uses pull_policy rules. For local development, explicitly docker compose build api or up --build. For production, use an approved prebuilt image digest and omit build, or prevent builds through CLI. Avoid silently using a registry tag you did not intend.

### 8.3 Django equivalent (adapt to your real project)

Replace the API's build context/code with your Django project; use your real ASGI/WSGI application module and dependencies. With uv in your Dockerfile, install from uv.lock and launch gunicorn/uvicorn with an appropriate worker setup. Configure Django DATABASES to read DB_HOST=db, DB_NAME, DB_USER and DB_PASSWORD_FILE; set ALLOWED_HOSTS, CSRF/proxy settings and production secret key correctly. Persist MEDIA_ROOT separately if uploads are local; bake or collect static assets. Use one-shot migration deployment step. The lab API's /readyz path and Python checks need matching Django endpoints.

---

# 9. Stage 8 — Nginx reverse proxy, configs and secrets

Create nginx/default.conf:

```nginx
server {
    listen 80;
    server_name _;
    location / {
        proxy_pass http://api:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Nginx accepts browser traffic and forwards it to api:8000 via frontend network. It does not access the backend DB network. The proxy forwards host and request metadata; an application must trust forwarded headers only from its authorized proxies. This lab uses HTTP locally, not production TLS.

Add service under services and **remove the ports key from api**:

```yaml
  web:
    image: nginx:stable-alpine
    ports:
      - "127.0.0.1:${WEB_PORT:-8080}:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [frontend]
    depends_on:
      api:
        condition: service_healthy
    restart: unless-stopped
```

Run docker compose up -d --wait, then curl http://127.0.0.1:8080/readyz. Nginx may retain an old resolved upstream IP upon API recreation depending on configuration/version. Reload/recreate web after replacing API, or use version-appropriate dynamic DNS upstream configuration.

### Configs (alternative to the Nginx bind mount)

Remove web.volumes and add:

```yaml
    configs:
      - source: nginx_conf
        target: /etc/nginx/conf.d/default.conf
```

At root:

```yaml
configs:
  nginx_conf:
    file: ./nginx/default.conf
```

configs supply non-secret files. Short syntax mounts at the default name/path; long form selects target. Common top-level sources include file and external, plus content/environment where supported. Local Compose may implement file-based configs using bind mounts. uid/gid/mode are not necessarily honored for file-backed sources; don't assume portable permission behavior. Updating file-backed config may require application reload. Do not define both mounts at the same target.

### Secrets for database credentials

Create two files manually with a text editor, secret values only, no extra whitespace (avoid UTF-8 BOM). Protect their permissions; do not commit them. Put the SAME values from the initialized DB into these files if reusing the volume.

```text
secrets/
├── db_root_password.txt
└── db_password.txt
```

In db.environment replace MYSQL_ROOT_PASSWORD and MYSQL_PASSWORD with:

```yaml
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
      MYSQL_PASSWORD_FILE: /run/secrets/db_password
```

Add under db:

```yaml
    secrets:
      - db_root_password
      - db_password
```

In api.environment replace DB_PASSWORD with:

```yaml
      DB_PASSWORD_FILE: /run/secrets/db_password
```

Add under api:

```yaml
    secrets:
      - db_password
```

At root:

```yaml
secrets:
  db_root_password:
    file: ./secrets/db_root_password.txt
  db_password:
    file: ./secrets/db_password.txt
```

The MySQL image supports the _FILE convention; our API explicitly reads DB_PASSWORD_FILE. Arbitrary apps do not automatically interpret _FILE. Root password is only granted to db. File-based secrets are mounted for local Compose; they are not automatically encrypted at rest and a privileged host/daemon can inspect them. Check access by the API's nonroot UID; file permissions and Docker Desktop mount behavior differ. Fix narrow permissions/ownership rather than making real secrets public.

Alternatives for supported implementations: environment-based secret source from a host env var, or external managed secret with platform support. Long service syntax supports source/target and permission fields (file-backed local Compose has limitations). Never put private secrets in build ARG, Dockerfile, Git or output logs. Use a real secrets manager and rotation in production.

---

# 10. Stage 9 — Security, runtime resources, logs and lifecycle

Add to api (preserve previous configuration):

```yaml
    init: true
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: 0.50
    mem_limit: 384m
    mem_reservation: 128m
    stop_grace_period: 30s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

This API already has a non-root USER and does not need writes to /app; tmpfs permits temporary files. Validate that your real software works with read_only and dropped capabilities. Do not indiscriminately apply these fields to MySQL or Redis without reviewing writable state and initialization requirements.

| Security option | Meaning / warning |
|---|---|
| user: "10001:10001" | Override UID:GID; prefer non-root image default |
| group_add | Supplementary groups where necessary |
| read_only | Container root filesystem read-only, not all mounts |
| cap_drop: [ALL] | Remove Linux capabilities |
| cap_add | Grant specifically needed capability |
| security_opt: [no-new-privileges:true] | Prevent privilege increases via execution |
| security_opt seccomp/AppArmor | Use reviewed profiles as supported |
| privileged: true | Extremely broad privileges; do not use by default |
| devices | Pass specific host devices; security-sensitive |
| pid: host / ipc: host | Share namespaces; avoid unless specifically required |
| userns_mode | Select user namespace mode where supported |
| sysctls | Namespaced kernel tunables allowed by runtime |
| init: true | Tiny init forwards signals/reaps child processes |
| container read-only mount | Use :ro or read_only true for individual volumes |

Never mount Docker socket (/var/run/docker.sock) into ordinary untrusted apps. Docker socket control is highly privileged; a :ro bind mount does not make Docker API operations read-only. Keep management services local, DB/cache private, images reviewed and OS updated.

### Resource settings

| Key | Example | Meaning |
|---|---|---|
| cpus | 0.50 | Limit equivalent CPU cores |
| mem_limit | 384m | Memory ceiling |
| mem_reservation | 128m | Soft memory reservation |
| memswap_limit | 384m | Combined memory/swap limit when supported; depends on mem_limit |
| cpu_shares | 512 | Relative scheduling weight under contention |
| cpuset | "0-1" | CPU affinity (if valid on Docker host) |
| pids_limit | 128 | PID/task limit |
| shm_size | 64m | Shared-memory mount size |
| ulimits | nofile: {soft: 1024, hard: 4096} | Process limit |
| oom_kill_disable | false | Do not casually disable OOM killer |

Limit/reservation support depends on platform, cgroups and engine. On your two-core Celeron, start with few services and monitor. CPU limit is not guaranteed throughput; memory exhaustion can terminate containers. MySQL has buffers and minimum practical memory; measure before setting hard limits.

### Logging

| Driver | Purpose |
|---|---|
| json-file | JSON log files; set rotation |
| local | Docker local logging with rotation defaults |
| journald | Linux system journal where available |
| syslog | Forward to configured syslog endpoint |
| fluentd / gelf | Send to logging backends |
| none | No captured container logs; troubleshooting loss |

Drivers depend on runtime. Use stdout/stderr, cap storage and avoid logging secrets. Keep audit logs protected; logs are not a backup.

```bash
docker compose logs --tail=100 api
docker compose logs --since=10m -f web
docker stats
```

### Lifecycle and terminal options

| Option | Meaning |
|---|---|
| stop_signal | Signal sent to main process; defaults usually SIGTERM |
| stop_grace_period | Time before force termination |
| working_dir | Runtime working directory |
| tty: true | Allocate terminal; not needed for normal API |
| stdin_open: true | Keep STDIN open |
| post_start | Optional supported hook after container starts; timing not guaranteed |
| pre_stop | Optional hook before Compose stops; not guaranteed on crashes |
| labels | Metadata on container, e.g. com.example.owner |
| platform | Target OS/architecture such as linux/amd64 |

Do not use post_start as a readiness guarantee. Use healthcheck or one-shot migration. Newer lifecycle/experimental job features vary across installed versions. Validate with docker compose version and config -q before relying on them.


# 11. Stage 10 — Multiple files, profiles, reusable settings and development watch

## 11.1 Development vs production overrides

Keep the completed local lab as compose.yaml. Create compose.dev.yaml:

```yaml
services:
  api:
    environment:
      APP_ENV: development
    command: ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
    volumes:
      - ./api/main.py:/app/main.py:ro
```

Run:

```bash
docker compose -f compose.yaml -f compose.dev.yaml config -q
docker compose -f compose.yaml -f compose.dev.yaml up -d --build
```

Bind-mounted source and reload are useful in development, not production. A default compose.override.yaml within the project is automatically loaded in common invocations without explicit -f. Explicit -f lists control which files are included.

Compose merge rules:
- Mapping keys merge; later values replace same keys.
- Scalar values usually replace.
- Many sequences append, not replace.
- command, entrypoint and healthcheck.test override rather than append.
- Ports, volumes, secrets and configs have unique merge keys defined by the spec.
- Use !reset and !override on supporting Compose versions for deliberate replacement.

Example removing Adminer's host port in an alternate private configuration:

```yaml
services:
  adminer:
    ports: !reset []
```

Example replacing web ports (not adding a second mapping):

```yaml
services:
  web:
    ports: !override
      - "127.0.0.1:9080:80"
```

Use config -q and inspect sanitized effective config. Generic YAML parsers may not understand custom Compose tags.

## 11.2 Profiles

Add to adminer:

```yaml
    profiles: ["tools"]
```

Now database admin UI is optional. Services db, cache, api, web have no profile and start normally.

```bash
docker compose up -d
docker compose --profile tools up -d
docker compose --profile tools stop adminer
docker compose --profile tools down
```

A service may list multiple profiles, e.g. ["tools", "debug"]. Explicitly targeting adminer starts it and dependencies without enabling every service sharing its profile. Profiles select services, not environment variable files. Profile-dependent services must have compatible dependency definitions (do not make required DB optional while always starting API).

## 11.3 YAML anchors, aliases and extension keys

To remove repetition, optionally add a top-level reusable block:

```yaml
x-common: &common
  restart: unless-stopped
  logging:
    driver: json-file
    options:
      max-size: "10m"
      max-file: "3"
```

Then inside each selected service:

```yaml
  cache:
    <<: *common
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - cache_data:/data
    networks: [backend]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
```

& defines anchor, * references it, << merges a mapping, x-* is an ignored extension key that holds reusable data. Explicit keys can override merged keys. YAML anchors are document-local and YAML merge is shallow, not a recursive Compose service merge. This example replaces the cache service only and retains its Stage 5 healthcheck.

## 11.4 extends and include

For reuse across files, create common.yaml:

```yaml
services:
  api-base:
    restart: unless-stopped
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

Add under api:

```yaml
    extends:
      file: common.yaml
      service: api-base
```

extends merges settings from a reference service; it does not automatically import dependencies or required top-level resources. Relative paths need careful management.

include (alternative modularization rather than service inheritance):

```yaml
include:
  - ./database/compose.yaml
  - ./proxy/compose.yaml
```

The included files define independent subsets of the complete project model, with their own path resolution rules. Do not duplicate service/resource names in the root. Long form can select path, project_directory and env_file where supported. Verify Compose version and effective config. Don't fetch untrusted remote Compose files: they may run privileged workloads or mount host data.

## 11.5 Compose Watch

Alternative to source bind mounting for supported versions. Add in a development override:

```yaml
services:
  api:
    command: ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
    read_only: false
    develop:
      watch:
        - action: sync
          path: ./api/main.py
          target: /app/main.py
          initial_sync: true
        - action: rebuild
          path: ./api/requirements.txt
```

Use this instead of, not in addition to, the previous source bind mount. The Dockerfile must grant container user write access to the sync destination and its directory; for this dev-only variant change Dockerfile to RUN chown 10001:10001 /app before USER. Rebuild. Watch requires compatible image tools and supported Compose release. Do not turn off read-only hardening in production merely for Watch.

```bash
docker compose -f compose.yaml -f compose.watch.yaml up --watch
```

Actions: sync (copy changes), rebuild (rebuild and recreate), restart (restart where supported), sync+restart (sync then restart), sync+exec (supported newer versions with command). path is host source; target is container destination; ignore excludes patterns. Check current Develop Specification for version support.

---

# 12. Stage 11 — Deployment, scaling and CI/CD

## 12.1 Horizontal scaling

```bash
docker compose up -d --scale api=2
docker compose ps
```

The API has no container_name or published host port after Stage 8, so multiple replicas can start. A fixed container_name or fixed host port prevents identical replicas. Multiple replicas require stateless API behavior or external shared state. Nginx must resolve and route across replicas correctly; verify responses and re-resolution on scale/update. A single host is still a single failure domain.

Do NOT scale MySQL by running multiple independent processes over db_data. DB replication requires database-specific replication, distinct storage, membership and recovery procedures.

## 12.2 deploy specification

Example alternative API settings (do not set inconsistent service resource limits):

```yaml
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: "0.50"
          memory: 384M
        reservations:
          cpus: "0.10"
          memory: 128M
```

Some deploy fields work with modern local Compose; support varies by implementation. Swarm-only orchestration policies are not guaranteed by docker compose up. Use explicit local resource keys or verify Engine settings.

| deploy option | Meaning |
|---|---|
| mode | replicated or global (or supported job modes), orchestrator-specific |
| replicas | Desired number of instances |
| resources.limits | Upper resource bounds |
| resources.reservations | Requested/reserved resources (semantics differ locally) |
| restart_policy | Condition none/on-failure/any, delay, max_attempts, window |
| placement.constraints | Node labels/placement, Swarm-style |
| placement.preferences | Spread preferences where supported |
| update_config | Parallelism, delay, failure_action, monitor, order |
| rollback_config | Rollback behavior on supporting orchestrator |
| endpoint_mode | vip or dnsrr, Swarm service discovery |

Illustrative Swarm-oriented fragment, not added to local lab:

```yaml
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
        order: start-first
      restart_policy:
        condition: on-failure
        max_attempts: 3
      placement:
        constraints: ["node.labels.workload==api"]
```

docker stack deploy uses Swarm-specific support and prebuilt images; it does not support every modern Compose attribute. Compose does not automatically implement rolling updates or rollback policies from deploy.update_config on a local host. Kubernetes uses Deployments, Services, PVCs and explicit rollout controllers.

## 12.3 Build, publish and deploy via CI/CD

On developer/CI runner:

```bash
docker compose config -q
docker compose build api
docker compose up -d --wait
curl --fail http://127.0.0.1:8080/readyz
docker compose down
```

CI has separate test secret files, env and DB volumes; do not give public PRs access to production credentials or privileged self-hosted runners. Scan image with a reviewed scanner:

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 shoplab/api:dev
```

Push approved image to your authorized registry (replace OWNER and SHA; login first with scoped credentials):

```bash
docker tag shoplab/api:dev ghcr.io/OWNER/shoplab-api:SHA
docker push ghcr.io/OWNER/shoplab-api:SHA
```

For release, set API_IMAGE in production env to an approved registry digest and use a deployment Compose model with image only (remove build, admin tools, dev mounts, and configure secure TLS/networking/secrets). Then:

```bash
docker compose pull api
docker compose up -d --no-build --wait
docker compose logs --tail=100 api
```

Smoke test, monitor, and revert to previous digest if necessary. DB migration compatibility matters; simply reverting the image does not rollback database changes.

Single-server release is not highly available. Put public web behind properly configured TLS, host firewall and trusted reverse proxy. Back up before destructive changes. Prefer health checks, a release gate, audit trail and least privilege.

---

# 13. FINAL COMBINED PROJECT — one complete Compose file

Use this final version after creating api/Dockerfile, api/main.py, api/requirements.txt, api/.dockerignore, api.env and nginx/default.conf in earlier stages. This file uses file-backed secrets. It uses a bind mount for Nginx configuration (not the alternative configs). No new Compose features are required beyond the demonstrated ones. Keep the same project name and named volumes to reuse data. For a brand-new lab, initialize fresh credentials before first startup.

```text
shoplab/
├── .env
├── .gitignore
├── api.env
├── compose.yaml
├── api/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
├── nginx/
│   └── default.conf
└── secrets/
    ├── db_root_password.txt
    └── db_password.txt
```

.gitignore:

```text
.env
secrets/
*.sql
db/data/
api/.venv/
__pycache__/
```

Final .env (non-secret variables only; use the passwords in the files):

```dotenv
DB_NAME=shop
DB_USER=shop
API_IMAGE=shoplab/api:dev
WEB_PORT=8080
APP_ENV=development
```

Final api.env:

```dotenv
DB_HOST=db
DB_PORT=3306
CACHE_HOST=cache
CACHE_PORT=6379
LOG_LEVEL=INFO
```

Create the password files with actual strong matching credentials from the existing DB or new values if initializing fresh. Protect files; the non-root API must be able to read its mounted secret. API source supports DB_PASSWORD_FILE from Stage 7. MySQL's root secret is not shared with API.

**Final compose.yaml:**

```yaml
name: shoplab

services:
  db:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
      MYSQL_DATABASE: ${DB_NAME:-shop}
      MYSQL_USER: ${DB_USER:-shop}
      MYSQL_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_root_password
      - db_password
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 --silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  cache:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    restart: unless-stopped
    volumes:
      - cache_data:/data
    networks: [backend]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  api:
    image: ${API_IMAGE:-shoplab/api:dev}
    build:
      context: ./api
      dockerfile: Dockerfile
      target: runtime
    env_file:
      - ./api.env
    environment:
      DB_NAME: ${DB_NAME:-shop}
      DB_USER: ${DB_USER:-shop}
      DB_PASSWORD_FILE: /run/secrets/db_password
      APP_ENV: ${APP_ENV:-development}
    secrets:
      - db_password
    restart: unless-stopped
    networks: [frontend, backend]
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/readyz', timeout=8)"]
      interval: 15s
      timeout: 10s
      retries: 4
      start_period: 15s
    init: true
    read_only: true
    tmpfs:
      - /tmp
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: 0.50
    mem_limit: 384m
    mem_reservation: 128m
    stop_grace_period: 30s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  web:
    image: nginx:stable-alpine
    restart: unless-stopped
    ports:
      - "127.0.0.1:${WEB_PORT:-8080}:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [frontend]
    depends_on:
      api:
        condition: service_healthy

  adminer:
    image: adminer:4
    restart: unless-stopped
    profiles: ["tools"]
    environment:
      ADMINER_DEFAULT_SERVER: db
    ports:
      - "127.0.0.1:8081:8080"
    networks: [frontend, backend]
    depends_on:
      db:
        condition: service_healthy

volumes:
  db_data:
  cache_data:

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true

secrets:
  db_root_password:
    file: ./secrets/db_root_password.txt
  db_password:
    file: ./secrets/db_password.txt
```

### Architecture

```text
Windows host
  127.0.0.1:8080                127.0.0.1:8081 (optional tools)
        |                                    |
      Nginx                               Adminer
        |                                    |
        +-------- frontend network ----------+
        |                                    |
       API                                   |
        |                                    |
        +------ backend internal network ----+
                      |              |
                    MySQL          Redis
                      |              |
                   db_data        cache_data
```

Nginx is only on frontend, API/Adminer on both, DB/cache on backend. Neither DB nor Redis publishes a host port. Adminer only enabled with tools profile. Note network membership permits communication within that network; internal: true is not fine-grained per-service authorization.

### Start and verify the lab

```bash
docker compose config -q
docker compose build api
docker compose up -d --wait --wait-timeout 180
docker compose ps
docker compose logs --tail=50 api
curl http://127.0.0.1:8080/
curl http://127.0.0.1:8080/readyz
docker compose --profile tools up -d
docker compose port web 80
docker volume ls
docker network ls
```

Expected / response: {"service":"shoplab-api"}; /readyz: {"status":"ready"}. These are expected outputs, not results from a live run.

Open http://127.0.0.1:8081 for Adminer. Connect to db as shop. Inspect the old notes table if you kept the same named volume. Verify Redis:

```bash
docker compose exec cache redis-cli SET mykey hello
docker compose exec cache redis-cli GET mykey
docker compose --profile tools down
docker compose up -d --wait
docker compose exec cache redis-cli GET mykey
```

AOF persistence has a configurable durability tradeoff; an abrupt host failure can lose unflushed writes. Test recovery properly. For cleanup retaining data use down; deleting volumes is a separate destructive decision.

### Changes for real production

- Use verified, pinned image digests and locked Python dependencies; scan and update images.
- Remove Adminer or protect it behind an authorized admin access mechanism.
- Configure TLS on approved public entry point, secure proxy headers and firewall.
- Use a secure secret provider and rotate credentials.
- Redis ACLs/auth/TLS and MySQL secure transport/access where required.
- Define resource ceilings, health checks, logging, retention and off-host backups for all services.
- Add a real Django/FastAPI authentication/authorization layer, API rate limits and business checks.
- Test disaster recovery, maintenance, migrations and deployment rollback.
- Avoid treating one Docker Desktop laptop as resilient production infrastructure.

---

# 14. Docker Compose CLI reference

First run docker compose COMMAND --help for version-specific options. Most commands use service names (db), whereas docker commands use container names/IDs (shoplab-db-1).

## Project and configuration

| Command | Meaning |
|---|---|
| docker compose version | Check CLI version |
| docker compose ls | List Compose projects |
| docker compose config | Render merged and interpolated model; may reveal secrets |
| docker compose config -q | Validate quietly |
| docker compose config --services | List service names |
| docker compose config --volumes | List declared volumes |
| docker compose config --images | List image references |
| docker compose -f other.yaml up | Select file |
| docker compose -p shoplab-dev up -d | Choose project |
| docker compose --env-file custom.env up | Set interpolation file |
| docker compose --profile tools up -d | Activate optional services |
| docker compose --dry-run up -d | Preview supported operations |

## Lifecycle

| Command | Meaning |
|---|---|
| up | Create/start/recreate plus attached logs |
| up -d | Detached mode |
| up --build | Build then start |
| up --no-build | Do not build |
| up --pull always | Pull according to CLI policy before start |
| up --force-recreate | Force new containers |
| up --no-recreate | Do not recreate existing containers |
| up -d --no-deps api | Recreate/start selected service without dependencies (be careful) |
| up --wait | Wait for services running/healthy |
| up --scale api=2 | Set desired replicas |
| up --abort-on-container-exit | Stop on service exit in attached mode |
| up --exit-code-from test | Report a test service exit code |
| create | Create containers without starting |
| start | Start existing stopped services |
| stop -t 30 | Stop with grace timeout |
| restart api | Restart existing container (not apply config edits) |
| pause / unpause | Suspend/resume process execution |
| kill | Abruptly signal containers; risk data loss |
| rm | Remove stopped service containers |
| down | Stop/remove project containers and networks |
| down --remove-orphans | Remove containers not defined by current model |
| down -v | Destructive Compose volume removal; backup first |
| down --rmi local | Also remove eligible local image tags |

Changes to environment, mounts or image definition ordinarily need up -d to recreate, not restart. Do not use --renew-anon-volumes on data you want to keep.

## Inspect and troubleshoot

| Command | Meaning |
|---|---|
| ps -a | All project containers, including stopped |
| ps --format json | Machine-readable state |
| top | Service processes |
| logs -f | Follow logs |
| logs --tail=100 db | Last 100 lines |
| logs --since=10m | Recent output |
| events | Stream lifecycle events |
| stats | Resource statistics (where supported); docker stats alternative |
| images | Images used by containers |
| port web 80 | Find published port |
| exec db sh | Run in active service |
| exec -T api python --version | No TTY, useful for CI |
| exec --index 2 api sh | Execute in replica 2 |
| run --rm api python --version | New one-off container using service config |
| run --rm --no-deps api ... | One-off without starting dependencies |
| run --service-ports ... | Publish configured ports for one-off container; may collide |
| cp db:/tmp/shop.sql ./shop.sql | Copy file from service container |
| wait SERVICE | Wait for containers to stop, not readiness |

## Image commands

| Command | Meaning |
|---|---|
| pull | Download referenced images |
| pull db | Download one service image |
| build api | Build locally |
| build --no-cache api | Ignore build cache |
| build --pull api | Refresh referenced base images where supported |
| build --progress plain api | Verbose plain build output (flag placement varies) |
| push api | Push tagged service image to its registry |
| watch | Watch source changes under develop rules |

## Docker run equivalents

| Compose YAML | Engine CLI equivalent |
|---|---|
| image: mysql:8.4 | docker run mysql:8.4 |
| container_name: db | --name db |
| hostname: dbhost | --hostname dbhost |
| ports: ["127.0.0.1:3307:3306"] | -p 127.0.0.1:3307:3306 |
| expose: ["3306"] | --expose 3306 |
| environment: {A: B} | -e A=B |
| env_file: .env | --env-file .env |
| volumes: [db_data:/var/lib/mysql] | -v db_data:/var/lib/mysql |
| volumes: [./data:/data:ro] | -v ABSOLUTE_HOST_PATH:/data:ro |
| tmpfs: [/tmp] | --tmpfs /tmp |
| restart: unless-stopped | --restart unless-stopped |
| networks: [backend] | --network ACTUAL_NETWORK |
| user: "10001:10001" | --user 10001:10001 |
| working_dir: /app | --workdir /app |
| command: ["python", "main.py"] | arguments after image |
| entrypoint: /bin/sh | --entrypoint /bin/sh |
| read_only: true | --read-only |
| init: true | --init |
| cap_drop: [ALL] | --cap-drop ALL |
| security_opt | --security-opt |
| cpus: 0.50 | --cpus 0.5 |
| mem_limit: 384m | --memory 384m |
| pids_limit: 128 | --pids-limit 128 |
| logging.driver | --log-driver |
| healthcheck.test | --health-cmd (shell semantics differ) |
| stop_grace_period | --stop-timeout (seconds) |
| labels | --label |
| depends_on / profiles | Compose orchestration, no direct run equivalent |
| build | docker build |

---

# 15. Troubleshooting, Kubernetes equivalents and advanced reference

## Investigation order

1. Correct Docker context/project/file: docker context ls; docker compose ls.
2. Valid YAML/effective model: docker compose config -q.
3. Container state: docker compose ps -a.
4. Logs and health: docker compose logs --tail=100 SERVICE.
5. Storage: docker volume ls; docker inspect actual container.
6. Connectivity: docker network inspect actual network, DNS name and app ports.
7. Resource consumption: docker stats; Docker Desktop resource limits.
8. Check dependencies/authentication and application settings.
9. Change one thing, recreate affected service and verify.

| Symptom | Likely cause / investigation |
|---|---|
| No configuration file provided | Wrong directory or -f path |
| Unsupported/unknown key | Incorrect indentation or Compose version |
| Port already allocated | Another service owns host port |
| Container exits immediately | Entrypoint, command, permissions or config |
| Container unhealthy | Missing test executable, timeout or app not ready |
| DB connection refused | Wrong host/port, initialization or network |
| Access denied | Incorrect actual DB credentials/permissions; env changes do not reinitialize old DB |
| Empty DB after recreation | Different project, volume name or mount target; inspect before deleting |
| Permission denied | Wrong container UID/GID, host ACL, SELinux or read-only mount |
| Nginx 502 | API down, port mismatch, stale DNS or network |
| API 503 | Failed DB/Redis readiness; check app logs |
| OOMKilled | Memory limit or host pressure |
| Image not found | Wrong repository/tag, missing platform or registry auth |
| Stale deployment | restart doesn't rebuild/recreate; use up -d --build when appropriate |
| File changes not visible | Incorrect bind source or Watch configuration |
| Name conflict | Fixed container_name already used |
| DNS name not resolving | Services do not share network or DNS config |
| Secret read error | File absent, not granted, wrong path or owner/mode incompatible |

Useful commands:

```bash
docker compose ps -a
docker compose logs --tail=100 db
docker compose logs --tail=100 api
docker inspect shoplab-api-1 --format '{{json .State}}'
docker inspect shoplab-db-1 --format '{{json .Mounts}}'
docker network inspect shoplab_backend
docker volume inspect shoplab_db_data
docker compose exec api python -c "import socket; print(socket.getaddrinfo('db',3306))"
docker compose exec cache redis-cli ping
docker compose exec web nginx -t
docker compose exec web nginx -T
docker compose exec web nginx -s reload
docker system df
```

nginx -T may reveal internal configs; avoid publishing it. Only reload after valid nginx -t. exec fails if target is stopped or image lacks executable. use logs/inspect first. Protect diagnostics output containing credentials.

### Host commands

Windows PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 8080 -ErrorAction SilentlyContinue
Test-NetConnection localhost -Port 8080
Get-ChildItem .\db\data
docker volume ls
```

Linux:

```bash
ss -ltnp
curl -v http://127.0.0.1:8080/healthz
df -h
free -h
sudo journalctl -u docker --since "30 minutes ago"
```

Docker Desktop runs Linux containers in a managed environment; do not assume systemd docker.service exists on your Windows host.

### Compose -> Kubernetes conceptual comparison

| Docker Compose | Kubernetes |
|---|---|
| Project | Namespace (not exactly equivalent) |
| Service workload | Deployment/StatefulSet/Job |
| Service DNS name / network | Service + cluster networking |
| ports | Service / Gateway / Ingress |
| volumes | PVC, PV + volumeMounts |
| configs | ConfigMap + volume mounts |
| secrets | Secret / external secrets |
| healthcheck | Readiness/liveness/startup probes |
| depends_on | Application retry / init containers / Jobs, not direct equivalent |
| restart | Pod restartPolicy and controllers |
| cpus/mem_limit | Resource requests and limits |
| --scale | Replicas/HPA |
| Compose logs | kubectl logs |
| Compose overrides | Helm values / Kustomize overlays |
| Compose network segment | CNI + NetworkPolicy |
| docker compose up | kubectl apply and controllers |
| deploy.update_config (Swarm) | Deployment strategy and rollout tools |

### Specialized Compose options to know

| Feature | Use | Caveat |
|---|---|---|
| devices / device_cgroup_rules | Access hardware | Privilege, Linux/VM availability |
| gpus / deploy.resources.reservations.devices | GPU allocation | Requires supported GPU/runtime and version |
| runtime | Select configured runtime | Host-specific |
| credential_spec | Windows container identity integration | Not for Linux containers |
| isolation | Container isolation technology | Especially Windows-specific |
| cgroup / cgroup_parent | cgroup namespace/parent | Runtime-specific |
| ipc / pid / uts | Share namespaces | Security implications |
| storage_opt | Container storage driver options | Not volume options; driver-specific |
| blkio_config | Block I/O control | Requires compatible host/driver |
| deploy.labels | Metadata of deployed service in supported orchestrator | Not identical to container labels |
| links | Legacy links/aliases | Usually unnecessary; modern DNS preferred |
| external_links | Links outside project | Prefer intentionally shared network |
| volumes_from | Reuse another container's mounts | Prefer explicit volumes |
| annotations | Container annotations where supported | Metadata, not policy |
| profiles | Optional services | Explicit targets can auto-activate |
| provider / models / jobs | Newer integrations or experimental workloads | Verify version, provider and exact schema |
| configs content/env | Inline config or host value source | Supported versions only; not secrets |
| platform | Select image architecture | Emulation may be slow |

Do not memorize every field as an install recipe. Learn the fundamentals, then read the current Compose reference for niche features. Unsupported attributes may warn, be ignored or fail depending on the feature and implementation.

## Further reading (official documentation)

- Compose specification overview: https://docs.docker.com/reference/compose-file/
- version and name: https://docs.docker.com/reference/compose-file/version-and-name/
- Project names: https://docs.docker.com/compose/how-tos/project-name/
- Services: https://docs.docker.com/reference/compose-file/services/
- Build: https://docs.docker.com/reference/compose-file/build/
- Deploy: https://docs.docker.com/reference/compose-file/deploy/
- Develop/Watch: https://docs.docker.com/reference/compose-file/develop/
- Compose volumes: https://docs.docker.com/reference/compose-file/volumes/
- Storage: https://docs.docker.com/engine/storage/volumes/
- Bind mounts: https://docs.docker.com/engine/storage/bind-mounts/
- tmpfs: https://docs.docker.com/engine/storage/tmpfs/
- Networks: https://docs.docker.com/reference/compose-file/networks/
- Configs: https://docs.docker.com/reference/compose-file/configs/
- Secrets: https://docs.docker.com/reference/compose-file/secrets/
- Interpolation: https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/
- Environment precedence: https://docs.docker.com/compose/how-tos/environment-variables/envvars-precedence/
- Merge: https://docs.docker.com/reference/compose-file/merge/
- Include: https://docs.docker.com/reference/compose-file/include/
- Profiles: https://docs.docker.com/reference/compose-file/profiles/
- CLI: https://docs.docker.com/reference/cli/docker/compose/
- MySQL official image: https://hub.docker.com/_/mysql
- PostgreSQL official image: https://hub.docker.com/_/postgres
- Redis official image: https://hub.docker.com/_/redis
- Nginx official image: https://hub.docker.com/_/nginx
- Adminer official image: https://hub.docker.com/_/adminer

## Golden rules

1. One project name and purposeful service names.
2. Use named volumes for database state, bind mounts for user-managed configuration, tmpfs only for disposable state.
3. Know the actual application's data path; do not blindly mount Linux parent directories.
4. Use service names/DNS instead of container IP addresses.
5. Publish only ports that must be accessible from outside.
6. Health checks are distinct from start order and restart policy.
7. Use secrets and least privilege, not hardcoded credentials.
8. Review config, logs, resource usage and backups.
9. Never assume a stopped/deleted container has erased or preserved everything; inspect storage before destructive commands.
10. Keep local Compose development distinct from production orchestration and CI/CD.

