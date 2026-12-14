# ⚡ FastAPI Architecture & High-Performance Asynchronous Python Cheat Sheet

Split into 6 focused parts.

| Part | What's inside |
| :--- | :--- |
| [App Setup, Routing & Lifespan](fastapi/01-app-routing-lifespan.md) | Install & run, lifespan, CORS, routers |
| [Pydantic V2 & Testing](fastapi/02-pydantic-and-testing.md) | Schemas, validation, pytest & mocking |
| [Dependency Injection](fastapi/03-dependency-injection.md) | Depends, yield deps, Annotated |
| [Async HTTP & Database](fastapi/04-async-http-and-db.md) | aiohttp, async ORMs, PgBouncer |
| [Background Tasks & Airflow](fastapi/05-background-tasks-airflow.md) | BackgroundTasks vs queues, Airflow |
| [Middleware & Deployment](fastapi/06-middleware-and-deployment.md) | Custom middleware, exception handling, Gunicorn+Uvicorn |

## Topic finder

**[App Setup, Routing & Lifespan](fastapi/01-app-routing-lifespan.md)**

- Installation & Running
- FastAPI Architecture, Routing & Lifespan

**[Pydantic V2 & Testing](fastapi/02-pydantic-and-testing.md)**

- Pydantic V2 & Data Validation
- Testing & Mocking (Pytest)
- Common Interview Questions

**[Dependency Injection](fastapi/03-dependency-injection.md)**

- FastAPI Dependencies (`Depends`)

**[Async HTTP & Database](fastapi/04-async-http-and-db.md)**

- ⚡ `aiohttp`: Asynchronous HTTP Client/Server in Python
- Async ORMs, PgBouncer & DB Management

**[Background Tasks & Airflow](fastapi/05-background-tasks-airflow.md)**

- Background Tasks vs. Task Queues
- Apache Airflow: Workflow Orchestration

**[Middleware & Deployment](fastapi/06-middleware-and-deployment.md)**

- Custom Middlewares & Exception Handling
- Common Interview Questions
- Deployment, Workers & Rate Limiting (Gunicorn + Uvicorn)
- Common Interview Questions
- 1. The Process Level (True Parallelism)
- 2. The Uvicorn / Async Catch (Why it’s a bad idea for CPU tasks)
- Summary & Best Practice
