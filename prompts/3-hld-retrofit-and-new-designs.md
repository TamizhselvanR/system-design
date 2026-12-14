# Prompt 3: Retrofit Existing HLDs + Write New HLD Designs

Run this in its own terminal/session, from the repo root (`system-design/`). It can run **in parallel** with Prompt 4 because the two prompts own different files (see "File ownership").

---

```markdown
You are working in my system-design cheat-sheet repo (markdown only, no git). Your job: bring every file in `hld/` up to one consistent standard, then add new HLD designs.

## File ownership (IMPORTANT: another session is editing other folders at the same time)
- You OWN and may edit: `hld/**`, `images/**`.
- You must NOT touch: `fundamentals/`, `quick-reference/`, `databases/`, `languages/`, `tools/`, root `README.md`, `use-cases.md`, other `prompts/*`.
- Exception: at the very end, append links to the new HLDs to the HLD list at the bottom of `use-cases.md` (only that list, nothing else).

## Step 0: Read first
1. `prompts/1-design-to-markdown.md`: defines the required 8-section Hello Interview template. That template is the standard.
2. `hld/amazon.md`: the reference implementation of the template. Match its depth and style.
3. Every other file in `hld/`: `food-delivery.md`, `quick-commerce.md`, `real-time-voting.md`, `payment-alerting.md`.
4. `images/complete-architecture.png` and `images/system-flow-diagram.png`: open both and work out which design each belongs to (Amazon? payment alerting? something else?). If you cannot tell with confidence, ask me before renaming.

## Step 1: Retrofit the 5 existing HLDs
For each of `amazon.md`, `food-delivery.md`, `quick-commerce.md`, `real-time-voting.md`, `payment-alerting.md`:
- Keep ALL existing content and wording. Never delete or summarize my notes. Restructure only.
- Required structure (use these exact H2 headings, in this order):
  1. Requirements & Scope (Functional, Non-Functional with numbers, Out of Scope)
  2. Capacity & Scale Estimations (DAU, read/write QPS, peak, storage, bandwidth, latency targets)
  3. Core Entities & Data Model (SQL/NoSQL definitions with keys)
  4. API Design (endpoints, request/response JSON, status codes, `Idempotency-Key` where relevant)
  5. Architecture & Diagrams (embedded image if one exists + Mermaid flowchart)
  6. Core Flows (step-by-step, end to end)
  7. Deep Dives, Fault Tolerance & Scale
  8. Trade-off Matrix (technology choice vs alternatives, with justification)
- Add at the top, right under the H1: a `## TL;DR` block of 5 to 8 lines: what the system is, the key components, and the 3 hardest problems with their one-line answers.
- Add a table of contents after the TL;DR.
- Every file gets a Mermaid flowchart (```mermaid) that matches the services and data stores described in its flows. Where an image exists, embed it with a path relative to the file (`../images/...`) and put the Mermaid directly under it.
- Where my notes did NOT cover a section (e.g. capacity estimates, API payloads, trade-offs), write it yourself but wrap the new text in a clearly marked block so my own notes stay distinguishable:
  `> 🆕 **Suggested (not from original notes):**` followed by the content. Estimates must show their arithmetic.
- Fix the screenshot-name placeholder in `food-delivery.md` (it references a screenshot by name but embeds nothing). Embed the right image if you found one in Step 0, otherwise leave a clear `TODO: add diagram` note.
- If a file has a "Flow N" structure, keep those flows verbatim inside Section 6.

## Step 2: Rename the images
Rename images to `images/<topic>-architecture.png` / `images/<topic>-flow-diagram.png` once you know which design they belong to, and fix every reference in `hld/` and the prompt files. Check that no markdown link points at a missing file.

## Step 3: New HLD designs (same 8-section template, same TL;DR + TOC + Mermaid)
Create these in `hld/`, in this priority order (finish each fully before the next):
1. `url-shortener.md`
2. `chat-system.md` (WhatsApp / Slack)
3. `news-feed.md` (Twitter / Instagram)
4. `ride-hailing.md` (Uber / Lyft)
5. `video-streaming.md` (Netflix / YouTube)
6. `rate-limiter-service.md`
7. `notification-system.md`

Rules for these:
- No source video or notes exist, so everything is from your own knowledge. Mark each file near the top: `> ℹ️ Written from general system-design knowledge, not from a video walkthrough.`
- Be concrete: real numbers, real table/key definitions, real JSON payloads, real TTLs.
- Cross-link to my fundamentals instead of re-explaining, using relative links: `../fundamentals/caching.md`, `../fundamentals/rate-limiting.md`, `../fundamentals/message-queues.md`, `../fundamentals/load-balancing-gateways.md`, `../databases/master.md`.
- The Trade-off Matrix must name at least 2 alternatives per major choice and say why they lose.
- Each design: 200 to 350 lines. Do not pad.

## Step 4: Index
Create `hld/README.md`: a table of all designs (old and new) with columns: Design | Key problem | Storage choices | Hard part. Link every file. Then add the new designs to the HLD list in `use-cases.md`.

## Step 5: Verify
- Every `.md` in `hld/` has the 8 H2 sections, a TL;DR, a TOC and at least one Mermaid block.
- All Mermaid blocks are valid syntax (no unquoted special characters in node labels; quote labels containing parentheses or slashes).
- All relative links and image paths resolve.
- Report: a table of file | sections present | Mermaid? | anything you could not complete or had to guess.

Work through the files in order and keep a short progress line after each one. Do not stop to ask unless an image cannot be identified.
```
