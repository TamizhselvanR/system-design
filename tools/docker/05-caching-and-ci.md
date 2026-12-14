# Layer Caching, Jenkins & CI

> ← Back to [Docker cheat sheet](../docker.md)

## TL;DR

- Docker caches by layer, **never expires by time**: a changed line invalidates it and **every line after it** (the domino effect).
- So copy dependency manifests first and **source code last**.
- CI runners (e.g. Jenkins agents) don't share a local disk, so push the cache to a **registry** (`:cache` tag) and pull it with `--cache-from`; GitHub Actions can use `type=gha`.
- Two-tag strategy: push the versioned image tag and the `:cache` tag.
- Trivia: `COPY` vs `ADD`, `.dockerignore`, pass secrets as build args from CI secrets, never hard-code them.

**Contents**

- [1. Docker Cache Does Not Expire by Time](#1-docker-cache-does-not-expire-by-time)
- [2. The "Domino Effect" (How Docker detects changes)](#2-the-domino-effect-how-docker-detects-changes)
- [3. The `pyproject.toml` Scenario](#3-the-pyprojecttoml-scenario)
- [This is why we copy the Source Code LAST!](#this-is-why-we-copy-the-source-code-last)
- [Where the Docker Cache Actually Lives (Jenkins Edition)](#where-the-docker-cache-actually-lives-jenkins-edition)
- [The Jenkins "Gotcha" (The Cache Problem)](#the-jenkins-gotcha-the-cache-problem)
- [The Solution: Remote Caching (Registry Cache)](#the-solution-remote-caching-registry-cache)
- [The Magic of Docker Caching: How the `:cache` Tag Actually Works](#the-magic-of-docker-caching-how-the-cache-tag-actually-works)
- [The "Fingerprint" Checker](#the-fingerprint-checker)
- [The Two-Tag Strategy](#the-two-tag-strategy)
- [The Master Jenkinsfile (Zero-Knowledge Edition)](#the-master-jenkinsfile-zero-knowledge-edition)
- [4. Advanced Interview Trivia & Quick Hits](#4-advanced-interview-trivia--quick-hits)
- [Where does `PRIVATE_PKG_TOKEN` actually come from?](#where-does-private_pkg_token-actually-come-from)
- [2. When building in a CI/CD Pipeline (e.g., GitHub Actions)](#2-when-building-in-a-cicd-pipeline-eg-github-actions)
- [3. Why do it this way? (Interview Answer)](#3-why-do-it-this-way-interview-answer)

---

## 1. Docker Cache Does Not Expire by Time

Unlike a web browser that clears its cache after 30 days, Docker's cache **never expires based on time**. It stays on your hard drive forever until you manually delete it.

Instead, the cache "expires" (invalidates) based on **changes**.

## 2. The "Domino Effect" (How Docker detects changes)

Docker builds your file line-by-line from top to bottom. Every single line creates a saved "layer." Docker plays a game of dominos:

- If a line hasn't changed, it instantly uses the saved cache.
- But the moment Docker spots a change on a line, it **throws away the cache for that line AND every single line below it**. The dominos fall, and everything from that point onward must be built completely fresh.

## 3. The `pyproject.toml` Scenario

Let's look at the two crucial lines in your Dockerfile:

```docker
# Line A: Copy the ingredient list
COPY ./pyproject.toml ./poetry.lock /project/

# Line B: Install the ingredients
RUN poetry install --no-root
```

**Scenario 1: You change nothing.**

When you run the build, Docker looks at your `pyproject.toml` file on your laptop and checks its "digital fingerprint." It says, *"The fingerprint is identical to yesterday. I will use the cached Line A, and since Line A didn't change, I will use the cached Line B."* The build takes 1 second.

**Scenario 2: You add a new package (e.g., `requests`) to `pyproject.toml`.**

1. Docker reaches **Line A**. It checks the digital fingerprint of `pyproject.toml` on your laptop.
2. It realizes, *"Wait, the text inside this file changed! The fingerprint is different!"*
3. Because the file changed, Docker **busts the cache for Line A** and copies the new file over fresh.
4. **The Domino Effect triggers:** Because Line A was built fresh, Docker says, *"I must throw away the cache for Line B and run it fresh, too!"*
5. Docker runs `poetry install` from scratch, reads the newly copied file, and your new `requests` package gets successfully installed.

## This is why we copy the Source Code LAST!

Now you understand why we do this:

```docker
COPY ./pyproject.toml /project/
RUN poetry install

# WE DO THIS LAST:
COPY ./app /project/app
```

If we copied our whole application code (`COPY ./app`) *before* the `poetry install`, what would happen? Every time you fixed a simple typo in your Python code, Docker would see a file changed, the dominos would fall, and it would force `poetry install` to re-download hundreds of megabytes of libraries every single time you tested your app!

By putting the `COPY ./pyproject.toml` first, we guarantee that the slow `poetry install` step **only** runs when you actually change your dependencies.

## Where the Docker Cache Actually Lives (Jenkins Edition)

When you run a Docker build, the cache isn't floating in the cloud. It is saved directly onto the physical hard drive of the **exact machine** that ran the `docker build` command.

If your Jenkins server is running on a Linux machine, Docker usually stores this cache deep in a hidden system folder, typically here:

- `/var/lib/docker/buildkit/` (if using modern Docker BuildKit)
- `/var/lib/docker/overlay2/` (if using the older Docker builder)

However, because you are using **Jenkins**, you have just walked into one of the most famous traps in DevOps! Here is why Jenkins and Docker cache often fight each other.

## The Jenkins "Gotcha" (The Cache Problem)

In a professional Jenkins setup, Jenkins usually doesn't run jobs on one single master computer. It uses a pool of "Worker Nodes" (also called Agents or Slaves) to run jobs.

This creates two massive problems for your cache:

**1. The "Wrong Computer" Problem (Multiple Agents):**

- On Monday, Jenkins gives your build to **Worker Node A**. It downloads all the Python packages and saves the cache to Worker Node A's hard drive.
- On Tuesday, you change one line of code. Jenkins gives the job to **Worker Node B**.
- Because Worker Node B has a completely different hard drive, it cannot see Worker A's cache! Worker Node B has to download everything from scratch.

**2. The "Amnesia" Problem (Ephemeral/Cloud Nodes):**

- Many modern Jenkins setups use Kubernetes or AWS to spin up a brand new, blank-slate computer *just* for your build, and then permanently delete that computer the second the build finishes.
- When the computer is deleted, the `/var/lib/docker` folder is destroyed. The cache dies with it. Every single build starts with zero cache.

## The Solution: Remote Caching (Registry Cache)

To fix this in Jenkins, you have to tell Docker to stop saving the cache to the local hard drive, and instead push the cache up to a central cloud storage location (like AWS ECR, Docker Hub, or Artifactory) alongside your final image.

This is done using the `--cache-from` and `--cache-to` commands.

Here is exactly what happens:

1. Jenkins spins up a blank Worker Node.
2. The Worker Node asks the central cloud storage: *"Hey, do you have any saved cache for this app?"* (`-cache-from`)
3. It downloads the cache, builds the new dominos that changed, and builds the app in seconds.
4. When it finishes, the Worker Node uploads the newly updated cache back to the cloud storage (`-cache-to`) so the next Worker Node can use it tomorrow.

```txt
# This safely deletes all dangling caches, old abandoned networks, and unused containers
docker system prune -a --volumes
```

Since you are using Jenkins, would you like me to show you the exact syntax for how to write the `--cache-from` command inside a `Jenkinsfile` pipeline?

## The Magic of Docker Caching: How the `:cache` Tag Actually Works

To understand why the old cache doesn't "ruin" your new code, you have to look at how Docker builds an image. Docker doesn't view your app as one giant block; it views it as a stack of pancakes (called **layers**).

Every command in your Dockerfile (`RUN`, `COPY`) cooks a new pancake and stacks it on top.

## The "Fingerprint" Checker

When you run `docker pull my-app:cache`, you are downloading yesterday's stack of pancakes.

When Docker starts building today's code, it acts like a security guard checking fingerprints:

1. **The Exact Match:** Docker looks at your `pyproject.toml` on your laptop. It generates a digital fingerprint (a hash). It checks yesterday's `:cache` stack and says, *"Ah, the ingredient list fingerprint is identical to yesterday! Instead of wasting 10 minutes downloading packages, I will just steal this layer from the cache."*
2. **The Mismatch:** Docker moves down your file and hits `COPY ./app /project/app`. It checks the fingerprint of your `main.py` code. Because you typed new code today, the fingerprint changed!
3. **The Domino Effect:** Docker says, *"Wait! The fingerprint changed! I cannot use the cache for this layer."* It immediately throws away the rest of the cache and builds your new Python code from scratch.

Because we put the slow dependency installation at the *top* of the Dockerfile, and the fast, frequently-changing source code at the *bottom*, the cache perfectly skips the slow parts and only builds exactly what you changed.

## The Two-Tag Strategy

This brings us to why we push **two** different tags at the end of the pipeline:

- **The Cache Tag (`my-app:cache`):** This is the **Shared Toolbox**. We intentionally overwrite this tag every single day. By pushing it at the end of the pipeline, we update the toolbox with today's newest layers so tomorrow's build stays lightning fast.
- **The Release Tag (`my-app:a1b2c3d`):** This is the **Permanent Record**. We use a unique Git SHA (a short ID of your code commit) to name the actual production app. We *never* overwrite this. If the new code breaks the server, you can instantly roll back to yesterday's unique Git SHA.

## The Master Jenkinsfile (Zero-Knowledge Edition)

```groovy
// =====================================================================================
// THE MASTER JENKINSFILE (Docker Caching & CI/CD Strategy - Groovy Format)
// =====================================================================================

pipeline {

    // CONCEPT: 'agent any' tells Jenkins to use any available Worker Node computer.
    agent any

    // CONCEPT: 'environment' defines global variables to keep the code clean and reusable.
    environment {
        // MAGIC TRICK 1: Enable modern Docker BuildKit. Without this, remote caching fails!
        DOCKER_BUILDKIT = '1'

        // Save your AWS ECR registry URL into a variable so we don't have to retype it.
        IMAGE_NAME = '123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app'
    }

    stages {

        // CONCEPT: A 'stage' represents a distinct phase in the Jenkins UI dashboard.
        stage('Build and Push to AWS') {

            steps {

                // CONCEPT: 'script' blocks allow us to write raw shell commands (sh).
                script {

                    // =========================================================
                    // STEP 1: GENERATE THE UNIQUE RELEASE TAG
                    // =========================================================
                    // Ask Git for the unique 7-character ID of the current code change.
                    // We save this string (e.g., 'a1b2c3d') into the 'GIT_SHA' variable.
                    GIT_SHA = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    // =========================================================
                    // STEP 2: PULL YESTERDAY'S CACHE
                    // =========================================================
                    // Pull the shared toolbox.
                    // '|| true' is a safety net: it ensures the pipeline doesn't crash
                    // on the very first run of a project when no cache exists yet.
                    sh 'docker pull ${IMAGE_NAME}:cache || true'

                    // =========================================================
                    // STEP 3: BUILD THE IMAGE (WITH CACHE)
                    // =========================================================
                    // The triple quotes (''') allow us to format a multi-line command.
                    //
                    // EXPLAINING THE FLAGS:
                    // --cache-from : Steal matching layers from the toolbox we just pulled.
                    // BUILDKIT_INLINE_CACHE=1 : Embed new cache metadata inside the image.
                    // -t (Tag 1) : Tag the production release (e.g., my-app:a1b2c3d).
                    // -t (Tag 2) : Tag the exact same image as our new ':cache' toolbox.
                    sh '''
                        docker build \\
                            --cache-from ${IMAGE_NAME}:cache \\
                            --build-arg BUILDKIT_INLINE_CACHE=1 \\
                            --build-arg PRIVATE_PKG_TOKEN=${YOUR_SECRET_TOKEN} \\
                            --build-arg PRIVATE_PKG_BRANCH=develop \\
                            -t ${IMAGE_NAME}:${GIT_SHA} \\
                            -t ${IMAGE_NAME}:cache \\
                            .
                    '''

                    // =========================================================
                    // STEP 4: PUSH EVERYTHING BACK TO AWS
                    // =========================================================

                    // 1. Push the permanent, unique production app for safe rollbacks.
                    sh 'docker push ${IMAGE_NAME}:${GIT_SHA}'

                    // 2. Push the ':cache' tag to overwrite yesterday's toolbox for tomorrow.
                    sh 'docker push ${IMAGE_NAME}:cache'
                }
            }
        }
    }
}
```

## 4. Advanced Interview Trivia & Quick Hits

- **COPY vs ADD:** Both commands move files into the container. However, `ADD` has unpredictable hidden features—it automatically unzips `.tar` files and downloads web URLs. **Best Practice:** Always use `COPY` for predictable, local file transfers, unless you explicitly need to auto-extract a zip file.
- **The `.dockerignore` file:** This is a text file you put next to your Dockerfile. Inside, you write folder names (like `.git/` or `node_modules/`). Docker will refuse to copy these folders. It stops hundreds of megabytes of junk from slowing down your build, and prevents you from accidentally copying local secret passwords into the container.
- **CI Build Caching (GitHub Actions):** When building locally, Docker saves every step (layer) to a cache, so rebuilding takes 2 seconds. But cloud platforms like GitHub Actions use a brand-new, empty server for every run, making builds painfully slow. You fix this in your GitHub Actions YAML file by using `-cache-from` to pull the saved cache from a registry, and `-cache-to` to save it again when finished.

```yaml
# Inside your github-actions.yml file:
  - name: Build and push Docker image
    uses: docker/build-push-action@v5
    with:
      context: .
      push: true
      tags: my-app:latest
      # Pulls previous layers from GitHub's internal cache, slashing build times!
      cache-from: type=gha
      # Saves the newly built layers back to GitHub's internal cache for next time!
      cache-to: type=gha,mode=max
```

## Where does `PRIVATE_PKG_TOKEN` actually come from?

## 2. When building in a CI/CD Pipeline (e.g., GitHub Actions)

In a professional setup, you never type this manually. Instead, the token is saved securely in your repository's settings (like **GitHub Secrets**). When code is pushed, the pipeline automatically grabs the secret and passes it to Docker.

Here is what that looks like in a GitHub Actions YAML file:

```yaml
steps:
  - name: Build and push Docker image
    uses: docker/build-push-action@v5
    with:
      context: .
      push: true
      tags: my-app:latest
      # This is where the CI/CD pipeline hands the secret token to Docker!
      build-args: |
        PRIVATE_PKG_TOKEN=${{ secrets.MY_GITHUB_PAT }}
        PRIVATE_PKG_BRANCH=main
```

## 3. Why do it this way? (Interview Answer)

If an interviewer asks, *"Why use ARG for tokens instead of just hardcoding the token directly into the Dockerfile?"*

**Your Answer:** "If I hardcode the token directly into the Dockerfile, anyone who looks at the code on GitHub can steal my token and access our company's private repositories. By using `ARG`, the token is injected dynamically at build-time and never permanently saved in the source code."

## Related

- [GitHub Actions](../github-actions.md)
- [Docker command cheat sheet](../docker-cheatsheet.md)
