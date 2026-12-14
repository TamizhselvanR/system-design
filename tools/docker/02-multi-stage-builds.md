# Multi-Stage Builds

> ← Back to [Docker cheat sheet](../docker.md)

## TL;DR

- A **multi-stage build** uses a heavy *builder* stage (compilers, dev tools) and copies only the output into a tiny *runner* stage.
- `COPY --from=builder` bridges the stages; everything else in the builder is thrown away.
- Result: smaller images (e.g. ~1 GB Node builder → ~25 MB nginx runner), faster deploys and a smaller attack surface.
- Example: React/TypeScript build → static files served by nginx.

**Contents**

- [The Technical Reality of Multi-Stage Builds](#the-technical-reality-of-multi-stage-builds)
- [1. Stage 1: Creating the "Ghost" Snapshot](#1-stage-1-creating-the-ghost-snapshot)
- [2. Stage 2: The Blank Slate](#2-stage-2-the-blank-slate)
- [3. The Magic of `COPY --from`](#3-the-magic-of-copy---from)
- [4. Where Does the First OS Go?](#4-where-does-the-first-os-go)
- [🌐 The Scenario: A React / TypeScript Frontend Application](#-the-scenario-a-react--typescript-frontend-application)
- [📝 What a "Heavy Builder / Tiny Runner" Dockerfile Looks Like](#-what-a-heavy-builder--tiny-runner-dockerfile-looks-like)
- [💡 Why this is a game-changer](#-why-this-is-a-game-changer)

---

## The Technical Reality of Multi-Stage Builds

To ace the interview, you need to explain what the Docker Engine is actually doing on your computer's hard drive during a build. Here is the exact technical step-by-step of where that first operating system goes.

## 1. Stage 1: Creating the "Ghost" Snapshot

- When Docker reads your first `FROM ... AS builder`, it downloads that lightweight Linux OS from the internet and saves it to your computer's local Docker cache.
- It then spins up a hidden, temporary container using that OS.
- Every `RUN` command (like `apt-get gcc` or `poetry install`) modifies the file system of that temporary container.
- When Stage 1 finishes, Docker takes a frozen "snapshot" of that container's hard drive. It saves this snapshot locally on your build machine (your laptop or CI/CD server).

## 2. Stage 2: The Blank Slate

- When Docker reads your second `FROM ... AS runner`, it completely pauses Stage 1.
- It downloads a **brand new, empty copy** of the Linux OS and creates a second, entirely separate hidden container.
- At this exact moment, you technically have two different OS file systems sitting on your build machine's hard drive.

## 3. The Magic of `COPY --from`

- When Docker hits the command `COPY --from=builder /project/.venv /project/.venv`, it acts as a bridge between the two snapshots.
- It reaches into the frozen Stage 1 snapshot, grabs the specific `.venv` folder, and pastes it into the live Stage 2 container.
- **Nothing else is moved.** The heavy `gcc` compilers, the downloaded `apt-get` cache, and the temporary build files stay trapped in the Stage 1 snapshot.

## 4. Where Does the First OS Go?

- **It gets abandoned on the build machine.**
- When the build finishes, Docker packages *only* the layers from Stage 2 into the final image tag (e.g., `my-app:latest`).
- When you run `docker push` to send your application to AWS or a production server, the Stage 1 OS is completely ignored. It never leaves your build machine.
- Stage 1 remains locally in your computer's Docker storage as an "intermediate" or "dangling" cache layer. It just sits there to make your next build faster, until you eventually delete it using the `docker image prune` command to free up space.

Here is the real-world situation where you desperately need a **heavy, massive builder** paired with a **tiny, lightweight runner**, completely separate from your Python example:

## 🌐 The Scenario: A React / TypeScript Frontend Application

Imagine you are building a modern web frontend using React and TypeScript.

### 1. Why the Builder is "Heavy" (Massive)

To compile your React app, you need a giant environment. You use a full **Node.js** image (`node:20`, which is hundreds of megabytes). Inside this builder:

- It downloads thousands of 3rd-party packages into a massive `node_modules` folder.
- It runs heavy compilers like TypeScript (`tsc`) and Webpack or Vite.
- It needs build tools, memory, and caching mechanisms.
- *Total size of the builder environment:* **800 MB to 1.5 GB**.

### 2. Why the Runner is "Small" (Microscopic)

Once the build script finishes running, your React code is compiled down into a few simple, static files: plain HTML, CSS, and minified JavaScript (`.html`, `.css`, `.js`).

- Your production server **does not need Node.js, npm, or any compilers anymore**. A browser cannot run Node; it only reads static files.
- Therefore, your runner stage throws away the entire 1 GB Node ecosystem and uses a micro-sized web server like **`nginx:alpine`** (which weighs less than **25 MB**) and copies *only* the final static files.

## 📝 What a "Heavy Builder / Tiny Runner" Dockerfile Looks Like

*(This is a separate example demonstrating the concept—your original Python Dockerfile remains completely untouched!)*

```docker
# =====================================================================================
# STAGE 1: THE MASSIVE BUILDER (Node.js + Compilers + 1GB of node_modules)
# =====================================================================================
FROM node:20-bookworm AS builder

WORKDIR /app

# Copy package lists and install heavy dependencies
COPY package.json package-lock.json ./
RUN npm ci

# Copy source code and build the production bundle
COPY . .
RUN npm run build
# (This outputs a tiny folder called '/app/dist' containing just HTML/JS)

# =====================================================================================
# STAGE 2: THE TINY RUNNER (Micro-sized Nginx Web Server - ~25MB total)
# =====================================================================================
FROM nginx:alpine-slim AS runner

# We copy ONLY the lightweight compiled output from the massive builder
COPY --from=builder /app/dist /usr/share/nginx/html

# Expose port 80 and serve the files
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## 💡 Why this is a game-changer

If you shipped the builder image straight to production, your container would weigh over a gigabyte, take forever to deploy, and expose your app to thousands of security vulnerabilities hidden inside unused Node.js development tools. By using a multi-stage build, you get all the heavy tools you need to build the app, but deliver a **lightning-fast, hyper-secure, featherweight container** to production.
