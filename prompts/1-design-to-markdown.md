# Prompt 1: System Design to Markdown (`<topic>.md`)

Use this prompt whenever you want to analyze a system design video/notes and generate a complete, structured `<topic>.md` file in the local workspace following the **Hello Interview Framework**.

---

```markdown
Please create a comprehensive system design document named `<topic>.md` (e.g., `uber.md`, `netflix.md`, `amazon.md`) strictly following the **Hello Interview System Design Framework**.

Below are the video details, notes, and an attached architecture diagram image:

---
### 1. Video Source & Topic
* **System Design Topic:** [Insert topic, e.g., Video Streaming / Netflix]
* **Video Reference:** [Insert YouTube URL]

### 2. Video Notes & Timestamps
[PASTE YOUR STRUCTURED NOTES HERE, FOR EXAMPLE:]
- Requirements Gathering (Functional, Non-Functional, Out of Scope)
- Core Entities & Polyglot Data Modeling
- API Design (Endpoints, verbs, params, payloads)
- High-Level Design & Core Flows
- Deep Dives (Fault Tolerance, Security, Observability, Scaling)

### 3. Architecture Image Attached
* I have attached the screenshot of the **Complete Architecture** / **Flow Diagram** from the video.

---

### Instructions for the Agent:
1. **Source of Truth for Architecture:** 
   - Use the **attached architecture image** as the definitive source of truth for microservice boundaries, service-to-service communication, and storage layers (e.g., if the image shows dedicated services like `Inventory Service` or `Payment Service`, reflect that rather than direct database access).

2. **Image & Diagram Handling:**
   - Copy the attached image(s) into the workspace under an `images/` folder (e.g., `images/<topic>-architecture.png`, `images/<topic>-flow-diagram.png`).
   - Embed the image(s) in `<topic>.md` using Markdown syntax (`![Architecture](images/<topic>-architecture.png)`).
   - Directly underneath the image, generate an exact 1:1 **Mermaid flowchart** that accurately matches the nodes, connections, and polyglot databases from the image.

3. **Required Hello Interview Framework Structure:**
   - **Section 1: Requirements & Scope** (Functional, Non-Functional with SLAs/numbers, Out of Scope).
   - **Section 2: Capacity & Scale Estimations** (DAU, Read/Write QPS, peak surges, latency targets).
   - **Section 3: Core Entities & Polyglot Data Model** (Include full SQL/NoSQL table definitions, attributes, types, and primary/partition keys).
   - **Section 4: API Design** (Full REST/gRPC endpoints with request/response JSON payloads, status codes, and headers like `Idempotency-Key`).
   - **Section 5: Complete Architecture & Diagrams** (Embedded image + matching Mermaid flowchart).
   - **Section 6: Detailed Step-by-Step Core Flows** (Trace each functional flow end-to-end through the microservices and databases).
   - **Section 7: Deep Dives, Fault Tolerance & Scale** (Circuit breakers, idempotency, caching TTLs, consensus/transactions like Cassandra LWT, security/PCI-DSS, and observability).
   - **Section 8: Architectural Trade-off Matrix** (Comparison table justifying each technology choice against alternatives).

4. **Completeness:** Do not skip or summarize any technical details, configurations (e.g., cache TTLs, transaction patterns), or error handling mentioned in the notes.
```
