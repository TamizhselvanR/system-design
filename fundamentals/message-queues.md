# 📨 Message Queues & Event Streaming Cheat Sheet

## TL;DR

- **SQS** = simple managed queue (Standard: at-least-once; FIFO: dedup ID). **Kafka** = partitioned log; **RabbitMQ** = broker with exchanges and routing.
- SQS → Lambda: set the **visibility timeout** above processing time; use `ReportBatchItemFailures` so one bad message doesn't retry the whole batch.
- Kafka: within a consumer group each **partition goes to exactly one consumer**, so partitions cap parallelism.
- RabbitMQ: producers publish to an **exchange**, which routes to queues; consumers must `ack`.
- Delivery: SQS Standard, Kafka and RabbitMQ are at-least-once, so make consumers **idempotent**; Kafka transactions or SQS FIFO can give exactly-once.

**Contents**

- [Message Queues - Kafka vs. SQS vs. RabbitMQ](#message-queues---kafka-vs-sqs-vs-rabbitmq)
- [SQS-to-Lambda Integration](#sqs-to-lambda-integration)
- [Kafka Execution Flow: 1 Topic, 5 Partitions, 5 Consumers](#kafka-execution-flow-1-topic-5-partitions-5-consumers)
- [RabbitMQ Execution Flow](#rabbitmq-execution-flow)
- [At-Least-Once, At-Most-Once, and Exactly-Once](#at-least-once-at-most-once-and-exactly-once)
- [Apache Kafka](#apache-kafka)
- [RabbitMQ](#rabbitmq)

## Message Queues - Kafka vs. SQS vs. RabbitMQ

| **Feature / Metric** | **Apache Kafka** | **Amazon SQS** | **RabbitMQ** |
| --- | --- | --- | --- |
| **Fundamental Role** | **Distributed Commit Log** (Append-only event stream) | **Managed Cloud Queue** (Serverless pipe) | **Smart Message Broker** (Sophisticated routing rules) |
| **Delivery Mechanism** | **Pull-based** (Consumers request batches at their own pace) | **Pull-based** (Long polling by workers) | **Push-based** (Broker actively pushes messages to consumers) |
| **Message Retention** | **Persisted to disk** (Kept for days/weeks/forever) | **Transient** (Deleted immediately upon acknowledgment/receipt) | **Transient** (Deleted immediately upon worker acknowledgment) |
| **Message Replay** | **Yes** (Reset consumer offset to re-read past data) | **No** (Once deleted, the message is gone) | **No** (Traditional queues delete on ACK; Streams mode has limited replay) |
| **Concurrency & Parallelism** | Controlled via **Partitions** (1 Partition $\rightarrow$ 1 Consumer per group) | Controlled via **Visibility Timeout** (Hides message temporarily) | Controlled via **Prefetch Limits** & ACK timeouts |
| **Routing Capabilities** | **Basic** (Routes by topic and partition hash key) | **Basic** (Point-to-point queues or SNS fan-out) | **Very High** (Flexible exchanges: Direct, Topic, Fanout, Headers) |
| **Throughput Ceiling** | **Ultra High** (Millions of messages/sec) | **Very High** (Standard) / **Lower** (FIFO mode) | **Moderate** (Tens to hundreds of thousands/sec per node) |
| **Delivery Guarantees** | **At-Least-Once** default (Supports **Exactly-Once** end-to-end via transactions) | **At-Least-Once** (Standard) or **Exactly-Once** (FIFO queues) | **At-Least-Once** default (Supports **At-Most-Once** via auto-ACK) |
| **Ops Overhead** | **High** (Needs KRaft/ZooKeeper & cluster management, or managed service) | **Zero** (100% serverless, zero infrastructure setup) | **Moderate** (Requires cluster management and queue configuration) |

## SQS-to-Lambda Integration

**Core Concept:** Configuring Lambda to process SQS messages in batches (e.g., 300 messages or every 5 minutes), configured via **Lambda Event Source Mapping** (not SQS directly).

### 1. Configuration Setup

- **SQS Visibility Timeout (Crucial):** Must be configured to accommodate processing time.
  - *Formula:* `Lambda Timeout` + `MaximumBatchingWindowInSeconds` + `30 seconds`.
- **Lambda Trigger Settings:**
  - `BatchSize`: **300** (Standard queue max is 10,000).
  - `MaximumBatchingWindowInSeconds`: **300** (5 minutes max).

### 2. Execution Flow

- **Accumulation Phase:** Internal Lambda pollers gather messages until one of three conditions is met:
  1. **Batch Size Hit:** 300 messages collected.
  2. **Batch Window Hit:** 300 seconds (5 mins) pass.
  3. **Payload Limit Hit:** Total payload reaches 6 MB.
- **Invocation & Cleanup:** SQS hides the messages (Visibility Timeout), passes them to Lambda synchronously as a JSON array, and **automatically deletes** them if the function returns a success state.

### 3. Handling Errors (`ReportBatchItemFailures`)

By default, SQS-to-Lambda is **all-or-nothing**. If 1 message in a batch of 300 fails, Lambda assumes the entire batch failed, causing 300 retries (duplicate work).

**The Solution: Partial Batch Responses**

- **Enable Feature:** Turn on `ReportBatchItemFailures` in the trigger settings.
- **Code Logic:** Catch errors in your code and save the failed `messageId`s instead of crashing the function.
- **Return Format:** Return a specific JSON object detailing *only* the failures:JSON
  ```json
  {
    "batchItemFailures": [
          { "itemIdentifier": "id-of-failed-message-1" }
    ]
  }
  ```
- **The Result:** Lambda automatically deletes the successful messages and leaves *only* the failed items in the queue to be retried once their visibility timeout expires.
- **Why mention it?** Shows senior-level focus on **cost optimization**, **idempotency**, and preventing duplicate processing.

## Kafka Execution Flow: 1 Topic, 5 Partitions, 5 Consumers

To understand this, let’s imagine an e-commerce app sending data to a Kafka Topic called `user-clicks`.

**The Setup:**

- **1 Topic:** `user-clicks`
- **5 Partitions:** P0, P1, P2, P3, P4 (These are the actual physical logs on disk).
- **5 Consumers:** C1, C2, C3, C4, C5 (All belonging to a single **Consumer Group** called `analytics-workers`).

Here is the step-by-step flow of how data moves through this system.

**Step 1: The Assignment (Mapping Consumers to Partitions)**

Because you have exactly 5 partitions and 5 consumers in the *same* Consumer Group, Kafka’s coordinator performs a perfect 1-to-1 mapping.

- C1 is assigned exclusively to P0.
- C2 is assigned exclusively to P1.
- (And so on...).
- **The Rule:** No two consumers in the same group will ever read from the same partition. This prevents duplicate processing.

**Step 2: The Producer Sends Data (Routing & Ordering)**

A web server (the Producer) generates 1,000 click events.

- The Producer uses a **Partition Key** (e.g., the `User_ID`) for each message.
- Kafka hashes that key to determine the partition. For example, all clicks from "User Alice" will always go to P0. All clicks from "User Bob" will always go to P3.
- This guarantees that Alice's clicks are processed in the exact order she clicked them.

**Step 3: Consumers Poll for Data (The Pull)**

Kafka does *not* push messages. The 5 consumers independently and continuously ask Kafka for new data (polling).

- C1 asks P0: "Give me the next batch of messages."
- They work entirely in parallel at their own speeds. If C1 is running on a slow machine, it doesn't slow down C2, C3, C4, or C5.

**Step 4: Acknowledging Success (Committing Offsets)**

This is where Kafka is totally different from SQS. Kafka **does not delete** messages after they are read.

- Every message in a partition has a sequential ID called an **Offset** (e.g., 0, 1, 2, 3...).
- When C1 successfully processes a batch of messages up to offset 50, it sends a message back to Kafka saying, "I have committed offset 50."
- Kafka saves this "bookmark."

**Step 5: Handling a Consumer Failure**

If consumer C1 crashes and dies:

- Kafka detects the crash.
- It triggers a **Rebalance**. It might assign P0 to C2 (meaning C2 now handles both P1 and P0).
- C2 looks at the last saved bookmark for P0 (Offset 50). It simply resumes processing P0 starting at Offset 51. No data is lost, and the original messages are still safely on disk.

## RabbitMQ Execution Flow

**Core Concept:** Unlike SQS (a simple pipe) or Kafka (a log), RabbitMQ uses a **Broker architecture** centered around an **Exchange** middleman to route messages.

### 1. Publishing & Routing (Producer -> Exchange)

- **The Publish:** Producers *never* send messages directly to a queue. They send them to an **Exchange** over a TCP channel and attach a **Routing Key** (like an address label).
- **The Exchange:** Acts as a router, using rules and **Bindings** (links) to determine which Queue(s) get the message.
  - **Direct:** Exact Routing Key match.
  - **Topic:** Wildcard match (e.g., `order.*`).
  - **Fanout:** Broadcasts to *all* bound queues (ignores routing key).
  - **Headers:** Routes based on message header attributes.

### 2. Buffering & Retrieval (Exchange -> Queue -> Consumer)

- **The Queue:** Acts as a FIFO buffer. Messages wait in memory (or on disk if set to 'durable').
- **Push Model:** RabbitMQ actively *pushes* messages down the TCP channel to subscribed consumers.
- **Prefetch Limits:** Used to prevent overwhelming consumers. (e.g., Setting a limit of 10 ensures RabbitMQ only pushes up to 10 *unacknowledged* messages at a time).

### 3. Acknowledgements & Failures (Consumer -> RabbitMQ)

- **Success (`basic_ack`):** Once processed, the consumer sends an explicit Acknowledgement. Only then does RabbitMQ permanently delete the message.
- **Failure (Connection Drop):** If the consumer crashes and the TCP connection drops before an ack, RabbitMQ auto-requeues the message for the next available worker.
- **Failure (`nack` / `reject`):** If the consumer catches an error and cannot process the data, it sends a Negative Acknowledgement. It can instruct RabbitMQ to:
  1. Drop the message.
  2. Requeue it.
  3. Route it to a **Dead Letter Queue (DLQ)** for investigation.

## At-Least-Once, At-Most-Once, and Exactly-Once

### Amazon SQS

#### Standard SQS Queue → Default: At-Least-Once

- **How duplicates happen:**
  1. SQS hands 10 messages to Lambda and hides them (Visibility Timeout).
  2. Lambda finishes processing all 10 messages in your code.
  3. **Crash point:** Right before Lambda sends the `DeleteMessage` API call back to SQS, the Lambda environment times out or crashes.
  4. **The result:** SQS never receives the delete signal. When the Visibility Timeout expires, those 10 messages become visible in SQS again and are sent to a new Lambda instance. **The work was done twice.**
- **How to make it safe:** Make your downstream processing **idempotent** (e.g., checking if `Transaction_ID` already exists in your database before writing).

#### SQS FIFO Queue → Exactly-Once

- SQS FIFO (First-In-First-Out) uses a **Message Deduplication ID**.
- If a producer accidentally sends the same message twice within a 5-minute window, SQS drops the duplicate before it even reaches your consumers.

#### At-Most-Once in SQS (Fire and Forget)

- You pull a message and **delete it immediately** from SQS before your code processes it. If your code crashes during processing, the message is already gone forever.

## Apache Kafka

#### Kafka Standard Setup (Default): At-Least-Once

- **How duplicates happen:**
  1. Consumer C1 pulls messages 0 to 50 from Partition P0.
  2. Consumer C1 processes all 50 messages successfully.
  3. **Crash point:** Right before C1 can commit "Bookmark 51" back to Kafka, C1 crashes or loses network connectivity.
  4. **The result:** Kafka still thinks C1's last committed offset is 0. A new consumer (C2) takes over P0, asks Kafka for its bookmark, gets 0, and re-reads messages 0 to 50. **The work was done twice.**

#### At-Most-Once in Kafka

- **How data loss happens:**
  1. Consumer C1 pulls messages 0 to 50.
  2. Consumer C1 **commits Offset 51 immediately** before processing the data.
  3. C1 crashes halfway through processing message 25.
  4. **The result:** When C1 restarts, it looks at its bookmark (51) and starts reading from 51. Messages 25 to 50 were never processed and are lost forever.

#### Exactly-Once in Kafka (Transactional API)

- Kafka supports **true Exactly-Once Processing (EOP)** when reading from one Kafka topic and writing to another Kafka topic (e.g., using Kafka Streams or the Transactional Producer API).
- It writes the offset commit and the output message in a single atomic transaction. Either **both** succeed or **both** roll back.

## RabbitMQ

- **Standard Setup → Default: At-Least-Once**
  - *How duplicates happen:* Similar to SQS. If a consumer processes a message but the network drops before it can send the explicit acknowledgement (`basic_ack`) back to the RabbitMQ broker, RabbitMQ will requeue and redeliver the message to another worker. Also, if a publisher doesn't receive a "Publisher Confirm" from RabbitMQ due to a network blip, the publisher might resend the message, creating a duplicate at the source.
- **Can it do Exactly-Once? → No (Not Natively)**
  - RabbitMQ *does not* provide true exactly-once delivery out of the box. To achieve exactly-once processing semantics, you must use at-least-once delivery combined with application-level idempotency (e.g., using a deduplication cache like Redis to track processed Message IDs).

### Interview Quick Summary

| **Queue System** | **Default Guarantee** | **How to achieve Exactly-Once?** |
| --- | --- | --- |
| **Standard SQS** | **At-Least-Once** | Not supported natively. Must handle duplicates in your application code (Idempotency). |
| **SQS FIFO** | **Exactly-Once** | Built-in using `MessageDeduplicationId` (sacrifices throughput). |
| **Apache Kafka** | **At-Least-Once** | Supported natively via **Kafka Transactions** (read-process-write across Kafka topics). |
| **RabbitMQ** | **At-Least-Once** | Not supported natively. Must handle duplicates using an external deduplication store (like Redis) and idempotent application logic. |

## Related

- [Idempotency & outbox pattern](idempotency-distributed-transactions.md)
- [Rails Sidekiq](../languages/ruby-on-rails/06-sidekiq-and-puma.md)
- [FastAPI task queues](../languages/fastapi/05-background-tasks-airflow.md)
