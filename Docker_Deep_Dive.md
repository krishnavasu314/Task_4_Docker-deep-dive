# Docker Deep Dive

## 1) The Problem Docker Solves

Docker solves the classic _"it works on my machine"_ problem.

Before containers, teams often faced:
- Different OS versions across developer laptops, test servers, and production
- Dependency conflicts between applications on the same machine
- Slow, inconsistent handoffs from development to deployment
- Difficult rollback and environment recreation

Docker packages an app with its runtime, dependencies, and configuration into an **image**, then runs that image as an isolated **container**.  
Result: consistent behavior across environments with faster startup than traditional virtual machines.

---

## 2) Virtual Machines vs Docker

| Aspect | Virtual Machines (VMs) | Docker Containers |
|---|---|---|
| Isolation level | Hardware-level virtualization | OS-level process isolation |
| Guest OS | Each VM includes full OS | Containers share host kernel |
| Size | Usually large (GBs) | Usually smaller (MBs to low GBs) |
| Startup time | Slower (seconds to minutes) | Fast (milliseconds to seconds) |
| Density | Fewer workloads per host | More workloads per host |
| Performance overhead | Higher | Lower |
| Typical use | Strong isolation, mixed OS workloads | App packaging, microservices, CI/CD |

Summary:
- Use **VMs** when you need full OS isolation or different kernels.
- Use **Docker** for lightweight, reproducible app deployment.

---

## 3) Docker Architecture: What Gets Installed?

### Core Concepts
- **Docker Client (`docker`)**: CLI used by users.
- **Docker Daemon (`dockerd`)**: Background service managing images, containers, networks, and volumes.
- **Docker API**: Interface between client and daemon.
- **Container Runtime**: Usually `containerd` + `runc`, which actually runs containers.
- **Registry**: Remote image store (for example, Docker Hub).

### On Linux (typical package install)
You usually get:
- `docker-ce` (Engine / daemon)
- `docker-ce-cli` (CLI)
- `containerd.io`
- `docker-buildx-plugin` (advanced builds)
- `docker-compose-plugin` (`docker compose`)

### On Windows/macOS (Docker Desktop)
Docker Desktop installs:
- Docker CLI + Compose + Buildx
- Docker Engine running inside a lightweight Linux VM
- Optional Kubernetes integration
- GUI + extensions + credential helpers

Important: containers are Linux-native. On Windows/macOS, Docker Desktop provides the Linux environment needed to run them.

---

## 4) Dockerfile Deep Dive (Line-by-Line)

Example `Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1.7
FROM node:22-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

What each line does:
- `# syntax=...`: selects Dockerfile frontend version (enables newer build features).
- `FROM node:22-alpine AS deps`: starts stage `deps` from lightweight Node base image.
- `WORKDIR /app`: sets working directory inside image.
- `COPY package*.json ./`: copies dependency manifests first (improves cache reuse).
- `RUN npm ci --omit=dev`: installs production dependencies only.

- `FROM node:22-alpine AS build`: starts separate build stage.
- `WORKDIR /app`: sets working dir again for this stage.
- `COPY package*.json ./`: copy manifests into build stage.
- `RUN npm ci`: install full dependencies (including dev deps for build).
- `COPY . .`: copy application source.
- `RUN npm run build`: compile/transpile app (for example TypeScript to `dist/`).

- `FROM node:22-alpine AS runtime`: final minimal runtime stage.
- `ENV NODE_ENV=production`: sets runtime environment variable.
- `WORKDIR /app`: final stage working dir.
- `COPY --from=deps ...`: copy prod dependencies from `deps` stage.
- `COPY --from=build ...`: copy built artifacts from `build` stage.
- `USER node`: run container as non-root user for better security.
- `EXPOSE 3000`: documents listening port.
- `CMD ["node", "dist/server.js"]`: default process launched when container starts.

Why this pattern is good:
- Smaller final image
- Faster rebuilds through layer caching
- Better security and clearer separation of build/runtime concerns

---

## 5) Key Docker Commands

### Images
- `docker build -t myapp:1.0 .` -> build image from Dockerfile
- `docker images` -> list local images
- `docker rmi myapp:1.0` -> remove image

### Containers
- `docker run -d --name myapp -p 8080:3000 myapp:1.0` -> run in background
- `docker ps` -> list running containers
- `docker ps -a` -> list all containers
- `docker stop myapp` / `docker start myapp`
- `docker rm myapp` -> remove container

### Observability and Debugging
- `docker logs -f myapp` -> stream logs
- `docker exec -it myapp sh` -> open shell inside container
- `docker inspect myapp` -> low-level metadata
- `docker stats` -> live CPU/memory/network usage

### Cleanup
- `docker system df` -> disk usage
- `docker system prune` -> remove unused resources (use carefully)

---

## 6) Docker Networking

Docker provides virtual networking so containers can communicate safely.

Common network drivers:
- `bridge` (default): containers on same host communicate via private network.
- `host`: container shares host network stack (Linux-focused).
- `none`: no network.
- `overlay`: multi-host networking (used in orchestration).

Useful commands:
- `docker network ls`
- `docker network create app-net`
- `docker run --network app-net ...`
- `docker network inspect app-net`

Port publishing:
- `-p hostPort:containerPort` (example `-p 8080:3000`)
- This exposes a container service to the host/external clients.

DNS/service discovery:
- Containers on the same user-defined network can resolve each other by container/service name.

---

## 7) Volumes and Persistence

Containers are ephemeral. If a container is removed, writable-layer data is lost unless stored externally.

Storage options:
- **Named volumes**: managed by Docker; best default for persistent app data.
- **Bind mounts**: map host path into container; useful for local development.
- **tmpfs mounts**: in-memory only; fast and non-persistent.

Examples:
- Named volume: `docker run -v pgdata:/var/lib/postgresql/data postgres`
- Bind mount: `docker run -v ${PWD}:/app node:22-alpine`

Volume commands:
- `docker volume ls`
- `docker volume inspect pgdata`
- `docker volume rm pgdata`

Rule of thumb:
- Database/data -> named volumes
- Source code live edit -> bind mounts

---

## 8) Docker Compose

Compose defines multi-container apps in one `compose.yaml` file.

Example:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - appnet

  api:
    build: .
    depends_on:
      - db
    environment:
      DB_HOST: db
      DB_PORT: "5432"
    ports:
      - "8080:3000"
    networks:
      - appnet

volumes:
  pgdata:

networks:
  appnet:
```

Key Compose commands:
- `docker compose up -d` -> start app stack
- `docker compose ps` -> list services
- `docker compose logs -f api` -> stream service logs
- `docker compose down` -> stop/remove stack
- `docker compose down -v` -> also remove volumes

Compose benefits:
- One file for app topology
- Reproducible local/dev/test environments
- Easy startup for dependent services (DB, cache, queue, API)

---

## 9) Practical Best Practices

- Keep images small (multi-stage builds, slim/alpine bases where appropriate).
- Use `.dockerignore` to avoid sending unnecessary files to build context.
- Pin image tags for reproducibility (avoid floating `latest` in production).
- Run as non-root user when possible.
- Separate config from image using env vars/secrets.
- Treat containers as disposable; persist only required data in volumes or external services.

