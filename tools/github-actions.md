# ⚙️ GitHub Actions & CI/CD Pipelines Cheat Sheet

## TL;DR

- A workflow YAML is `on:` (triggers like `push`, `pull_request`) → `jobs:` → `runs-on:` → `steps:`.
- `run:` executes shell commands; `uses:` calls a reusable Action.
- Secrets: store in GitHub Secrets and read with `${{ secrets.NAME }}`.
- A **matrix strategy** runs the same job across several versions/environments.
- Jobs run on isolated machines: share files between them with upload/download-artifact.
- Dependency caching (e.g. `cache: pip`) speeds up runs.

## 1. The Master GitHub Actions YAML

```yaml
# The title of the pipeline as it appears in the GitHub dashboard.
name: App CI

# 'on' defines the trigger. When exactly should this pipeline run?
on:
  push:
    branches:
      - main # Runs automatically whenever code is merged or pushed to the 'main' branch.
  pull_request:
    branches:
      - main # Also runs when a developer opens a Pull Request aiming at the 'main' branch.

# 'jobs' are the individual servers that will spin up to do the work.
jobs:
  test: # We named this specific job 'test'.
    # GitHub provisions a brand-new, completely blank Ubuntu Linux server for this job.
    runs-on: ubuntu-latest

    # 'services' allows you to run Docker containers right alongside your code!
    # This is essentially Docker Compose built directly into GitHub Actions.
    services:
      db: # We named our service 'db'.
        # Downloads a PostgreSQL database equipped with pgvector from Docker Hub.
        image: ankane/pgvector:latest
        # Sets the background configuration and passwords for the database container.
        env:
          POSTGRES_USER: app_user
          POSTGRES_PASSWORD: app_password
          POSTGRES_DB: app_test
        # Maps the database port so the Python code on the Ubuntu server can talk to it.
        ports:
          - 5432:5432
        # 'options' acts as the healthcheck. It tells GitHub to wait until the database
        # is fully booted and accepting connections before starting the Python tests.
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    # 'env' sets environment variables available to all the 'steps' below.
    env:
      DATABASE_URL: postgresql://app_user:app_password@localhost:5432/app_test
      # CRITICAL FIX: Never hardcode an API key! We use GitHub Secrets to inject it safely.
      GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
      EMBEDDING_MODEL: gemini-embedding-001
      GENERATION_MODEL: gemini-flash-latest

    # 'steps' are the sequential commands executed on the Ubuntu server.
    steps:
      # 'uses' tells GitHub to run a pre-written community plugin instead of a raw command.
      # This official plugin securely downloads your repository's code onto the blank server.
      - name: Checkout Code
        uses: actions/checkout@v4

      # This official plugin installs the exact version of Python you need.
      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          # MAGIC TRICK: This automatically saves your downloaded packages. If you run
          # the pipeline again tomorrow, it pulls from the cache instead of the internet!
          cache: "pip"

      # 'run' executes raw Linux terminal commands. The pipe (|) allows multi-line commands.
      - name: Install Poetry
        run: |
          curl -sSL https://install.python-poetry.org | python3 -
          # Tells Poetry to install packages directly to the server, skipping virtual environments.
          poetry config virtualenvs.create false
      # Reads your ingredient list and installs the project dependencies.
      - name: Install Dependencies
        run: poetry install --no-interaction --no-ansi

      # Fails the pipeline immediately if the Python code is not formatted cleanly.
      - name: Check Code Formatting (Black)
        run: black --check .

      # Runs your actual automated tests. If any test fails, the pipeline turns red.
      - name: Run Pytest
        run: pytest -v

      # PRO ADDITION: Uploading Artifacts
      # If tests fail, this takes the test logs, zips them up, and attaches them to the
      # GitHub UI so you can download and read them. 'always()' ensures it runs even if tests fail.
      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-logs
          path: .pytest_cache/
```

## 2. Top GitHub Actions Interview Questions

- **What is the difference between `run` and `uses`?**
  - `run` executes raw shell commands (like `npm install` or `pytest`) directly on the server's terminal. `uses` calls a pre-packaged, reusable script (an "Action") written by GitHub or the community, saving you from writing hundreds of lines of complex bash scripts.
- **How do you securely manage passwords (like the Gemini API Key)?**
  - You store them in "GitHub Secrets" via the repository settings. In the YAML file, you reference them using the syntax `${{ secrets.MY_KEY }}`. This ensures the key is masked in the logs and never committed to source control.
- **What is a Matrix Strategy?**
  - It allows you to run the exact same job multiple times simultaneously using different variables. For example, you can configure a matrix to run your `pytest` job on Python 3.9, 3.10, and 3.11 all at the same time to ensure backward compatibility.
- **How do you share data between two different `jobs`?**
  - Because every job spins up on a completely different, isolated server, you cannot simply save a file in Job 1 and read it in Job 2. You must use the `actions/upload-artifact` plugin in Job 1 to upload the file to GitHub, and the `actions/download-artifact` plugin in Job 2 to retrieve it.

## Related

- [Docker layer caching in CI](docker/05-caching-and-ci.md)
- [Docker command cheat sheet](docker-cheatsheet.md)
