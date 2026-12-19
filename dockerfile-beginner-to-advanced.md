# Dockerfile — Beginner to Advanced

## A practical, layer-by-layer handbook with Docker Compose comparisons

Designed for Charles: Linux administration, Windows Docker Desktop, Django/FastAPI with uv, React, Nginx, Docker Hub (codecharles/devops-lab), Kubernetes and CI/CD.

**How to use this book:** The main example is a small Python API; every stage adds to the preceding Dockerfile or explicitly replaces a line. Then we refactor it into a multi-stage image. Alternatives are not intended to be pasted simultaneously. The final project includes an entire Dockerfile, source code, and Compose configuration.

The examples are instructional, for Linux containers. Commands use Bash-style syntax unless PowerShell is specified. Version examples are not necessarily the newest releases. Pin approved images, dependencies and builder versions in real deployments.

---

## Contents

1. Dockerfile, image, container and Compose
2. The build context, Dockerfile syntax and .dockerignore
3. Understanding layers, caching and writable containers
4. Stage 1: FROM — base image
5. Stage 2: WORKDIR, COPY, ADD
6. Stage 3: RUN — install packages, shell, options
7. Stage 4: ARG and ENV — build-time vs runtime
8. Stage 5: EXPOSE, CMD, ENTRYPOINT, SHELL
9. Stage 6: USER, LABEL, HEALTHCHECK, STOPSIGNAL, VOLUME
10. Advanced BuildKit features and multi-stage builds
11. Final project using uv, FastAPI and Compose
12. Real Django, React, Express and Nginx alternatives
13. Dockerfile vs Compose: do not duplicate settings unnecessarily
14. Building, tagging, pushing and pulling
15. Security, optimization, troubleshooting and cheat sheets

---

# 1. Dockerfile vs image vs container vs Compose

A Dockerfile is a text file containing instructions for **building a container image**. The image contains application files, libraries, operating-system user-space components and default runtime metadata. A container is an instance of that image with its own runtime configuration and writable layer.

```text
Source code + dependencies + Dockerfile
                  |
            docker build
                  |
             Docker image
                  |
           docker run / compose up
                  |
             Running container
```

| Term | Meaning |
|---|---|
| Dockerfile | Recipe for building an image |
| Image | Read-only packaged filesystem + configuration |
| Container | Instance of an image with runtime settings |
| Layer | Filesystem changes recorded in image storage |
| Build context | Files made available to the image builder |
| BuildKit | Modern builder with cache, secrets and advanced operations |
| Registry | Stores images, e.g. docker.io or ghcr.io |
| Repository | Collection of image references, e.g. codecharles/devops-lab |
| Tag | Human-readable label, e.g. api-v1 |
| Digest | Content identifier, e.g. sha256:... |
| Compose | Describes how one or more services run together |
| Docker Engine | Builds/runs containers, manages networks and volumes |
| Kubernetes | Container orchestration system that normally consumes prebuilt images |

Rule: use Dockerfile to prepare the image; use Compose to configure and connect running containers. Compose can also tell Docker how to build an image, but it does not replace the Dockerfile's package installation instructions.

---

# 2. Build context, syntax and .dockerignore

## 2.1 Project structure

Create the following lab:

```text
dockerfile-lab/
├── Dockerfile
├── .dockerignore
├── main.py
├── requirements.txt
└── compose.yaml                # Added later
```

main.py:

```python
import os
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {
        "service": "dockerfile-lab",
        "environment": os.getenv("APP_ENV", "development")
    }

@app.get("/healthz")
def health():
    return {"status": "ok"}
```

requirements.txt (example versions; review dependency security and lock all transitive dependencies for real deployments):

```text
fastapi==0.115.12
uvicorn==0.34.2
```

The API uses port 8000. It has no database dependency in the first stages so we can study image building independently.

## 2.2 Basic Dockerfile syntax

```dockerfile
# syntax=docker/dockerfile:1
# This is a comment
FROM python:3.14-slim
WORKDIR /app
```

Dockerfile instructions are conventionally uppercase, followed by arguments. Comments start with # on their own lines. A backslash continues an instruction to the next line.

The parser directive # syntax=docker/dockerfile:1 requests the stable Dockerfile frontend series. Parser directives must appear before ordinary instructions/comments. Other directives include escape (default backslash, useful for Windows image paths) and check (build checks, supported versions). These are not ordinary filesystem instructions.

## 2.3 docker build options

```bash
docker build -t api-image:v1 .
```

- docker build builds an image.
- -t is short for --tag: assigns name and tag.
- api-image:v1 is the output image reference.
- The final dot is the build context directory, not the Dockerfile itself.

```bash
docker build -f Dockerfile -t api-image:v1 .
docker build -f docker/Dockerfile -t api-image:v1 .
docker build -t api-image:v1 ./backend
```

The second command selects docker/Dockerfile, but COPY paths still originate from the context ".". The third uses ./backend as context and normally finds ./backend/Dockerfile.

| Option | Meaning |
|---|---|
| -f / --file | Dockerfile location |
| -t / --tag | Image reference; may specify multiple tags |
| --build-arg KEY=value | Value for declared ARG |
| --target STAGE | Build up to named stage |
| --pull | Attempt to refresh referenced base images |
| --no-cache | Do not use ordinary instruction cache |
| --no-cache-filter STAGE | Skip cache for selected stages (buildx support) |
| --platform linux/amd64 | Target platform |
| --progress=plain | Plain logs for debugging |
| --secret id=...,src=... | BuildKit secret (not ARG) |
| --ssh default | Forward SSH agent for authorized dependency access |
| --label KEY=value | Image metadata |
| --network | Build RUN networking policy where supported |
| --load | Load single-platform buildx output into local engine |
| --push | Publish buildx output to registry |
| --cache-from / --cache-to | External cache source/export |
| --metadata-file | Write build metadata in supported buildx |

Use docker buildx build --help for your actual installed builder. --no-cache does not automatically refresh a base image, and cache mounts may retain contents.

## 2.4 Build context

COPY . . copies files from the selected context, not any place on your computer. COPY cannot fetch arbitrary parent paths outside the context; use a suitable context or additional named contexts.

The builder may send/process context files, even if you never COPY them. Keep secrets and large irrelevant files outside it or exclude them.

.dockerignore:

```text
.git
.gitignore
.env
.env.*
!.env.example
secrets/
*.pem
*.key
*.pfx
.venv/
venv/
__pycache__/
*.py[cod]
.pytest_cache/
.ruff_cache/
node_modules/
dist/
build/
*.log
*.sqlite3
media/
db/data/
```

Do not exclude files your image build actually needs. A pattern such as !.env.example re-includes a safe template only; verify no real secret values in it. Ignore rules are evaluated in order; Dockerfile-specific ignore files like build.Dockerfile.dockerignore can take precedence for that Dockerfile.

**Compose comparison:** .dockerignore applies to building images, .gitignore to Git. Neither automatically excludes files from a runtime bind mount. Do not repeat package copying in Compose; Compose build.context tells which files are available to the Dockerfile.

---

# 3. Layers, cache and container storage

An image is built from filesystem differences plus metadata. Filesystem-changing instructions like RUN, COPY and ADD commonly create layers. Configuration instructions like CMD, ENV, EXPOSE and USER generally update image metadata instead of adding meaningful filesystem content. Do not assume every line is a separate size-consuming layer.

Example:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY main.py .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```text
Image configuration: WORKDIR=/app, CMD=uvicorn ...
---------------------------------------------------
COPY main.py             | application source
RUN pip install          | installed Python libraries
COPY requirements.txt    | dependency definition
WORKDIR /app             | working directory; may create directory
FROM python:3.14-slim     | pre-existing OS/Python layers
---------------------------------------------------
Container writable layer | runtime changes; not in original image
Mounted volume           | independent persistent runtime data
```

### Cache behavior

BuildKit can reuse prior build results if instruction inputs/dependencies have not changed. If a dependency file changes, dependency installation must be considered again. If only main.py changes, preceding dependency steps can be reused.

Bad order:

```dockerfile
COPY . .
RUN pip install -r requirements.txt
```

Better order:

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

An instruction such as RUN apt-get update may remain cached even as remote packages change. Use deliberate refresh/update policies, not cache as a version guarantee.

### Why deleting in the next RUN does not shrink previous content

```dockerfile
RUN create-large-file
RUN rm large-file
```

The second step hides the file from the final filesystem, but earlier layer bytes may remain. This is conceptual; create-large-file is not a real command. Prefer creation and cleanup within one RUN or use a separate build stage. Never copy secrets in and then delete them; earlier layers and caches may still contain them.

### Inspect image and container layers

```bash
docker image ls
docker image history api-image:v1
docker image history --no-trunc api-image:v1
docker image inspect api-image:v1
docker system df
```

History may contain sensitive build arguments/commands; avoid publicly sharing unreviewed output. Docker images share identical layers, so apparent image sizes are not necessarily additive.

