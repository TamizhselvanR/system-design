# Docker Concepts & Vocabulary

> ← Back to [Docker cheat sheet](../docker.md)

## TL;DR

- Docker packages an app **with everything it needs** so it runs the same everywhere, fixing "works on my machine".
- Analogy: a standardized **shipping container** that any ship, truck or port can handle.
- The vocabulary section explains the key terms in plain language.

---

## What is Docker? (Zero-Knowledge Analogy)

### The "It Works on My Machine" Problem

Before Docker, if you wrote a program in Java or Node.js on your laptop and sent it to a colleague or deployed it to a cloud server, it would often crash because:

- The server had a different version of Java installed.
- The server didn't have PostgreSQL configured properly.
- The operating system (Mac vs Windows vs Linux) handled files differently.

### The Shipping Container Analogy 📦

Think of **Docker** like global standardized cargo shipping containers. Before shipping containers existed, transporting apples, cars, and clothes required custom crates and custom hooks. Shipping containers solved this by creating a **standardized, sealed box**.

**Docker does the exact same thing for software:** It packages your code, its dependencies (Java, Node.js, Nginx), its settings, and a lightweight Linux operating system into a single **sealed container**.

Whether you run this container on a Mac, Windows, or Linux cloud server, **it runs 100% identically every single time**.

---

## Key Docker Vocabulary Explained Simply

| Term | Simple Analogy | Technical Meaning |
| --- | --- | --- |
| **Image** | A blueprint or baking recipe | A static, read-only template containing all code, tools, and OS libraries. Created during `docker build` (`RUN` commands execute here). |
| **Container** | The actual baked cake running live | A live running instance of an Image. Created during `docker run` (`CMD`/`ENTRYPOINT` commands execute here). |
| **Dockerfile** | The written step-by-step recipe | A text file containing sequential instructions on how to build a Docker Image. |
| **Docker Compose (`compose.yaml`)** | The Conductor of an orchestra | A tool for defining and running multi-container applications (e.g. Database + Backend + Frontend together). |
| **Volume** | A USB flash drive plugged into the container | A persistent storage folder on your host machine that survives even if the container is deleted. |
| **Network** | Virtual ethernet cables | Isolated virtual networks connecting containers securely without exposing them to the public internet. |
| **Healthcheck** | A doctor checking a heartbeat | Automatic ping checks ensuring a service (like PostgreSQL) is ready before starting dependent services (like Java). |
