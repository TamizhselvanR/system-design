# Prompt 2: Publish Markdown Design to Notion (`HLDs`)

Use this prompt whenever you have already created a local `<topic>.md` file (and optional local diagram images in `images/`) and want the assistant to publish it directly into your Notion workspace under the **`HLDs`** folder.

---

```markdown
Please upload and publish the local `<topic>.md` (e.g., `amazon.md`, `uber.md`) to my connected Notion workspace under the **`HLDs`** folder.

---

### Instructions for the Agent:

1. **Target Location in Notion:**
   - Locate the parent **`HLDs`** page/folder in Notion.
   - Create a child page under **`HLDs`** titled: `[Insert System Title] - System Design` (e.g., `Ride Sharing (Uber / Lyft) - System Design`).
   - Assign a relevant emoji icon to the page (e.g., 🚗, 🛒, 🎬, 💳).

2. **Image Upload & Embedding:**
   - If `<topic>.md` references local images in `images/` (e.g., `images/<topic>-architecture.png` or `images/<topic>-flow-diagram.png`):
     - Use `notion-create-file-upload` to generate upload URLs.
     - Upload each image file to Notion using `curl` with `BypassSandbox: true`.
     - In the Notion page content, embed the uploaded image(s) using Notion's file upload syntax:
       `<image source="file-upload://<file_upload_id>" />`

3. **Content Formatting:**
   - Transfer the full content of `<topic>.md` to the Notion page:
     - Requirements & Capacity Estimations
     - Polyglot Data Model & SQL/NoSQL table definitions
     - API Design signatures and JSON payloads
     - Embedded Architecture & Flow diagrams
     - Step-by-step Core Flows
     - Deep Dives (Fault Tolerance, Security, Observability)
     - Architectural Trade-off Matrix

4. **Verification & Link:**
   - Verify that the page has been created inside `HLDs`.
   - Return the direct Notion page URL so I can open and review it.
```