**Compose comparison:** Volumes are runtime storage; they do not reduce package layers or make them permanent in a rebuilt image. Image build cache is not application data. BuildKit cache mounts are not Compose volumes.

---

# 4. Stage 1 — FROM (base image)

Our initial Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.14-slim
```

FROM specifies a base image and starts a build stage. Other images already contain layers produced by their own Dockerfiles.

### Syntax and options

| Form | Meaning |
|---|---|
| FROM python:3.14-slim | Tagged base image |
| FROM python:3.14 | Larger standard Python variant |
| FROM python:3.14-alpine | Alpine Linux/musl variant |
| FROM python@sha256:... | Immutable digest, replace placeholder with real digest |
| FROM python:3.14-slim AS runtime | Named stage |
| FROM --platform=linux/amd64 ... | Explicit build platform (prefer portable build flag) |
| FROM scratch | Empty root filesystem for self-contained artifacts |

Alpine is small but uses musl libc rather than glibc, which can complicate some Python wheels/native modules. Slim is a practical starting point. scratch has no shell, package manager or ordinary system libraries; a typical Python app cannot run there without required runtime files.

Other examples: FROM nginx:stable-alpine, FROM node:22-slim, FROM ubuntu:24.04. Base image version is not necessarily the application version.

Inspect image distribution:

```bash
docker run --rm python:3.14-slim cat /etc/os-release
docker run --rm python:3.14-slim python --version
```

**Compose rule:** If Dockerfile says FROM python:3.14-slim, do not write image: python:3.14-slim as the app service output unless you intentionally want that base image. Compose image: names the resulting app image when build is also specified. Example:

```yaml
services:
  api:
    image: codecharles/devops-lab:api-v1
    build: .
```

---

# 5. Stage 2 — WORKDIR, COPY, ADD

Append these instructions to Stage 1:

```dockerfile
WORKDIR /app
COPY requirements.txt .
```

## 5.1 WORKDIR

Sets the working directory for following RUN, CMD, ENTRYPOINT, COPY and ADD operations, and the default working directory at runtime. Creates it if absent.

```dockerfile
WORKDIR /app
WORKDIR src
```

Now the directory is /app/src because src is relative. Prefer absolute paths to avoid accidental inherited locations.

Equivalent runtime choices:

```bash
docker run --rm -w /app api-image:v1 pwd
```

Compose can override:

```yaml
services:
  api:
    image: api-image:v1
    working_dir: /app
```

But do not repeat working_dir unless changing it for a special command. Dockerfile already carries /app.

## 5.2 COPY

```dockerfile
COPY requirements.txt .
COPY main.py .
```

Source is relative to build context; destination is relative to WORKDIR or an absolute container path. Here both land in /app. A trailing slash is significant for directory-target behavior, especially when copying multiple sources. If source is a directory, its contents are copied into destination.

Other forms:

```dockerfile
COPY ["requirements.txt", "/app/requirements.txt"]
COPY main.py /app/main.py
COPY src/ /app/src/
COPY . /app/
```

JSON form is useful for spaces in paths. Wildcards use Dockerfile source-matching rules, not shell expansion.

### COPY options

| Option | Purpose |
|---|---|
| --from=builder | Copy from a named build stage |
| --from=nginx:stable-alpine | Copy from another image |
| --from=context-name | Copy from a named additional context |
| --chown=10001:10001 | Set destination ownership (Linux) |
| --chmod=755 | Set destination mode (Linux; options/version dependent) |
| --link | Create separate copy layer for reuse/rebase (without following prior destination symlinks) |
| --parents | Preserve selected source parent structure on supporting frontend |
| --exclude=PATTERN | Exclude matching files on supporting frontend |

Example ownership:

```dockerfile
COPY --chown=10001:10001 main.py /app/main.py
```

Use numeric UID/GID or existing user/group names. COPY generally creates root-owned files unless customized. --chmod=755 makes a script executable. Python source need not be executable when invoked via Python or Uvicorn.

### ADD vs COPY

ADD supports additional behaviors including extracting recognized local tar archives and downloading supported remote URL or Git sources. Prefer COPY for ordinary local application files: explicit and predictable.

```dockerfile
ADD assets.tar.gz /app/assets/
```

This auto-extracts a recognized local archive; a remote archive is not automatically extracted simply because it is downloaded. Remote source support and options include --checksum (supported URL content verification), --keep-git-dir for Git sources, --chown, --chmod, --link, --exclude where supported. Verify checksum syntax/source and use a real known digest; do not download and execute unverified scripts.

```dockerfile
# Illustrative only; replace with real trusted URL and expected SHA-256.
ADD --checksum=sha256:ACTUAL_DIGEST https://example.org/file.tar.gz /tmp/file.tar.gz
```

Do not use ADD to fetch private credentials. Build secrets and SSH mounts are designed for authorized private build access.

**Compose comparison:** COPY bakes files into the image; volumes bind mounts supply files at runtime. Do not mount your whole app over /app in production unnecessarily, because that hides the image files. Development override mounts are intentional:

```yaml
services:
  api:
    build: .
    volumes:
      - ./main.py:/app/main.py:ro
```

This lets local edits appear without rebuilding (app reload/restart may be necessary). It is not a substitute for installing dependencies in the Dockerfile.

---

# 6. Stage 3 — RUN (build-time execution)

Append to Stage 2:

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
COPY main.py .
```

RUN executes **while building the image**, not each time the resulting container starts. Installed packages persist in the resulting image layers.

### Shell vs exec form

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
RUN ["python", "--version"]
```

Shell form uses the default shell (on Linux usually /bin/sh -c). Exec form runs executable directly with JSON arguments, so shell operators and $VARIABLE substitution do not happen automatically.

```dockerfile
RUN echo "Building" && python --version
RUN ["sh", "-c", "echo Building && python --version"]
```

### Install Linux packages in a single instruction

If your project requires native DB drivers on Debian-based images:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential pkg-config default-libmysqlclient-dev \
    && rm -rf /var/lib/apt/lists/*
```

apt-get update downloads package indexes. apt-get install installs packages. -y avoids prompt. --no-install-recommends reduces unnecessary packages. Cleanup removes package index files from the same layer. Build tools should ideally stay in builder stage; final image may need corresponding runtime libraries.

Alternative Alpine example:

```dockerfile
RUN apk add --no-cache curl
```

Alternative RHEL/UBI example (depends on base image tooling):

```dockerfile
RUN microdnf install -y ca-certificates && microdnf clean all
```

Use base-specific package manager: apt on Debian/Ubuntu, apk Alpine, dnf/microdnf appropriate RPM bases. UBI minimal may not contain full dnf.

### RUN advanced options

| Option | Meaning |
|---|---|
| --mount=type=cache | Reuse package cache between builds |
| --mount=type=bind | Temporary input mount for build step |
| --mount=type=tmpfs | Temporary build scratch storage |
| --mount=type=secret | Temporary secret file/environment for step |
| --mount=type=ssh | Forward SSH agent |
| --network=none | Disable network for step |
| --network=default | Default build network |
| --network=host | Host networking on allowed builders, privileged entitlement |
| --security=... | Specialized build security mode, support/entitlements required |
| --device | Specialized CDI devices on supported experimental builders |

More detailed examples appear in Chapter 10. Do not enable insecure entitlements just to bypass ordinary build errors.

### Build context vs runtime example

Bad idea:

```dockerfile
RUN python main.py
```

A long-running server would block build or exit without making the runtime process available. Use CMD/ENTRYPOINT to start web server.

Do not run database migrations against a production DB during the image build. Migrations require runtime network and credentials; execute a separate controlled migration job or command after DB readiness. Likewise don't run systemctl enable on ordinary single-process app images expecting a Linux host boot sequence.

**Compose comparison:** Do not repeat pip install in Compose command if Dockerfile installs dependencies. Example bad approach:

```yaml
services:
  api:
    build: .
    command: sh -c "pip install -r requirements.txt && uvicorn main:app --host 0.0.0.0"
```

Better: Dockerfile RUN installs dependencies; CMD starts server; Compose just runs the built image. Runtime installation creates unpredictable, network-dependent starts and may fail in a read-only/non-root container.

---

# 7. Stage 4 — ARG and ENV

Replace first FROM and add ENV below WORKDIR. Our cumulative image becomes:

```dockerfile
# syntax=docker/dockerfile:1
ARG PYTHON_VERSION=3.14
FROM python:${PYTHON_VERSION}-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_ENV=development
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY main.py .
```

## 7.1 ARG (build argument)

Used while building. Example:

```bash
docker build --build-arg PYTHON_VERSION=3.13 -t api-image:v1 .
```

ARG before FROM may be used in FROM. Redeclare it inside a stage if later RUN needs it:

```dockerfile
ARG PYTHON_VERSION=3.14
FROM python:${PYTHON_VERSION}-slim
ARG PYTHON_VERSION
RUN echo "Python base version: $PYTHON_VERSION"
```

