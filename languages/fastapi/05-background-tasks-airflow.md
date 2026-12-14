# Background Tasks & Airflow

> ← Back to [FastAPI cheat sheet](../fastapi.md)

## TL;DR

- `BackgroundTasks` runs small jobs after the response, in the same process (lost if it crashes).
- Heavy or critical work goes to a task queue (Celery / ARQ / RQ) with separate workers.
- **Airflow**: DAGs of tasks, metadata DB, scheduler, executors; avoid passing big data through XCom.

---

## Background Tasks vs. Task Queues

In a senior interview, you will be asked how to handle slow operations (like sending emails, generating PDFs, or calling slow third-party APIs) so that the user doesn't have to wait 10 seconds for an HTTP response.

You must know the difference between FastAPI's built-in `BackgroundTasks` and external Task Queues (like Celery or ARQ).

#### 1. FastAPI Built-in `BackgroundTasks`

FastAPI has a built-in dependency to run tasks *after* returning the response.

- **Best For:** Lightweight, quick I/O tasks (e.g., sending a single welcome email, updating a quick database counter).
- **How it works:** It runs in the *same* memory space and event loop as your FastAPI app.
- **The Danger:** If your FastAPI server crashes, pod restarts, or scales down, **the background task is lost forever**.

```py
from fastapi import APIRouter, BackgroundTasks

router = APIRouter()

# The task function (can be async or standard def)
def write_log(message: str):
    with open("log.txt", "a") as f:
        f.write(message + "
")

@router.post("/send-notification")
async def send_notification(email: str, background_tasks: BackgroundTasks):
    # 1. Add the task to the queue
    background_tasks.add_task(write_log, f"Notification sent to {email}")

    # 2. Return instantly. The task runs AFTER this response is sent.
    return {"message": "Notification is being processed in the background"}
```

#### 2. Distributed Task Queues (Celery / ARQ / RQ)

For enterprise applications, you do not run heavy tasks inside FastAPI. You offload them to a completely separate worker process using a Message Broker (like Redis or RabbitMQ).

- **Best For:** CPU-heavy tasks (video processing, heavy math), long-running tasks (generating giant CSV reports), or anything that *must absolutely* be retried if it fails.
- **How it works:** FastAPI sends a message to Redis. A separate "Worker" server listens to Redis, picks up the message, and executes the code.
- **Why it's good:** True decoupling. If FastAPI crashes, the task is still safely queued in Redis. You can scale FastAPI pods and Worker pods independently.
- If worker concurrency is set to 5 with machine having 5 cores, 5 jobs can run parallely

```py
from fastapi import APIRouter
# Assuming you have a celery worker configured elsewhere
from worker import generate_heavy_report

router = APIRouter()

@router.post("/generate-report")
async def create_report(user_id: int):
    # Sends a message to Redis and returns a Task ID instantly.
    # The actual heavy lifting happens on a separate Celery Worker server.
    task = generate_heavy_report.delay(user_id)

    return {"task_id": task.id, "status": "Processing"}
```

### Common Interview Questions

- **Q: When would you use FastAPI's `BackgroundTasks` vs. a queue like Celery?**
  - **A:** I use `BackgroundTasks` for quick, fire-and-forget I/O operations where data loss isn't a catastrophe (like basic analytics tracking or sending a welcome email). I use Celery + Redis for heavy computational tasks, scheduled cron jobs, or critical operations that require automatic retries and persistence if the server crashes.
- **Q: If you have a CPU-bound task (like image processing) and you put it in a FastAPI `BackgroundTask`, what happens?**
  - **A:** It will block the event loop and freeze the entire FastAPI server (assuming the task isn't properly offloaded to a ProcessPool internally). `BackgroundTasks` run in the exact same process as the web server, so they steal resources from incoming API requests.
- **Q: How do you handle checking the status of a Celery task from the frontend?**
  - **A:** Since the task runs asynchronously on a different server, the FastAPI endpoint immediately returns a `task_id` to the frontend. The frontend then either polls a separate `/tasks/{task_id}` endpoint every few seconds, or we push the completion status to the frontend via WebSockets when the Celery worker finishes.

## Apache Airflow: Workflow Orchestration

**Core Concept:** The industry-standard platform to programmatically author, schedule, and monitor complex batch data pipelines, dependency graphs, and failure recovery.

### 1. Core Architecture Components

- **Metadata Database:** (PostgreSQL/MySQL) The single source of truth storing DAG definitions, task states, run histories, and variables.
- **The Scheduler:** The "brain" that inspects DAGs, evaluates dependencies, and pushes executable tasks to a queue.
- **The Workers:** The "muscle" (distributed processes) that pull tasks from the queue and execute the Python code.
- **The Webserver:** A Flask-based UI for DAG visualization, log monitoring, and manual triggers.

### 2. Core Concepts & Terminology

- **DAG (Directed Acyclic Graph):** A collection of tasks flowing in one direction (Directed) with no infinite loops (Acyclic).
- **Operators vs. Tasks:**
  - **Operator:** A template for a task (e.g., `PythonOperator`, `BashOperator`).
  - **Task:** The instantiated, parameterized execution of an Operator within a DAG.
- **Idempotency (The Golden Rule):** Every task must be safely retry-able. Re-running a task with the exact same input must yield the exact same state without corrupting downstream data (e.g., use `UPSERT` instead of blind `INSERT`).

### 3. Airflow Executors (Where Tasks Run)

| **Executor** | **How It Works** | **Best Used For** | **Trade-Off** |
| --- | --- | --- | --- |
| **Sequential** | Runs one task at a time sequentially. | Local debugging / Unit testing. | Zero concurrency; completely unusable for production. |
| **Local** | Runs tasks as separate processes locally using multiprocessing. | Small-to-medium single-node setups. | Scalability is hard-capped by the CPU/RAM of one machine. |
| **Celery** | Distributes tasks across a worker pool via a message broker (RabbitMQ/Redis). | High-throughput, multi-node production clusters. | Requires managing the broker; risk of worker node isolation. |
| **Kubernetes** | Spawns a brand-new, isolated Pod for *every* task execution, then destroys it. | Multi-tenant setups with wildly varying dependency needs. | High infrastructure overhead and slight startup latency per task. |

### 4. Senior-Level Anti-Patterns & Production Pitfalls

- **A. Passing Massive Data via XCom**
  - *The Problem:* XCom is for small metadata strings. Passing gigabytes of data frames bloats the relational Metadata DB, causing OOM errors and crippling the scheduler.
  - *The Fix:* Pass only **references** (e.g., S3 object URIs) via XCom. Have workers read the actual data directly from object storage.
- **B. Heavy Code at the Top Level of a DAG File**
  - *The Problem:* The scheduler continuously parses the `dags/` folder. Heavy logic, file reads, or DB queries at the root level (outside operators) will choke the scheduler.
  - *The Fix:* Keep top-level parsing lean. Defer heavy logic and connections entirely *inside* the operator functions.
- **C. Using Airflow as a Streaming Engine**
  - *The Problem:* Trying to schedule tasks every 1 second for real-time events overwhelms the scheduler and queue. Airflow is strictly for batch processing.
  - *The Fix:* Use true streaming engines (Kafka, Flink, Spark Streaming) for real-time data. Reserve Airflow for orchestration and ETL batch pipelines (minutes/hours/days).

## Related

- [Message queues: Kafka vs SQS vs RabbitMQ](../../fundamentals/message-queues.md)
- [Rails: Sidekiq](../ruby-on-rails/06-sidekiq-and-puma.md)
- [Idempotent consumers](../../fundamentals/idempotency-distributed-transactions.md)
