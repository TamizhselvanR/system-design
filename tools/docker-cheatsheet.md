# 🐳 Docker Command Cheat Sheet

## TL;DR

| Task | Command |
| --- | --- |
| Build | `docker build -t app:1.0 .` |
| Run (detached, port, env) | `docker run -d --name app -p 8080:80 -e KEY=val app:1.0` |
| Logs (follow) | `docker logs -f --tail 100 app` |
| Shell in | `docker exec -it app sh` |
| Stop + remove | `docker rm -f app` |
| Compose up / down | `docker compose up -d --build` / `docker compose down` |
| Clean unused | `docker system prune` (add `-a --volumes` with care) |

Explanations live in the long-form guide: [docker.md](docker.md) and its parts in [docker/](docker/).

## Contents
1. [Images](#1-images)
2. [Containers](#2-containers)
3. [Volumes](#3-volumes)
4. [Networks](#4-networks)
5. [Production Dockerfile](#5-production-dockerfile-template)
6. [docker-compose template](#6-docker-compose-template)
7. [Debugging](#7-debugging)
8. [Gotchas](#8-top-gotchas)
9. [Interview Gotchas](#interview-gotchas)
10. [Related](#related)

## 1. Images

| Command | Purpose |
| --- | --- |
| `docker build -t name:tag .` | Build from `./Dockerfile` |
| `docker build -f path/Dockerfile -t name:tag ctx/` | Custom Dockerfile / context |
| `docker build --no-cache -t name:tag .` | Ignore layer cache |
| `docker build --target build -t name:dev .` | Build a specific stage |
| `docker build --build-arg VER=1 .` | Pass a build arg |
| `docker buildx build --platform linux/amd64,linux/arm64 -t name:tag --push .` | Multi-arch build and push |
| `docker images` / `docker image ls` | List images |
| `docker pull name:tag` / `docker push name:tag` | Registry transfer |
| `docker tag src:tag repo/name:tag` | Add a tag |
| `docker rmi name:tag` | Remove image |
| `docker image prune` / `-a` | Remove dangling / all unused images |
| `docker history name:tag` | Show layers and sizes |
| `docker save -o img.tar name:tag` / `docker load -i img.tar` | Export / import image |
| `docker login registry.example.com` | Authenticate |

## 2. Containers

| Command | Purpose |
| --- | --- |
| `docker run -d --name c -p 8080:80 img` | Detached, publish host:container port |
| `docker run -it --rm img sh` | Interactive throwaway container |
| `docker run -e K=V --env-file .env img` | Environment variables |
| `docker run -v data:/var/lib/x img` | Named volume |
| `docker run -v "$PWD":/app img` | Bind mount (dev) |
| `docker run --network mynet img` | Attach to a network |
| `docker run --restart unless-stopped img` | Restart policy (`no`, `on-failure[:n]`, `always`, `unless-stopped`) |
| `docker run --memory 512m --cpus 1.5 img` | Resource limits |
| `docker run --read-only --user 1000:1000 --cap-drop ALL img` | Hardening |
| `docker ps` / `docker ps -a` | Running / all containers |
| `docker start` / `stop` / `restart` / `pause` / `unpause` `c` | Lifecycle (`stop` sends SIGTERM, then SIGKILL after 10 s) |
| `docker kill c` | SIGKILL immediately |
| `docker rm c` / `docker rm -f c` | Remove (force kills running) |
| `docker cp c:/path ./local` | Copy files out / in |
| `docker rename old new` | Rename |
| `docker wait c` | Block until exit, print code |
| `docker update --memory 1g c` | Change limits on a running container |

## 3. Volumes

| Command | Purpose |
| --- | --- |
| `docker volume create data` | Create named volume |
| `docker volume ls` | List |
| `docker volume inspect data` | Mountpoint and metadata |
| `docker volume rm data` | Remove |
| `docker volume prune` | Remove volumes not used by any container |

| Type | Syntax | Use |
| --- | --- | --- |
| Named volume | `-v data:/path` | Persistent app data (DB), managed by Docker |
| Bind mount | `-v /host/path:/path[:ro]` | Dev source code, config |
| tmpfs | `--tmpfs /tmp` | In-memory scratch |

Backup a volume: `docker run --rm -v data:/d -v "$PWD":/b alpine tar czf /b/data.tgz -C /d .`

## 4. Networks

| Command | Purpose |
| --- | --- |
| `docker network create mynet` | User-defined bridge (gives DNS by container name) |
| `docker network ls` / `inspect mynet` | List / details |
| `docker network connect mynet c` / `disconnect` | Attach / detach a container |
| `docker network rm mynet` / `prune` | Remove |
| `--network host` | Share host network stack (Linux only; no port mapping) |
| `--network none` | No networking |

On a user-defined network, containers reach each other by **service/container name** (`postgres:5432`). The default `bridge` has no name resolution. `-p host:container` is only needed for access from outside Docker.

## 5. Production Dockerfile Template

Multi-stage, non-root, healthcheck (Node example; swap the build steps for your stack).

```dockerfile
# syntax=docker/dockerfile:1

# ---------- build stage ----------
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# ---------- runtime stage ----------
FROM node:22-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app
RUN apk add --no-cache tini curl
COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/package.json ./
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD curl -fsS http://localhost:3000/health || exit 1
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "dist/server.js"]
```

Checklist: pin base image tags (or digests), copy dependency manifests before source for layer caching, one process per container, `exec`-form `CMD` so signals reach the app, run as non-root, no secrets in layers.

**`.dockerignore`**

```gitignore
.git
.gitignore
node_modules
dist
npm-debug.log
Dockerfile*
docker-compose*.yml
.env
.env.*
*.md
coverage
.idea
.vscode
```

## 6. docker-compose Template

```yaml
services:
  api:
    build:
      context: .
      target: runtime
    image: myapp/api:dev
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
      REDIS_URL: redis://cache:6379
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:3000/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s
    restart: unless-stopped
    networks: [backend]

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
    networks: [backend]

  cache:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    networks: [backend]

volumes:
  pgdata:
  redisdata:

networks:
  backend:
```

| Compose command | Purpose |
| --- | --- |
| `docker compose up -d --build` | Build and start in background |
| `docker compose down` / `down -v` | Stop and remove (`-v` also deletes volumes!) |
| `docker compose ps` | Service status and health |
| `docker compose logs -f api` | Follow a service's logs |
| `docker compose exec api sh` | Shell into a running service |
| `docker compose run --rm api npm test` | One-off command in a fresh container |
| `docker compose config` | Validate and print the resolved config |
| `docker compose pull` / `build --no-cache` | Update images |
| `docker compose up -d --scale api=3` | Scale a service (no fixed `container_name` or host port) |

`depends_on` conditions: `service_started` (default, only waits for start), `service_healthy` (waits for healthcheck), `service_completed_successfully` (one-shot jobs such as migrations).

## 7. Debugging

| Command | Purpose |
| --- | --- |
| `docker logs -f --tail 200 --since 10m c` | Logs |
| `docker exec -it c sh` | Shell in a running container (`bash` if present) |
| `docker exec c env` | See environment |
| `docker inspect c` | Full JSON config/state |
| `docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}}' c` | Exit code / OOM check |
| `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' c` | Container IP |
| `docker stats` / `docker stats --no-stream` | Live CPU, memory, net, IO |
| `docker top c` | Processes inside |
| `docker port c` | Published ports |
| `docker events` | Daemon event stream |
| `docker diff c` | Files changed in the container FS |
| `docker run --rm -it --network container:c nicolaka/netshoot` | Network debug sidecar sharing netns |
| `docker system df` | Disk usage of images, containers, volumes, cache |
| `docker container prune` | Remove stopped containers |
| `docker builder prune` | Clear build cache |
| `docker system prune -a --volumes` | **Destructive:** removes all unused images, containers, networks, volumes |

Triage flow: `docker ps -a` (did it exit?) → `docker logs` → `docker inspect` (exit code 137 = SIGKILL/OOM, 139 = segfault, 143 = SIGTERM) → `docker exec` / debug container.

## 8. Top Gotchas

- **`localhost` inside a container is the container itself.** Use the service name (Compose) or `host.docker.internal` for the host.
- **Binding to `127.0.0.1` inside the container** makes the port unreachable via `-p`. Listen on `0.0.0.0`.
- **`:latest` is not reproducible.** Pin versions.
- **Layer cache busting:** copying source before installing dependencies reinstalls everything on each change.
- **Secrets in `ENV`/`ARG`/`COPY .env`** are readable in image history. Use runtime env, secrets mounts (`--mount=type=secret`) or a secret manager.
- **Running as root** by default. Add `USER`.
- **Shell-form `CMD`** (`CMD node app.js`) wraps in `sh -c`, so the app doesn't get SIGTERM. Use exec form or `tini`.
- **`depends_on` without `condition: service_healthy`** doesn't wait for the DB to be ready.
- **Data lost on `docker compose down -v`** (and anonymous volumes pile up). Name your volumes.
- **Bind mounts on macOS/Windows are slow;** use named volumes for `node_modules` and DB data.
- **Disk fills up** from images, build cache and logs. Prune, and set the log driver limit: `--log-opt max-size=10m --log-opt max-file=3`.
- **Apple Silicon:** images built on arm64 may not run on amd64 servers. Use `--platform linux/amd64` or buildx multi-arch.
- **`EXPOSE` doesn't publish a port;** it's documentation. `-p` publishes.

## Interview Gotchas

- **"Container vs VM?"** Containers share the host kernel (isolated via namespaces + cgroups); VMs run a full guest OS on a hypervisor. Containers start in ms and are lighter, with weaker isolation.
- **"Image vs container?"** Image is the read-only layered template; container is a running instance with a writable layer on top.
- **"Why multi-stage builds?"** Ship only runtime artifacts: smaller image, smaller attack surface, no build tools or secrets.
- **"`CMD` vs `ENTRYPOINT`?"** ENTRYPOINT is the fixed executable; CMD supplies default args that `docker run` can override.
- **"`COPY` vs `ADD`?"** Prefer `COPY`; `ADD` also fetches URLs and auto-extracts tarballs, which is surprising.
- **"How does data persist?"** Volumes (managed) or bind mounts; the container's writable layer dies with it.
- **"Container keeps restarting?"** `docker logs`, `docker inspect` exit code and OOMKilled, check the healthcheck and restart policy.
- **"How do containers talk to each other?"** User-defined network with DNS by service name; Compose creates one by default.

## Related

- [Docker long-form guide](docker.md)
- [Concepts & vocabulary](docker/01-concepts-and-vocabulary.md)
- [Multi-stage builds](docker/02-multi-stage-builds.md)
- [Dockerfile line by line](docker/03-dockerfile-line-by-line.md)
- [Docker Compose](docker/04-docker-compose.md)
- [Caching & CI](docker/05-caching-and-ci.md)
- [GitHub Actions](github-actions.md)
- [Observability](../fundamentals/observability.md)