ARG scopes begin at declaration, are inherited by descendant stages as appropriate, and do not become runtime environment variables unless explicitly persisted (e.g. ENV). Some predefined args such as TARGETPLATFORM and BUILDPLATFORM have special scopes. Build arguments may appear in provenance/history/cache, so never use them for passwords/tokens.

## 7.2 ENV (environment variables)

```dockerfile
ENV APP_ENV=development
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
```

Becomes image default for build steps after declaration and for containers at runtime. PYTHONUNBUFFERED helps timely logs; PYTHONDONTWRITEBYTECODE avoids .pyc writes at runtime. APP_ENV is a variable that our Python code explicitly reads, not an automatic Django configuration feature.

Show value:

```bash
docker run --rm -e APP_ENV=production api-image:v1 printenv APP_ENV
```

Deprecated/alternative legacy ENV KEY value syntax can lead to confusing parsing; use KEY=value, quote spaces if necessary. Variables can be referenced in supported Dockerfile instructions but be careful of stage scope and evaluation timing.

### ARG vs ENV vs Compose .env

| Feature | ARG | ENV | Compose .env |
|---|---|---|---|
| Primary time | Build | Build + runtime default | Compose interpolation |
| Pass value | --build-arg | Dockerfile ENV / run -e | Shell or --env-file |
| Automatically in running container | No | Yes | No, unless mapped |
| Suitable for passwords | No | No | Plaintext; prefer secret management |
| Change without rebuild | Not build result | Runtime override | Yes, recreate container |

### Compose build args for same Dockerfile

```yaml
services:
  api:
    build:
      context: .
      args:
        PYTHON_VERSION: "3.14"
```

You only need args if overriding Dockerfile ARG default.

### Compose runtime overrides

```yaml
services:
  api:
    image: api-image:v1
    environment:
      APP_ENV: production
```

Dockerfile ENV APP_ENV=development is overridden for this container. Other ENV values are inherited. No rebuild needed; docker compose up -d recreates changed container config.

.env.example:

```dotenv
APP_ENV=production
```

Compose mapping alternative:

```yaml
    environment:
      APP_ENV: ${APP_ENV:-development}
```

The .env file itself is for interpolation unless explicitly passed through env_file/environment. Keep actual secret files out of Git and image context. Compose env_file variables are container runtime settings and do not automatically set build ARG.

---

# 8. Stage 5 — EXPOSE, CMD, ENTRYPOINT and SHELL

The API finally becomes runnable. Append:

```dockerfile
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Build and start:

```bash
docker build -t api-image:v1 .
docker run -d --name api-test -p 127.0.0.1:8000:8000 api-image:v1
curl http://127.0.0.1:8000/
docker logs api-test
```

On PowerShell use curl.exe or Invoke-RestMethod. Use docker rm -f api-test only when replacing this disposable test container; it force-removes the container.

## 8.1 EXPOSE

```dockerfile
EXPOSE 8000
EXPOSE 5353/udp
EXPOSE 80/tcp 443/tcp
```

Documents intended container listening ports; default protocol TCP. It does not publish a host port, open a firewall, start an app or change its configured listening port. The UDP and multiple-port examples are alternatives for other applications, not part of our API.

```bash
docker run -P api-image:v1
```

-P publishes exposed ports at dynamically assigned host ports; don't use blindly for admin services. Prefer explicit binding.

Compose requires runtime port publishing when host access is needed:

```yaml
services:
  api:
    image: api-image:v1
    ports:
      - "127.0.0.1:8080:8000"
```

Even with EXPOSE 8000 in Dockerfile, ports is necessary to intentionally publish host port 8080. Conversely, do not duplicate expose: ["8000"] merely because Dockerfile already declares it. Containers on a shared network can usually reach listening port 8000 without host publishing or EXPOSE. EXPOSE is documentation/metadata, not a security boundary.

## 8.2 CMD

Default process/arguments at runtime. Only the last CMD in a stage is effective.

Exec form (recommended):

```dockerfile
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Shell form:

```dockerfile
CMD uvicorn main:app --host 0.0.0.0 --port 8000
```

Exec form uses the process directly (subject to ENTRYPOINT), helping signal handling. Shell form invokes a shell which can interfere with clean stop unless commands use exec or appropriate handling.

Runtime override:

```bash
docker run --rm api-image:v1 python --version
```

Assuming no fixed app ENTRYPOINT, this replaces default CMD. In Compose:

```yaml
services:
  api:
    image: api-image:v1
    command: ["python", "--version"]
```

That service exits after printing version. It is an intentional overriding example, not our running API.

## 8.3 ENTRYPOINT

Defines the main executable or script that normally runs for every container.

Alternative to above CMD-only design:

```dockerfile
ENTRYPOINT ["uvicorn", "main:app"]
CMD ["--host", "0.0.0.0", "--port", "8000"]
```

Combined effective command: uvicorn main:app --host 0.0.0.0 --port 8000.

```bash
docker run --rm api-entrypoint:lab --host 0.0.0.0 --port 9000
```

Runtime arguments replace CMD arguments and append to exec-form ENTRYPOINT. The app now listens on 9000 but EXPOSE metadata stays unchanged unless rebuilt. Override entrypoint itself using --entrypoint:

```bash
docker run --rm --entrypoint python api-entrypoint:lab --version
```

| ENTRYPOINT | CMD | Actual default |
|---|---|---|
| Not set | ["python","main.py"] | python main.py |
| ["python"] | ["main.py"] | python main.py |
| ["uvicorn","main:app"] | ["--port","8000"] | uvicorn main:app --port 8000 |
| shell-form entrypoint | any | Shell entrypoint may ignore CMD/run args |

Compose equivalent for ENTRYPOINT-based alternative:

```yaml
services:
  api:
    image: api-entrypoint:lab
    command: ["--host", "0.0.0.0", "--port", "9000"]
    ports:
      - "127.0.0.1:8080:9000"
```

Compose command replaces CMD, not ENTRYPOINT. Compose entrypoint replaces the image entrypoint; when non-null it also causes Compose to ignore the image default CMD unless you supply command. null inherits image settings; empty list/string explicitly clears. Keep exec-form arrays when possible; Compose string command does not automatically apply the Dockerfile SHELL instruction.

## 8.4 Entrypoint script for initialization (optional alternative)

Create docker-entrypoint.sh:

```sh
#!/bin/sh
set -eu
echo "Starting API"
exec "$@"
```

Add to Dockerfile before CMD (use existing image /bin/sh):

```dockerfile
COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/start-api
ENTRYPOINT ["/usr/local/bin/start-api"]
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

exec replaces shell with application, allowing it to receive signals. Use LF line endings, not Windows CRLF; files with CRLF can cause bad interpreter or not found. Do not echo secrets or run uncoordinated migrations on every replica.

## 8.5 SHELL

Linux default typically ["/bin/sh","-c"]. Override for subsequent shell-form RUN/CMD/ENTRYPOINT:

```dockerfile
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
RUN echo "Building with Bash"
```

Only use Bash if installed by base or earlier package step. pipefail catches failed commands in a pipeline; it is Bash-specific, not universally supported /bin/sh. SHELL does not change exec-form operations. On Windows images syntax may use PowerShell or cmd.exe; not relevant for our Linux Python image.

## 8.6 PID 1, signals and init

Main process (PID 1) defines container lifecycle. When process exits, container stops. Do not start a web server in the background and immediately exit entrypoint. Avoid sleep infinity as a production process just to hide failures. Compose init: true or docker run --init can help reap children and forward signals; this is runtime configuration, not Dockerfile.

**Rule:** If Dockerfile defines startup CMD/ENTRYPOINT properly, Compose should not repeat it. Override only for development, migration or test service, or different runtime arguments.

---

# 9. Stage 6 — USER, LABEL, HEALTHCHECK, STOPSIGNAL, VOLUME, ONBUILD

## 9.1 USER (runtime security)

By default many images run as root. Install required system libraries as root then switch to non-root for the application.

Refactor the cumulative Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1
ARG PYTHON_VERSION=3.14
FROM python:${PYTHON_VERSION}-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_ENV=development
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && groupadd -g 10001 app \
    && useradd -u 10001 -g app -M -s /usr/sbin/nologin app
COPY --chown=10001:10001 main.py .
USER 10001:10001
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

USER changes the default user for later RUN and runtime. groupadd/useradd are Debian/Linux tools; Alpine uses addgroup/adduser with appropriate options.

| Form | Meaning |
|---|---|
| USER app | Named user |
| USER app:app | User and group names |
| USER 10001 | Numeric UID |
| USER 10001:10001 | Numeric UID:GID |
| USER root | Switch back to root, generally only during build |

If specifying user:group, supplementary group behavior differs; grant only necessary access. Non-root may still need readable files, writable temp folder and volume ownership alignment. Do not chmod 777 everything.

Our source files can simply be owned by root and readable to app in an immutable runtime (often preferable). --chown is useful when the app needs legitimate write access. For this lab, runtime read-only root filesystem is enabled later. Avoid application writes to code directories in production.

```bash
docker run --rm api-image:v1 id
docker image inspect api-image:v1 --format '{{.Config.User}}'
```

Rebuild first after changing Dockerfile. Compose user: "10001:10001" is optional override, not necessary if USER already correct. Avoid Compose user: root just to fix a permission error. Fix storage ownership/permissions. Non-root in container is distinct from rootless Docker daemon and doesn't eliminate all container risks.

## 9.2 LABEL (image metadata)

Add before USER or after USER (metadata only):

```dockerfile
LABEL org.opencontainers.image.title="Dockerfile Lab" \
      org.opencontainers.image.description="FastAPI container learning image" \
      org.opencontainers.image.authors="Charles"
