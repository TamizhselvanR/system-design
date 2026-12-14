# Docker Compose

> ← Back to [Docker cheat sheet](../docker.md)

## TL;DR

- `docker-compose.yml` boots the whole stack (backend, frontend, database) with one command.
- `build:`, `ports:`, `env_file:`, `volumes:`, `restart:` policies per service.
- `healthcheck:` + `depends_on: condition: service_healthy` makes services start in a safe order.
- Custom `networks:` isolate services; `internal: true` blocks outside access.

---

## 3. Docker Compose (Line-by-Line Zero Knowledge Edition)

**What is it?** A single file (`docker-compose.yml`) used to boot up your entire tech stack (backend, frontend, database) on your local laptop at the exact same time with one command (`docker-compose up`).

1. **`container_name`**: So you can easily find and manage the containers in your terminal.
2. **`env_file`**: To show interviewers you know how to securely load multiple secrets from a `.env` file instead of typing them all out.
3. **`deploy` (Resource Limits)**: To prove you know how to stop a container from eating up all your computer's RAM and crashing the system.

```yaml
# =====================================================================================
# THE MASTER DOCKER COMPOSE FILE (Zero Knowledge Edition)
# =====================================================================================

# CONCEPT: 'name' groups all these containers together under one project name on your computer.
name: sample-app

# CONCEPT: 'services' is the master list of all the individual miniature computers (containers)
# we want Docker to build and turn on at the exact same time.
services:

  # ============================================================================
  # SERVICE 1: POSTGRESQL DATABASE CONTAINER
  # ============================================================================
  database:
    # CONCEPT: 'container_name' gives this computer a custom, readable name so you can
    # easily find it when you type 'docker ps' in your terminal.
    container_name: app-db

    # CONCEPT: 'image' tells Docker not to build this from scratch, but to just download
    # the official, ready-made Postgres database from the internet.
    image: postgres:17.6-alpine3.22

    # CONCEPT: 'env_file' tells Docker to look for a hidden file named '.env' on your laptop
    # and securely load all the passwords inside it into this container.
    env_file:
      - .env

    # CONCEPT: 'environment' sets internal background variables. Here we tell Postgres
    # what to name the database, what the username is, and what the password is.
    # The '${POSTGRES_PASSWORD:?}' syntax means: "Grab this password from the .env file.
    # If it's missing, throw a massive error and stop the build!"
    environment:
      POSTGRES_DB: app_db
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}

    # CONCEPT: 'volumes' creates a permanent tunnel to your actual laptop's hard drive.
    # Because containers delete all their data when they restart, this guarantees
    # your database records survive if the container crashes.
    volumes:
      - postgres-data:/var/lib/postgresql/data

    # CONCEPT: 'healthcheck' is like a doctor. It runs a test ('pg_isready') every 5 seconds
    # to see if the database is actually awake and accepting connections.
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      # If it fails 12 times in a row, Docker declares the database "unhealthy".
      retries: 12
      # Gives the database 5 seconds to boot up before the doctor starts checking.
      start_period: 5s

    # CONCEPT: 'ports' maps a door on your actual laptop to a door on the container.
    # "127.0.0.1:5433:5432" means: "If I go to port 5433 on my laptop, secretly forward
    # me to port 5432 inside the container."
    ports:
      - "127.0.0.1:5433:5432"

    # CONCEPT: 'restart' tells Docker what to do if this computer crashes.
    # 'unless-stopped' means: "Always automatically reboot it, unless I specifically told it to stop."
    restart: unless-stopped

    # CONCEPT: 'networks' plugs this computer into virtual ethernet cables.
    # We are plugging the database into both the 'data' network and 'edge' network.
    networks:
      - data
      - edge

  # ============================================================================
  # SERVICE 2: SPRING BOOT BACKEND CONTAINER
  # ============================================================================
  backend:
    container_name: app-backend

    # CONCEPT: 'build' tells Docker: "Don't download this from the internet.
    # Look inside the './backend' folder on my laptop, find the 'Dockerfile', and build it right now."
    build:
      context: ./backend
      dockerfile: Dockerfile

    env_file:
      - .env

    # CONCEPT: We pass sticky notes to our Java code. Notice the 'SPRING_DATASOURCE_URL'.
    # Instead of an IP address, we just use 'database' (the name of the service above).
    # Docker's internal network magically knows how to connect them!
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://database:5432/app_db
      SPRING_DATASOURCE_USERNAME: app_user
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
      SERVER_SHUTDOWN: graceful
      SPRING_LIFECYCLE_TIMEOUT_PER_SHUTDOWN_PHASE: 20s
      # This allows developers to connect a debugger tool to the running code.
      JAVA_TOOL_OPTIONS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"

    # CONCEPT: 'depends_on' creates a startup order. It tells Docker:
    # "Do NOT turn on the backend until the database doctor says the database is 100% healthy."
    depends_on:
      database:
        condition: service_healthy

    # Opens port 5005 so your laptop can connect the debugging tool to the container.
    ports:
      - "127.0.0.1:5005:5005"

    # CONCEPT: 'expose' opens a door (8080) ONLY to other containers on the same virtual network.
    # Your laptop cannot access this door directly. Only the frontend can!
    expose:
      - "8080"

    # Pings the backend every 10 seconds to make sure it hasn't crashed.
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:8080/actuator/health/readiness"]
      interval: 10s
      timeout: 3s
      retries: 6
      start_period: 30s

    # CONCEPT: 'security_opt' blocks the container from ever trying to upgrade itself to 'root' (admin).
    security_opt:
      - no-new-privileges:true

    # CONCEPT: 'cap_drop' (Capability Drop) strips away all default Linux hacking abilities from the container.
    cap_drop:
      - ALL

    # CONCEPT: 'read_only' locks the container's hard drive so a hacker cannot install viruses on it.
    read_only: true

    # CONCEPT: Because the hard drive is locked, 'tmpfs' creates a tiny, temporary folder in the RAM
    # just in case the app desperately needs to write a temporary file to function.
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m

    # Gives the container 30 seconds to finish its tasks before Docker forcefully kills it.
    stop_grace_period: 30s
    restart: unless-stopped
    networks:
      - edge
      - data

  # ============================================================================
  # SERVICE 3: REACT FRONTEND CONTAINER (NGINX)
  # ============================================================================
  frontend:
    container_name: app-frontend

    # Build the frontend by looking inside the './frontend' folder on the laptop.
    build:
      context: ./frontend
      dockerfile: Dockerfile

    # Wait until the backend doctor says the backend is healthy before booting the frontend.
    depends_on:
      backend:
        condition: service_healthy

    # Maps port 8080 on your laptop directly to the frontend container so you can open it in Chrome.
    ports:
      - "127.0.0.1:8080:8080"

    # Pings the frontend every 10 seconds to make sure the website is loading.
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:8080/healthz"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s

    # CONCEPT: 'deploy' (Resource Limits). This is crucial for interviews!
    # It tells Docker: "Never let this frontend container use more than 50% of 1 CPU core,
    # or more than 256MB of RAM." It prevents one bad app from crashing your entire server.
    deploy:
      resources:
        limits:
          cpus: '0.50'
          memory: 256M

    # Advanced security locks (same as the backend).
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=16m
    restart: unless-stopped

    # CONCEPT: Notice the frontend is ONLY plugged into the 'edge' network, NOT the 'data' network!
    networks:
      - edge

# ============================================================================
# MASTER DEFINITIONS
# ============================================================================

# CONCEPT: We have to officially register any 'volumes' (hard drive tunnels) we mentioned above.
volumes:
  postgres-data:

# CONCEPT: We have to officially register the virtual networks we created.
# 'edge': The public-facing network. The frontend uses this to talk to the backend.
# 'data': The top-secret network. The backend uses this to talk to the database.
# By setting 'internal: true', we cut the database network off from the internet entirely!
networks:
  edge:
  data:
    internal: true
```
