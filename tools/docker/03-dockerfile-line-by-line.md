# Master Dockerfile

> ← Back to [Docker cheat sheet](../docker.md)

## TL;DR

- Annotated multi-stage **Python/Poetry** Dockerfile, with a builder stage and a runner stage.
- Dependency files (`pyproject.toml`, `poetry.lock`) are copied and installed **before** the source so the cache survives code changes.
- `ARG` passes a build-time secret token (e.g. to download private company code); `ENV` sets runtime variables.
- Production touches: non-root `USER`, `HEALTHCHECK`, `EXPOSE`, `ENTRYPOINT` / `CMD`.

---

## 2. The Master Dockerfile (Line-by-Line Zero Knowledge Edition)

```docker
# =====================================================================================
# STAGE 1: THE BUILDER (The "Messy Kitchen")
# =====================================================================================

# 'FROM' is the starting point. Instead of building an operating system from scratch, we
# download a pre-made, miniature Linux computer that has Python 3.11 installed.
# We name this specific computer 'builder' so we can reference it later.
FROM 123456789012.dkr.ecr.us-east-1.amazonaws.com/python:3.11-slim AS builder

# 'RUN' types commands into this miniature computer's terminal. 'apt-get' is the Linux App Store.
# We are updating the store and installing heavy tools (gcc, git, wget) needed ONLY to build things.
RUN apt-get update -y && apt-get install -y gcc git build-essential wget

# 'WORKDIR' creates a brand new folder called '/project' inside the container.
# After creating it, Docker automatically steps inside. All future commands happen here.
WORKDIR /project

# 'ENV' creates permanent sticky notes in the computer's memory.
# These tell the 'Poetry' tool to run automatically without asking us "Are you sure?"
ENV POETRY_NO_INTERACTION=1 POETRY_VIRTUALENVS_IN_PROJECT=1

# 'pip' is the App Store for Python. We install 'poetry' and 'virtualenv' to manage our code libraries.
RUN pip install poetry==1.8.5 virtualenv==20.36.1

# 'COPY' strictly moves local files from your laptop to the container.
# We copy the "ingredient lists" that tell Python which 3rd-party libraries our app needs.
COPY ./pyproject.toml ./poetry.lock /project/

# 'ARG' creates temporary secret variables that ONLY exist while this container is being built.
# PRIVATE_PKG_TOKEN is your secret password to download your company's private code.
ARG PRIVATE_PKG_TOKEN

#docker build --build-arg PRIVATE_PKG_TOKEN=your_actual_secret_token_here -t my-app .

# PRIVATE_PKG_BRANCH is a variable telling Docker which branch of that code to use (like 'develop' or 'main').
ARG PRIVATE_PKG_BRANCH

# 'ENV' takes those temporary 'ARG' secrets and saves them permanently so upcoming commands can use them.
ENV PRIVATE_PKG_TOKEN ${PRIVATE_PKG_TOKEN}

# We save the stage variable permanently as well.
ENV PRIVATE_PKG_BRANCH ${PRIVATE_PKG_BRANCH}

# 'sed' is a find-and-replace tool. We open our ingredient list (pyproject.toml), find the word 'develop',
# and replace it with our PRIVATE_PKG_BRANCH variable so it downloads the exact right version of private code.
RUN sed -i 's|develop|'"$PRIVATE_PKG_BRANCH"'|g' ./pyproject.toml

# 'poetry install' reads the ingredient list and downloads all the required 3rd-party Python code.
# '--no-root' tells it: "Only install the 3rd-party libraries for now, do NOT install our actual app yet."
RUN poetry install --no-root

# =====================================================================================
# STAGE 2: THE RUNNER (The "Clean Dining Room" - Final Production Image)
# =====================================================================================

# We use 'FROM' a second time to start completely fresh with a brand new, clean miniature computer.
FROM 123456789012.dkr.ecr.us-east-1.amazonaws.com/python:3.11-slim AS runner

# We create the workspace folder in this new clean computer and step inside it.
WORKDIR /project

# We update the App Store again, but ONLY install the bare minimum tools to run the app (libpq-dev for database, curl for healthchecks).
# We DO NOT install heavy tools like git. 'apt-get clean' deletes leftover installer junk.
RUN apt-get update -y && apt-get install -y libpq-dev openssl curl && apt-get clean

# SECURITY CONCEPT: Docker runs as 'root' (admin) by default. This is dangerous!
# 'useradd -m appuser' creates a restricted, normal user named 'appuser' with no admin privileges.
RUN useradd -m appuser

# THIS IS THE MAGIC OF MULTI-STAGE!
# We reach back into the messy 'builder' computer and grab ONLY the perfectly built '.venv' folder
# (which holds our downloaded libraries). We drop it into our clean computer.
# '--chown=appuser:appuser' legally transfers ownership of these files to our restricted user so they can read them.
COPY --from=builder --chown=appuser:appuser /project/.venv /project/.venv

# We update the internal system map (PATH) so the computer knows exactly where to look for Python commands.
# We also set PYTHONPATH so it knows where our application code lives.
ENV PATH="/project/.venv/bin:$PATH" PYTHONPATH=/project/app

# We copy our actual application source code from our laptop into the clean computer.
# Again, '--chown=appuser:appuser' makes sure our restricted user is allowed to access it.
COPY --chown=appuser:appuser ./app /project/app

# We copy the startup script that contains the instructions to boot up the app.
COPY --chown=appuser:appuser ./start.sh /start.sh

# 'chmod +x' changes the permissions of the text file so the computer knows it is a runnable program.
RUN chmod +x /start.sh

# 'USER' switches our computer from the dangerous Admin mode into our safe, restricted user mode.
# Everything that happens after this line is securely locked out of admin controls.
USER appuser

# 'EXPOSE' opens a specific door (Port 3001) so outside internet traffic can talk to the app inside.
EXPOSE 3001

# 'HEALTHCHECK' tells Docker to ping our app every 30 seconds using 'curl'.
# If the app freezes, the curl fails, and Docker automatically restarts the container to heal it.
HEALTHCHECK --interval=30s --timeout=5s --retries=3 CMD curl -f http://localhost:3001/ || exit 1

# 'ENTRYPOINT' is the strict, unchangeable command that runs the app.
ENTRYPOINT ["/start.sh"]

# 'CMD' provides default arguments that get passed into the ENTRYPOINT.
# Users can easily override CMD if they want to change the port or workers.
CMD ["--port", "3001", "--workers", "4"]

```

```docker
ENTRYPOINT ["/start.sh"]
CMD ["--port", "3001"]
```

**Scenario 1: You type nothing**

```bash
docker run my-app
```

- **What runs:** `/start.sh --port 3001` (Docker uses your default `CMD`).

**Scenario 2: You type something after `my-app`**

```bash
docker run my-app --port 9000 --workers 10
```

- **What runs:** `/start.sh --port 9000 --workers 10`
- *Why?* The `-port 3001` was completely deleted. The `ENTRYPOINT` (`/start.sh`) stayed perfectly safe, and your new arguments were glued to the end of it.