```

Other OCI labels: org.opencontainers.image.source, revision, version, licenses, created. Set actual source/license/revision if known; do not invent metadata.

Compose labels attach container metadata (often consumed by proxies/automation), not the immutable image metadata. Build labels (build.labels) apply to the image. Use both when you have different goals. MAINTAINER is obsolete; use LABEL authors instead.

## 9.3 HEALTHCHECK

Add beneath EXPOSE:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=3)"]
```

No curl package is necessary because Python's stdlib can check HTTP.

| Option | Meaning |
|---|---|
| --interval | Time between normal checks |
| --timeout | Maximum duration per check |
| --start-period | Initialization failure grace |
| --start-interval | Startup cadence (supported engine versions) |
| --retries | Consecutive failures before unhealthy |
| CMD | Check command, shell or exec form |
| HEALTHCHECK NONE | Disable inherited check |

Exit 0 healthy, 1 unhealthy, 2 reserved. Only one effective HEALTHCHECK per stage. Container statuses can be starting, healthy, unhealthy. Docker engine health does not by itself restart an unhealthy but still-running process. Do not set health checks dependent on nonessential external systems unless the intended semantics match them.

Inspect:

```bash
docker inspect api-test --format '{{json .State.Health}}'
```

Compose can inherit Dockerfile check without extra configuration:

```yaml
services:
  api:
    image: api-image:v1
    # no healthcheck required
```

Or override only timing:

```yaml
services:
  api:
    image: api-image:v1
    healthcheck:
      interval: 15s
      timeout: 4s
```

The effective test remains inherited from image when no test override is specified. Alternatively define Compose healthcheck.test and options to replace it; disable: true disables inherited check. Compose depends_on condition: service_healthy can use inherited check. If Kubernetes uses the image, define appropriate probes in its Pod spec; Kubernetes does not use Dockerfile HEALTHCHECK as Pod readiness/liveness probe.

## 9.4 STOPSIGNAL

```dockerfile
STOPSIGNAL SIGTERM
```

Default SIGTERM is already common, so this is an explicit illustration. Docker sends configured signal when stopping a container, then may force termination after timeout. Use an app-supported graceful shutdown signal.

Compose stop_signal overrides image STOPSIGNAL. stop_grace_period controls time before force termination and is a separate runtime option:

```yaml
services:
  api:
    image: api-image:v1
    stop_grace_period: 30s
```

## 9.5 VOLUME

Declares an image mount point for persistent or externalized runtime data, not a named volume or host source.

Example for a Django image:

```dockerfile
VOLUME ["/app/media"]
```

Alternative shell-like syntax:

```dockerfile
VOLUME /app/media
```

Docker may create an anonymous volume there when container starts without an explicit mount. It persists independently of container lifecycle but may not be automatically reused when recreating containers. VOLUME is not a backup and cannot select storage on the host. BuildKit and older builders differ in handling changes made after VOLUME declaration.

Prefer explicit named mounts in Compose for predictable lifecycle:

```yaml
services:
  backend:
    image: django-api:v1
    volumes:
      - media_data:/app/media
volumes:
  media_data:
```

Even if Dockerfile declared VOLUME /app/media, you must attach your chosen named volume if that is what you want. In custom app images it is often better to omit VOLUME and let deployment choose storage.

For our stateless FastAPI lab, **do not add VOLUME**. Database image declares/writes its own data location; use a DB volume, not /app. Official MySQL uses /var/lib/mysql; PostgreSQL official image 18+ expects /var/lib/postgresql as mount destination (older versions use /var/lib/postgresql/data). Confirm actual image docs/config.

A volume initialized against image files may be populated with existing content (unless nocopy). Bind mounts generally obscure destination content without copying it. Never mount /app if that hides your installed .venv or source in production.

## 9.6 ONBUILD

Advanced instruction for reusable base images, executed in *child image builds*, not when running containers.

Base Dockerfile example:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
ONBUILD COPY requirements.txt .
ONBUILD RUN pip install --no-cache-dir -r requirements.txt
```

When a downstream Dockerfile uses this base via FROM, queued triggers execute using the child build context. Avoid surprising implicit operations in general-purpose base images; clear explicit Dockerfiles are easier to audit. ONBUILD does not run when Compose starts a container. Only use trusted bases and inspect trigger metadata; supported ONBUILD instructions/features vary by frontend version.


# 10. Advanced BuildKit features and multi-stage builds

## 10.1 Multi-stage builds

Each FROM begins a stage. You can copy only the artifacts needed at runtime out of a previous stage, leaving compilers, source build caches and other unnecessary files behind. The final stage is the default target.

```text
builder image
├── source
├── compiler / build tools
├── dependency installer
└── resulting runtime artifact
              |
        COPY --from=builder
              |
runtime image
├── runtime libraries
└── resulting runtime artifact
```

We will refactor the API into two stages. This example uses pip for continuity with requirements.txt.

```dockerfile
# syntax=docker/dockerfile:1
ARG PYTHON_VERSION=3.14
FROM python:${PYTHON_VERSION}-slim AS builder
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

FROM python:${PYTHON_VERSION}-slim AS runtime
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_ENV=development
WORKDIR /app
RUN groupadd -g 10001 app && useradd -u 10001 -g app -M -s /usr/sbin/nologin app
COPY --from=builder /opt/venv /opt/venv
COPY main.py .
USER 10001:10001
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=3)"]
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

The venv stays at the same path in both images; Python interpreter/ABI and OS library compatibility matters. If packages compile native modules, install required runtime shared libraries in final stage. The final ENV defaults must be set again because runtime is a separate base FROM, not FROM builder. Builder stage variables do not magically propagate across unrelated stages.

```bash
docker build --target builder -t api-builder:debug .
docker build --target runtime -t api-image:v2 .
docker image ls
docker image history api-image:v2
```

Inspect builder separately for debugging; don't publish builder artifacts containing development/private source unnecessarily.

### Named stages and inherited common base

```dockerfile
FROM python:3.14-slim AS base
WORKDIR /app
FROM base AS builder
# Build operations here
FROM base AS runtime
# Runtime copy operations here
```

base shares common instructions. builder and runtime inherit appropriate base stage settings, not each other's additions. BuildKit can skip unrelated stages when building a target.

### Compare single-stage and multi-stage

| Feature | Single-stage | Multi-stage |
|---|---|---|
| Complexity | Lower | Higher |
| Build tools in final image | Often yes | Can be excluded |
| Final image size | Depends on contents | Often smaller, not automatically |
| Attack surface | May contain unnecessary tools | Can reduce unnecessary software |
| Testing | Simple | Target specific test/debug stages |
| Copy compatibility | No stage copy | Must preserve required artifacts/libraries |

Compose target is a build-stage selector and does not launch each stage:

```yaml
services:
  api:
    build:
      context: .
      target: runtime
```

No separate builder service is needed in Compose.

## 10.2 Cache mounts

```dockerfile
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
```

Download cache persists across builds in the builder, not final filesystem. For a cache mount do not add --no-cache-dir if you want pip to use it.

| Option | Meaning |
|---|---|
| target | Mount path in build step |
| id | Cache identifier |
| sharing=shared | Multiple writers allowed |
| sharing=private | Separate cache for concurrent writers |
| sharing=locked | Wait for exclusive access |
| uid/gid/mode | Initial cache permission/ownership |
| from/source | Seed from another stage/image/context, where supported |

Example apt caches require compatible apt cleanup configuration and exclusive locking:

```dockerfile
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends curl
```

This is optional; some Debian base images clean archive cache automatically unless configured otherwise. Do not confuse BuildKit's cache directories with persistent MySQL/Redis volumes. Cache can be evicted; builds must work without it. Use trusted isolated caches in CI.

## 10.3 Temporary bind and tmpfs mounts

```dockerfile
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install --no-cache-dir -r /tmp/requirements.txt
```

Bind mount source from build context is read-only by default, usable only for the step; resulting installed files outside mount are retained. from/source can reference stage, image, or named context. Unlike COPY, the mounted source file is not itself baked into the layer. Changes written into a bind mount with rw during a build are discarded after instruction.

```dockerfile
RUN --mount=type=tmpfs,target=/scratch,size=67108864 \
    sh -c 'echo temporary > /scratch/test'
```

The scratch data is temporary. This is distinct from Compose tmpfs, which is attached to running containers.

