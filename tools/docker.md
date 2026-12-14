# 🐳 Docker Fundamentals & Multi-Stage Builds Cheat Sheet

Reference: [Top 50+ Docker Interview Questions (GeeksforGeeks)](https://www.geeksforgeeks.org/devops/docker-interview-questions/)

| Part | What's inside |
| :--- | :--- |
| [Docker Concepts & Vocabulary](docker/01-concepts-and-vocabulary.md) | What is Docker, shipping-container analogy, key terms |
| [Multi-Stage Builds](docker/02-multi-stage-builds.md) | Builder vs runner, COPY --from, example Dockerfile |
| [Master Dockerfile](docker/03-dockerfile-line-by-line.md) | Line-by-line Dockerfile (Python) |
| [Docker Compose](docker/04-docker-compose.md) | Line-by-line compose file |
| [Layer Caching, Jenkins & CI](docker/05-caching-and-ci.md) | Layer cache, registry cache, Jenkinsfile, secrets, interview trivia |

## Topic finder

**[Docker Concepts & Vocabulary](docker/01-concepts-and-vocabulary.md)**

- What is Docker? (Zero-Knowledge Analogy)
- Key Docker Vocabulary Explained Simply

**[Multi-Stage Builds](docker/02-multi-stage-builds.md)**

- The Technical Reality of Multi-Stage Builds
- 1. Stage 1: Creating the "Ghost" Snapshot
- 2. Stage 2: The Blank Slate
- 3. The Magic of `COPY --from`
- 4. Where Does the First OS Go?
- 🌐 The Scenario: A React / TypeScript Frontend Application
- 📝 What a "Heavy Builder / Tiny Runner" Dockerfile Looks Like
- 💡 Why this is a game-changer

**[Master Dockerfile](docker/03-dockerfile-line-by-line.md)**

- 2. The Master Dockerfile (Line-by-Line Zero Knowledge Edition)

**[Docker Compose](docker/04-docker-compose.md)**

- 3. Docker Compose (Line-by-Line Zero Knowledge Edition)

**[Layer Caching, Jenkins & CI](docker/05-caching-and-ci.md)**

- 1. Docker Cache Does Not Expire by Time
- 2. The "Domino Effect" (How Docker detects changes)
- 3. The `pyproject.toml` Scenario
- This is why we copy the Source Code LAST!
- Where the Docker Cache Actually Lives (Jenkins Edition)
- The Jenkins "Gotcha" (The Cache Problem)
- The Solution: Remote Caching (Registry Cache)
- The Magic of Docker Caching: How the `:cache` Tag Actually Works
- The "Fingerprint" Checker
- The Two-Tag Strategy
- The Master Jenkinsfile (Zero-Knowledge Edition)
- 4. Advanced Interview Trivia & Quick Hits
- Where does `PRIVATE_PKG_TOKEN` actually come from?
- 2. When building in a CI/CD Pipeline (e.g., GitHub Actions)
- 3. Why do it this way? (Interview Answer)