## 10.4 Build secrets

Never put secret tokens in ARG, ENV, COPY .env, literal RUN commands or Dockerfile comments. Deleting later is insufficient.

Instead, use BuildKit:

```dockerfile
RUN --mount=type=secret,id=pip_config,target=/etc/pip.conf,required=true \
    pip install --no-cache-dir -r requirements.txt
```

This is an alternative to normal installation, for an authorized private package registry whose pip config file contains credentials.

```bash
docker build --secret id=pip_config,src=./private/pip.conf -t api-private:lab .
```

The secret is presented only to this RUN instruction; it is not intentionally persisted in the image. The process can still leak it if it copies the secret into output/logs or downloads sensitive artifacts. Keep private source outside context or excluded by .dockerignore.

Secret options: id, target, env (supported versions), required, uid/gid/mode; default path /run/secrets/ID for file source. Secret content changes alone do not normally invalidate cached results; explicitly manage cache refresh when authorized credentials change.

Compose build secret equivalent (alternative for the private registry build):

```yaml
services:
  api:
    build:
      context: .
      secrets:
        - pip_config
secrets:
  pip_config:
    file: ./private/pip.conf
```

Build secrets and runtime service secrets are separate grants. A top-level declaration alone does not inject it into the container. Runtime example:

```yaml
services:
  api:
    image: api-image:v2
    secrets:
      - db_password
secrets:
  db_password:
    file: ./secrets/db_password.txt
```

The API must explicitly read /run/secrets/db_password; not automatic environment substitution. Local Compose file-backed secrets are not encrypted at rest by default. Protect host file permissions and use a proper secret provider for production.

## 10.5 SSH mounts

For a private Git dependency you are authorized to access:

```dockerfile
RUN --mount=type=ssh,required=true git clone git@github.com:YOUR_ORG/private-lib.git /tmp/lib
```

This requires Git/SSH clients installed, a verified known_hosts entry and access to your SSH agent. Pin reviewed dependency revisions; do not disable StrictHostKeyChecking. Do not COPY private keys into the image.

```bash
docker build --ssh default -t api-private:lab .
```

Compose build.ssh can forward an authorized agent (e.g. ssh: ["default"]) on compatible installations. This is not runtime SSH access.

## 10.6 Heredocs

Modern Dockerfile frontend can create multi-line scripts without long shell escapes:

```dockerfile
RUN <<EOF_SH
set -eu
python --version
echo "Build completed"
EOF_SH
```

Alternative use COPY heredoc to author a file:

```dockerfile
COPY <<'EOF_TEXT' /app/notice.txt
Dockerfile lab
EOF_TEXT
```

Quoting heredoc delimiter affects expansion, just as in shell contexts subject to Dockerfile frontend behavior. Use proper files for long scripts so they can be reviewed/tested separately.

## 10.7 Multiple build platforms

```bash
docker buildx ls
docker buildx inspect
docker buildx build --platform linux/amd64 -t api-image:v2 --load .
```

Your Lenovo Celeron is x86-64 (amd64). arm64 is another common target for ARM hosts. Cross-platform builds may use emulation, native multi-node builders or cross-compilation, depending on application and configuration. Emulation can be slow.

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t codecharles/devops-lab:api-multi-v1 --push .
```

This publishes multi-platform output, requiring configured builder support/registry authentication. On Windows PowerShell use a single line, or backtick for continuation. Multi-platform outputs normally go to registry or a supported image store; traditional --load may be single-platform only. Do not force FROM --platform=linux/amd64 everywhere, which can harm portability.

BuildKit predefined args BUILDPLATFORM, TARGETPLATFORM, TARGETARCH, TARGETOS help cross compilation. These are globally available for FROM; redeclare ARG within a stage to use them in its RUN commands.

## 10.8 External caches, SBOM and provenance

Illustrative CI registry cache, separate from the released tag:

```bash
docker buildx build \
  --cache-from type=registry,ref=codecharles/devops-lab:api-buildcache \
  --cache-to type=registry,ref=codecharles/devops-lab:api-buildcache,mode=max \
  --sbom=true --provenance=true \
  -t codecharles/devops-lab:api-v3 --push .
```

Registry cache support depends on builder/registry. mode=max can export intermediate build layers, so keep cache private and do not persist secrets into layer contents. SBOM lists software components; provenance describes build origin/context depending on settings. Neither automatically proves trust or absence of vulnerabilities. Pin and verify trusted builders, source and signatures.

---

# 11. Final example — FastAPI with uv and Docker Compose

This chapter replaces pip requirements workflow with uv, since you already use uv sync/add. We will use the same main.py API from Chapter 2. The project is a simple flat, non-packaged app, no Python package build needed. For an existing installable project or workspace, follow its real pyproject/lock structure and the official uv Docker guide.

## 11.1 Local project preparation

```text
dockerfile-lab/
├── .dockerignore
├── .gitignore
├── .env.example
├── Dockerfile
├── compose.yaml
├── main.py
├── pyproject.toml
└── uv.lock
```

Create pyproject.toml:

```toml
[project]
name = "dockerfile-lab"
version = "0.1.0"
requires-python = ">=3.14,<3.15"
dependencies = [
    "fastapi",
    "uvicorn",
]

[tool.uv]
package = false
```

From project directory:

```bash
uv python install 3.14
uv lock
uv sync --locked
uv run uvicorn main:app --host 127.0.0.1 --port 8000
```

You generate uv.lock locally. Commit pyproject.toml and uv.lock, not .venv. The Dockerfile assumes lockfile exists and is current. Review resolved packages before building; update and re-lock deliberately.

.gitignore:

```text
.env
.env.*
!.env.example
.venv/
__pycache__/
secrets/
```

Use the .dockerignore from Chapter 2.

## 11.2 Final Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# Build-time base selection
ARG PYTHON_VERSION=3.14

# Stage 1: dependency building
FROM python:${PYTHON_VERSION}-slim AS builder

# uv binary copied from the official image
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

WORKDIR /app

# Match the runtime Python and keep cache mount safe for copying
ENV UV_PYTHON_DOWNLOADS=0 \
    UV_LINK_MODE=copy \
    UV_PROJECT_ENVIRONMENT=/app/.venv

# Change dependency inputs less often than application code
COPY pyproject.toml uv.lock ./

# Install production dependencies, not dev group or local project
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-install-project

# Stage 2: minimal application runtime
FROM python:${PYTHON_VERSION}-slim AS runtime

WORKDIR /app

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_ENV=development

LABEL org.opencontainers.image.title="Dockerfile Lab" \
      org.opencontainers.image.description="FastAPI with uv and multi-stage build"

# Create runtime identity
RUN groupadd -g 10001 app \
    && useradd -u 10001 -g app -M -s /usr/sbin/nologin app

# Copy only runtime environment and source
COPY --from=builder /app/.venv /app/.venv
COPY main.py /app/main.py

USER 10001:10001

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=3)"]

STOPSIGNAL SIGTERM

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

The official uv image latest tag is used for illustrative lab convenience only. Before a release, replace it with a reviewed version or digest, similarly pin base Python. Same interpreter family and venv path in both stages matter. This no-install-project strategy works for our simple flat application with copied main.py. If your project needs an actual package installed, copy necessary source and metadata, then uv sync --locked --no-dev --no-editable before copying the environment and needed runtime resources. Workspaces may require --frozen --no-install-workspace for initial dependency-only sync before final --locked validation.

### Layer-by-layer explanation of final Dockerfile

| Instruction | What happens | Runtime image? |
|---|---|---|
| syntax | Select frontend | Build only |
| ARG PYTHON_VERSION | Choose base version | Build configuration |
| FROM ... AS builder | Load Python base | Builder stage |
| COPY --from=uv | Copy uv executables | Builder only |
| WORKDIR /app | Set build path | Builder defaults |
| UV_* ENV | Control uv behavior | Builder only |
| COPY pyproject/lock | Add dependency definitions | Builder only |
| RUN uv sync | Create and populate venv | Copied outcome |
| FROM ... AS runtime | Begin fresh runtime filesystem | Yes |
| WORKDIR /app | Default runtime directory | Yes |
| ENV PATH etc. | Locate venv, configure Python/app | Yes |
| LABEL | Image metadata | Yes |
| RUN groupadd/useradd | Create non-root identity files | Yes |
| COPY --from=builder | Transfer venv into final stage | Yes |
| COPY main.py | Transfer API code | Yes |
| USER | Default process UID:GID | Yes |
| EXPOSE | Port metadata | Yes |
| HEALTHCHECK | Container health test metadata | Yes |
| STOPSIGNAL | Graceful stop signal metadata | Yes |
| CMD | Default server invocation | Yes |

uv itself need not be in runtime because venv contains the installed program. Do not use uv run in this final runtime; direct uvicorn is available on PATH. uv run may attempt sync when used in other images, which is undesired for immutable/read-only deployments unless deliberately disabled.

## 11.3 Build, run and inspect before Compose

```bash
docker build --target runtime -t codecharles/devops-lab:api-v1 .
docker image history codecharles/devops-lab:api-v1
docker image inspect codecharles/devops-lab:api-v1 --format '{{json .Config.Cmd}}'
docker run --rm -p 127.0.0.1:8000:8000 codecharles/devops-lab:api-v1
```

In another terminal:

```bash
curl http://127.0.0.1:8000/healthz
```

Expected {"status":"ok"}. Stop the foreground disposable container with Ctrl+C. If using -d, stop it using docker stop NAME.

## 11.4 Final Compose file — no unnecessary duplication

```yaml
name: dockerfile-lab

services:
  api:
    image: codecharles/devops-lab:api-v1
    build:
      context: .
      dockerfile: Dockerfile
      target: runtime
    environment:
      APP_ENV: ${APP_ENV:-production}
    ports:
      - "127.0.0.1:8080:8000"
    restart: unless-stopped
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
    stop_grace_period: 30s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

Notice the omissions: no command, entrypoint, working_dir, user, expose, healthcheck or stop_signal repeated. The application inherits its image defaults. APP_ENV is intentionally overridden; ports, restart, init, storage, capabilities, CPU/memory limits and logging belong to runtime service configuration. Verify limits for your workload.

.env.example:

```dotenv
APP_ENV=production
```

No real secrets here. Create .env only for necessary local variables.

```bash
docker compose config -q
docker compose build api
docker compose up -d --wait
docker compose ps
docker compose logs --tail=30 api
docker compose exec api id
curl http://127.0.0.1:8080/
curl http://127.0.0.1:8080/healthz
docker compose down
```

Expected environment is production, although Dockerfile default is development. This lab lacks authentication/public TLS and should remain on localhost. No database state is needed by this simple API.

### Development override file

compose.dev.yaml:

```yaml
services:
  api:
    environment:
      APP_ENV: development
    command: ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
    volumes:
      - ./main.py:/app/main.py:ro
```

```bash
docker compose -f compose.yaml -f compose.dev.yaml up -d --build
```

Only CMD and APP_ENV change; read-only source is mounted intentionally. The venv remains intact because we mount a single file, not /app. For multi-file source trees, prefer a distinct source directory or mask only the .venv carefully; avoid accidentally using a Windows virtualenv inside a Linux image. A real hot reload may require platform-specific file watching settings.

---

# 12. Adapting the design to your actual applications

## 12.1 Django REST Framework (uv-managed, existing Django project)

Imagine:

```text
django-backend/
├── manage.py
├── config/
│   ├── settings.py
│   └── wsgi.py
├── users/
├── products/
├── pyproject.toml
├── uv.lock
├── Dockerfile
└── .dockerignore
```

Add gunicorn as a runtime dependency and lock it:

```bash
uv add gunicorn
```

Keep database driver dependency compatible with actual DB. PostgreSQL may use psycopg with a suitable binary/system distribution; MariaDB/MySQL often uses mysqlclient, which may need compiler/header build dependencies and matching runtime shared libraries. Do not assume one Dockerfile supports all databases without adaptation.

Sample for a simple Django project using uv, SQLite for smoke tests or a DB driver already usable without extra native build packages:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.14-slim AS builder
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv
ENV UV_PYTHON_DOWNLOADS=0 UV_LINK_MODE=copy
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-install-project

FROM python:3.14-slim AS runtime
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
RUN groupadd -g 10001 app && useradd -u 10001 -g app -M app \
    && mkdir -p /app/media /app/staticfiles \
    && chown 10001:10001 /app/media /app/staticfiles
COPY --from=builder /app/.venv /app/.venv
COPY . .
USER 10001:10001
EXPOSE 8000
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "2", "--access-logfile", "-", "--error-logfile", "-"]
```

This example assumes flat Django layout and config.wsgi. If yours differs, change module. Ensure .dockerignore excludes .venv, .env, db.sqlite3 and locally uploaded data. Existing installed package projects may need installation with --no-editable. Configure real settings: SECRET_KEY from external secret, DEBUG=False in production, allowed hosts, trusted CSRF origins, DB credentials, STATIC_ROOT and MEDIA_ROOT. SQLite location must be writable/mounted if persistently used. Do not use Django development server in production.

### Native MySQL/MariaDB dependency variant

If mysqlclient must compile from source, before uv sync in builder add:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential pkg-config default-libmysqlclient-dev \
    && rm -rf /var/lib/apt/lists/*
```

In a Debian slim runtime, install corresponding runtime library (commonly libmariadb3 when linked to MariaDB client; verify actual build output and selected distro). Use ldd on the installed extension and check library availability. Do not copy an entire /usr/lib tree from a different distribution or architecture.

### Django Compose responsibilities

```yaml
services:
  backend:
    image: codecharles/devops-lab:django-v1
    build: .
    env_file:
      - .env
    volumes:
      - media_data:/app/media
    ports:
      - "127.0.0.1:8000:8000"
    restart: unless-stopped
volumes:
  media_data:
```

This is a backend-only fragment, not a full database stack. Your .env/secret configuration must point to an available DB. We do not repeat CMD, USER, WORKDIR. If media permissions differ due to mount ownership, fix with a controlled initialization operation. Avoid broad permission grants.

Migrations (one-off command overrides CMD for this invocation):

```bash
docker compose run --rm backend python manage.py migrate
docker compose up -d backend
```

If ENTRYPOINT is a fixed executable, override entrypoint appropriately or use pass-through entrypoint script. Coordinate DB migration with backup and backward-compatible deployments. Static files: either collect at build with safe build settings (only if it needs no secrets/DB), or in a reviewed release step into a shared static volume; don't embed environment secrets in RUN collectstatic.

Example using Nginx to read media (Nginx config must serve actual /media/ path):

```yaml
services:
  backend:
    build: .
    volumes:
      - media_data:/app/media
  nginx:
    image: nginx:stable-alpine
    volumes:
      - media_data:/usr/share/nginx/html/media:ro
volumes:
  media_data:
```

A read-only Nginx mount shares files with backend writes. Protect private evidence files; for your evidence management project, do not expose sensitive uploads as publicly readable static media. Serve them via authenticated authorization checks or protected internal redirect/object-store access. General public media and forensic evidence have different confidentiality requirements.

### Django health check

Add an appropriate endpoint to Django (e.g. /healthz) and HEALTHCHECK like FastAPI. An app health endpoint should not expose secrets. Django ALLOWED_HOSTS must allow internal health check host where appropriate. For Kubernetes, define separate liveness/readiness/startup probes rather than relying on Dockerfile HEALTHCHECK.

## 12.2 React build served by Nginx (multi-stage)

For an existing React/Vite project with package-lock.json, npm run build producing dist:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-slim AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

FROM nginx:stable-alpine AS runtime
COPY --from=builder /app/dist/ /usr/share/nginx/html/
EXPOSE 80
```

Nginx image already provides ENTRYPOINT and CMD; don't repeat them without a reason. For SPA routing, add a reviewed /etc/nginx/conf.d/default.conf using try_files $uri $uri/ /index.html; adapt API routing. Nginx default image may start with master as root but workers as non-root; use an approved unprivileged Nginx image and adjust listening ports/paths if required. React build-time client variables become public browser code: do not include secrets in them.

Compose fragment:

```yaml
services:
  frontend:
    image: codecharles/devops-lab:react-v1
    build: ./frontend
    ports:
      - "127.0.0.1:3000:80"
```

Do not run npm install or npm run build in Compose command; output is built into the image.

## 12.3 Node.js/Express

For an existing JS Express project with package-lock.json and server.js:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-slim
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY --chown=node:node . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

App must listen on 0.0.0.0:3000 and read runtime configuration. TypeScript requires build stage and copying compiled artifacts. Some native node modules require a compiler stage and matching runtime libraries. Use the Node image's supported non-root account, and avoid injecting development node_modules via bind mount.

## 12.4 Custom Nginx image versus configuration bind mount

Dockerfile:

```dockerfile
FROM nginx:stable-alpine
COPY default.conf /etc/nginx/conf.d/default.conf
COPY site/ /usr/share/nginx/html/
EXPOSE 80
```

Image rebuild needed after configuration changes. This is good for a versioned config and reproducible release. Compose:

```yaml
services:
  web:
    image: codecharles/devops-lab:nginx-v1
    build: .
    ports:
      - "127.0.0.1:8080:80"
```

Alternative: use unmodified Nginx image and read-only bind mount:

```yaml
services:
  web:
    image: nginx:stable-alpine
    volumes:
      - ./default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./site:/usr/share/nginx/html:ro
    ports:
      - "127.0.0.1:8080:80"
```

Do not use both baked config and bind mount at the same destination unless you deliberately override image configuration. After changing bind-mounted config, check nginx -t and reload; image filesystem is unchanged.

## 12.5 Databases — generally no custom Dockerfile needed

For MySQL, MariaDB, Redis and PostgreSQL use trusted official images with environment variables/secrets, configured data mounts and version pins. Custom Dockerfile is appropriate only if you truly need a derived image with installed extensions/config.

```yaml
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
    secrets: [db_root_password]
    volumes:
      - db_data:/var/lib/mysql
volumes:
  db_data:
secrets:
  db_root_password:
    file: ./secrets/db_root_password.txt
```

Do not COPY DB live data into image. MySQL initialization variables only apply when initializing a fresh database; changing them does not reset existing users. Keep storage backups separate from image tags.

---

# 13. Dockerfile versus Docker Compose — exact comparison

The key distinction: Dockerfile image defaults are inherited by containers. Compose may override those defaults deliberately but it also manages runtime features that Dockerfile cannot specify.

| Dockerfile instruction | Compose equivalent / related feature | Repeat? |
|---|---|---|
| FROM | build.context, image output reference | NO; FROM selects base, image names output |
| WORKDIR /app | working_dir: /app | NO unless change |
| RUN pip install | No direct runtime equivalent | NO; build once |
| COPY source /app | volumes / configs | NO unless intentional runtime mount |
| ADD | None directly | NO |
| ENV APP_ENV | environment / env_file | NO for same default; YES to override |
| ARG PYTHON_VERSION | build.args | Optional override |
| USER 10001 | user | NO unless different runtime identity needed |
| CMD | command | NO unless intentional override |
| ENTRYPOINT | entrypoint | NO unless intentional override |
| EXPOSE 8000 | expose (internal metadata) | NO |
| EXPOSE 8000 | ports (host publishing) | YES if host publishing needed, not duplicate purpose |
| HEALTHCHECK | healthcheck | NO unless override/disable |
| LABEL | labels / build.labels | Container and image metadata differ |
| VOLUME /data | volumes + top-level volumes | YES for explicit named storage; optional image declaration |
| STOPSIGNAL | stop_signal | NO unless change |
| SHELL | Explicit shell command | NO direct inherited Compose command shell behavior |
| ONBUILD | Downstream FROM build | No runtime equivalent |
| FROM AS builder | build.target | Optional target selection |

Runtime-only Compose features: container_name, hostname, networks, restart, depends_on, published ports, named volumes and mounts, runtime secrets/configs, replicas, CPU/memory limits, init, logging, security_opt, cap_drop/cap_add, privileged, read_only, tmpfs, profiles, health-dependent startup ordering.

Build-only features: installing dependencies, compile/build operations, COPY/ADD context, stage selection, build arguments, build mounts, build secrets, cache export, image output tags.

## 13.1 Bad duplicated configuration vs clean configuration

Given Dockerfile:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
ENV APP_ENV=development
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY main.py .
RUN groupadd -g 10001 app && useradd -u 10001 -g app -M app
USER 10001:10001
EXPOSE 8000
HEALTHCHECK --interval=30s CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=3)"]
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Overconfigured Compose (redundant, not inherently invalid):

```yaml
services:
  api:
    build: .
    working_dir: /app
    user: "10001:10001"
    expose: ["8000"]
    command: ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
    environment:
      APP_ENV: development
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=3)"]
      interval: 30s
    ports:
      - "127.0.0.1:8080:8000"
```

Clean equivalent when same defaults desired:

```yaml
services:
  api:
    build: .
    ports:
      - "127.0.0.1:8080:8000"
```

Why remove duplication? If build changes default user or command, a stale Compose override may unexpectedly prevent that change. Keep defaults close to image, override only site-specific needs. Healthcheck in the above example is the same default test and interval, so unnecessary.

## 13.2 Intentional command override — Django

Dockerfile CMD gunicorn. A runtime migration service:

```yaml
services:
  migrate:
    image: codecharles/devops-lab:django-v1
    env_file: .env
    command: ["python", "manage.py", "migrate", "--noinput"]
    restart: "no"
  backend:
    image: codecharles/devops-lab:django-v1
    env_file: .env
    depends_on:
      migrate:
        condition: service_completed_successfully
```

An illustrative fragment; supply DB service/health dependencies and ensure valid settings. Same image, different commands and lifecycle. Use explicit non-forked, coordinated migration release management in production.

## 13.3 Runtime configuration precedence mental model

Dockerfile yields image configuration. Docker run / Compose create merges or overrides it. If you edit a Compose runtime field, recreate via docker compose up -d; docker compose restart only restarts existing container config. If Dockerfile/source changes, rebuild with docker compose build or up --build and recreate.

```text
Dockerfile CMD/ENV/USER/WORKDIR
          |
      Image metadata
          |
   Compose explicit overrides
          |
      Container configuration
          |
       Process execution
```

Inspect actual vs source image:

```bash
docker image inspect api-image:v1 --format '{{json .Config.Cmd}}'
docker inspect CONTAINER --format '{{json .Config.Cmd}}'
docker inspect CONTAINER --format '{{json .Config.Entrypoint}}'
docker inspect CONTAINER --format '{{.Config.User}}'
docker inspect CONTAINER --format '{{json .Mounts}}'
```

Use docker compose ps to determine actual container name. Be cautious inspecting Env fields since secrets may be exposed.

---

# 14. Docker Hub — your codecharles/devops-lab repository

You already created the namespace codecharles and repository devops-lab. The complete image reference is registry/namespace/repository:tag.

```text
docker.io/codecharles/devops-lab:api-v1
│         │           │          └── tag you chose
│         │           └── repository
│         └── user namespace
└── registry (Docker Hub)
```

The local original image name does not automatically become a folder or appended tag in Docker Hub. A tag points to an image manifest (or index) in the repository.

### Build directly

```bash
docker login
docker build -t codecharles/devops-lab:b-image-v1 .
docker push codecharles/devops-lab:b-image-v1
```

### Or tag an existing local image

```bash
docker build -t b-image:v1 .
docker tag b-image:v1 codecharles/devops-lab:b-image-v1
docker push codecharles/devops-lab:b-image-v1
```

The tag b-image-v1 is manually chosen. Docker does not append v1 by itself; omitted tag defaults to latest. New tag refers to same local image content at tagging time. It does not rebuild/copy all layers locally.

### Pull on a server

```bash
docker login
docker pull codecharles/devops-lab:b-image-v1
docker run --rm -p 127.0.0.1:8080:8000 codecharles/devops-lab:b-image-v1
```

Private repo needs authorized credentials. Use scoped access tokens rather than sharing personal credentials; protect Docker credential storage. Registry does not contain .env, database volume, host configurations or Compose file unless intentionally packaged (secrets should never be packaged).

### Compose build/push

```yaml
services:
  api:
    image: codecharles/devops-lab:api-v1
    build: .
```

```bash
docker compose build api
docker compose push api
```

### Production Compose using image only

```yaml
services:
  api:
    image: codecharles/devops-lab:api-v1
    ports:
      - "127.0.0.1:8080:8000"
    restart: unless-stopped
```

```bash
docker compose pull api
docker compose up -d --no-build
```

Prefer an approved digest for actual deployment to ensure exact content:
codecharles/devops-lab@sha256:ACTUAL_DIGEST (replace placeholder). A tag can be moved unless registry restrictions prevent it. Separate repository per real product/service with version tags is usually clearer than mixing unrelated apps under one lab repository. Private image visibility does not replace secret management.

---

# 15. Security, image optimization and practical troubleshooting

## 15.1 Security checklist

- [ ] Start from trusted maintained base images; check tags and digests.
- [ ] Use .dockerignore and .gitignore; keep secrets out of image layers and context.
- [ ] Lock dependency versions and review changes; scan source and image.
- [ ] Use BuildKit secrets only for authorized build dependencies.
- [ ] Build as necessary, launch app as non-root.
- [ ] Avoid privileged runtime, Docker socket, unnecessary capabilities and insecure entitlements.
- [ ] Use minimal packages and a multi-stage build where appropriate.
- [ ] Add meaningful health checks and exec-form startup.
- [ ] Do not ship debug tooling unless justified.
- [ ] Use runtime-only configuration for environment-dependent secrets.
- [ ] Keep database data in named volumes or external durable storage, not the image.
- [ ] Verify logs, backup and rollback; rotate leaked credentials.
- [ ] Preserve provenance and verify approved images before deployment.

### Trivy / SBOM example

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 codecharles/devops-lab:api-v1
trivy config .
syft codecharles/devops-lab:api-v1 -o cyclonedx-json > sbom.json
```

Install approved versions; scanners may require vulnerability database updates. A vulnerability report does not automatically prove exploitability, and a clean report does not prove safety. Review actual impact, record exceptions and remediate. Cosign can sign and verify image signatures/attestations for your authorized registry and identity. Use official docs for keyless or key-backed policy and verify expected signer/issuer.

## 15.2 Optimize build size and time

| Bad practice | Better practice |
|---|---|
| COPY . . before dependency install | Copy lockfile and dependency manifests first |
| apt-get update in separate cached RUN | Combine update/install/cleanup |
| Download then delete in later layer | Clean within single RUN or use stage |
| Build tools in runtime | Copy only needed artifacts/runtime libs |
| Huge context | .dockerignore |
| Repeated dependency installs at startup | RUN at build |
| Floating base without review | Pin and update explicitly |
| Credentials in layer then delete | Secret mounts |
| Unnecessary shell server wrapper | exec-form CMD/ENTRYPOINT |
| Always use --no-cache | Cache correctly; invalidate deliberately |
| Ship dev packages/test suites | Production dependency selection |
| Root everywhere | Non-root runtime and needed permissions |
| Hardcoded DB host IP | Runtime env and service DNS |
| Build once per environment | Promote same image digest with runtime config |

## 15.3 Common errors and what they mean

| Error/symptom | Likely reason | Investigation/solution |
|---|---|---|
| failed to read dockerfile | Wrong location/context | Verify pwd, ls, -f |
| COPY failed: file not found | Wrong context or .dockerignore | Inspect tree, ignore rules |
| unable to prepare context | Path does not exist | Correct last build argument |
| manifest unknown | Image repository/tag wrong or not published | Check registry reference |
| no matching manifest | Architecture mismatch | Verify platform/image support |
| exec format error | Wrong binary architecture or script format | Verify platform and shebang |
| permission denied | USER, file owner/mode, mount | Inspect id/ls, fix minimal permissions |
| /bin/sh: command not found | Missing shell/tool in image | Use installed executable or suitable debug image |
| executable file not found in PATH | PATH or copied dependencies wrong | Check Dockerfile ENV, files |
| bad interpreter | CRLF/shebang/missing interpreter | Convert script to LF |
| container exits immediately | CMD/ENTRYPOINT exited | docker logs, inspect State |
| unchanged code after restart | Image not rebuilt | docker compose up -d --build |
| changes after build not visible | Bind mount hides copied files | Inspect mounts |
| image huge | Cache/tooling/large copied files | image history, context, multi-stage |
| pip/uv requires build compiler | Native package lacks wheel | Correct build dependencies + runtime libs |
| healthcheck failed | Wrong port/path or command missing | Inspect .State.Health |
| port connection refused | App listens on 127.0.0.1 inside or wrong mapping | Bind app 0.0.0.0; publish host |
| pull access denied | Private repo auth/name mismatch | docker login, scoped credential |
| OOMKilled | Memory limit/node pressure | inspect, docker stats |
| no space left on device | Build cache/images/volumes | docker system df; review cleanup |
| DB data absent after recreate | Wrong mount/project/name/version | Inspect volumes; do not delete before recovery |

### Investigation commands

```bash
docker context ls
docker buildx ls
docker build --progress=plain -t api-image:debug .
docker image history api-image:debug
docker image inspect api-image:debug
docker ps -a
docker logs --tail=100 api-test
docker inspect api-test --format '{{json .State}}'
docker inspect api-test --format '{{json .Mounts}}'
docker stats
docker system df
docker run --rm --entrypoint python api-image:debug --version
docker run --rm --entrypoint sh api-image:debug -c 'id; pwd; ls -lah /app'
```

The final shell command only works if image has sh, as our Python slim does. Do not echo production environment secrets while troubleshooting. Docker Desktop on Windows runs Linux containers in its managed Linux environment; paths and permissions may differ from Windows.

### Cleanup commands (destructive, inspect first)

```bash
docker image ls
docker system df
docker buildx du
```

| Command | What it removes |
|---|---|
| docker image rm NAME:TAG | Tag/image when allowed, not associated DB volume |
| docker container rm STOPPED | Stopped container writable layer; not named volumes |
| docker builder prune | Eligible unused builder cache |
| docker image prune | Eligible dangling images by default |
| docker system prune | Broad unused stopped containers/networks/images/cache |
| docker volume prune | Eligible unused volumes; can destroy data |
| docker compose down -v | Declared nonexternal volumes and attached anonymous volumes |

Do not run broad prune commands on production or data you need without checking scope and backup. Named volume is not an image, and registry image deletion does not remove local or server database volumes.

---

# 16. Quick Dockerfile reference — all core instructions

| Instruction | Example | Function |
|---|---|---|
| FROM | FROM python:3.14-slim | Base image/new stage |
| RUN | RUN pip install -r requirements.txt | Build-time command |
| CMD | CMD ["python","main.py"] | Default runtime command/args |
| ENTRYPOINT | ENTRYPOINT ["python"] | Default executable |
| COPY | COPY main.py /app/ | Copy context/stage files |
| ADD | ADD archive.tar.gz /app/ | Copy plus supported archive/remote behavior |
| WORKDIR | WORKDIR /app | Working directory |
| ENV | ENV APP_ENV=dev | Image/runtime defaults |
| ARG | ARG PYTHON_VERSION=3.14 | Build argument |
| EXPOSE | EXPOSE 8000 | Port metadata |
| USER | USER 10001:10001 | Default user |
| LABEL | LABEL purpose="lab" | Image metadata |
| VOLUME | VOLUME ["/data"] | Image mount point declaration |
| STOPSIGNAL | STOPSIGNAL SIGTERM | Stop signal |
| HEALTHCHECK | HEALTHCHECK CMD ... | Health command |
| SHELL | SHELL ["/bin/sh","-c"] | Shell-form interpreter |
| ONBUILD | ONBUILD COPY . /app/ | Child-build trigger |
| MAINTAINER | Deprecated; use LABEL | Legacy metadata |

Parser directives, not ordinary instructions: syntax, escape, check. BuildKit flags and options vary by Dockerfile frontend/Engine version. Check official docs before using experimental features.

## Dockerfile and Linux familiarity

| Dockerfile example | Familiar Linux operation |
|---|---|
| FROM ubuntu:24.04 | Start with Ubuntu userspace/base filesystem |
| WORKDIR /app | cd /app (persistent Dockerfile default) |
| RUN apt-get install | Linux package management |
| RUN mkdir/chown/chmod | Directory creation/file security |
| COPY --chown | Copy with ownership |
| ENV PATH=... | Export/default PATH, persisted in image metadata |
| USER app | Set process user (not interactive su) |
| RUN --mount=... | Temporary build mount (not normal host mount command) |
| EXPOSE | Document expected listening socket (not firewall rule) |
| CMD | Service program startup (not systemctl) |
| HEALTHCHECK | Automated service check (not systemd watchdog) |
| STOPSIGNAL SIGTERM | UNIX process termination signal |
| VOLUME /data | Image storage declaration (not /etc/fstab) |

## Learning exercises

1. Build basic FROM image, inspect history.
2. Add workdir and requirements copy; rebuild.
3. Install dependencies and copy main.py; compare layer usage.
4. Add CMD and EXPOSE; run with and without publishing port.
5. Add ENV and override with Docker run and Compose.
6. Add USER; check actual id.
7. Add HEALTHCHECK; observe healthy state.
8. Change only main.py and rebuild; identify reused dependency cache.
9. Build the multi-stage uv example; inspect runtime and builder separately.
10. Use Compose without duplicating Dockerfile defaults.
11. Use a development override for command and source.
12. Tag and push a private image to codecharles/devops-lab:api-v1.
13. Pull on a separate authorized test environment using matching runtime config.
14. Scan the image, review results, patch and rebuild.

## Official documentation

- Dockerfile instruction reference: https://docs.docker.com/reference/dockerfile/
- Build context: https://docs.docker.com/build/concepts/context/
- Docker build CLI: https://docs.docker.com/reference/cli/docker/buildx/build/
- Build cache: https://docs.docker.com/build/cache/
- Cache optimization: https://docs.docker.com/build/cache/optimize/
- Multi-stage builds: https://docs.docker.com/build/building/multi-stage/
- Building best practices: https://docs.docker.com/build/building/best-practices/
- Build secrets: https://docs.docker.com/build/building/secrets/
- Multi-platform images: https://docs.docker.com/build/building/multi-platform/
- Compose reference: https://docs.docker.com/reference/compose-file/
- Compose build: https://docs.docker.com/reference/compose-file/build/
- Compose service settings: https://docs.docker.com/reference/compose-file/services/
- Runtime secrets: https://docs.docker.com/compose/how-tos/use-secrets/
- Docker Hub push: https://docs.docker.com/docker-hub/repos/manage/hub-images/push/
- uv Docker guide: https://docs.astral.sh/uv/guides/integration/docker/
- uv lock and sync: https://docs.astral.sh/uv/concepts/projects/sync/
- Django deployment checklist: https://docs.djangoproject.com/en/stable/howto/deployment/checklist/

**Validation note:** Markdown examples are instructional, checked for basic structure and syntax where possible. Docker builds and containers were not executed against your machine in this workspace. Always verify actual dependency locks, image version/platform support and base libraries when adapting these examples.

**Golden rule:** Dockerfile = how to build an image and its default process. Docker Compose = how to run/configure one or more containers. Do not repeat inherited defaults without a reason, but do configure runtime networking, persistent storage, security, secrets and environment-specific behavior.
