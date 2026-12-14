# 🔍 Elasticsearch Cheat Sheet

## TL;DR

- Built on **Lucene**; an **inverted index** maps terms to document IDs, so search doesn't scan documents.
- Data lives in immutable **segments**; writes become searchable after the **~1s refresh** (near-real-time).
- `text` fields are analyzed (fuzzy full-text); `keyword` fields are exact (filters, sorting, aggregations).
- Ranking uses **BM25**.
- Never use it as the source of truth; sync from the primary DB via CDC (Debezium/Kafka).
- Avoid deep `from`/`size` pagination; use `search_after`.

A concise, high-yield reference for Elasticsearch architecture and search internals.

**Contents**

- [1. Core Architecture & Storage Model](#1-core-architecture--storage-model)
- [2. Inverted Index Mechanics](#2-inverted-index-mechanics)
- [3. Lucene Segments & Immutability](#3-lucene-segments--immutability)
- [4. Text vs. Keyword Field Types](#4-text-vs-keyword-field-types)
- [5. Text Analysis Pipeline](#5-text-analysis-pipeline)
- [6. Relevance Scoring: BM25 (Best Matching 25)](#6-relevance-scoring-bm25-best-matching-25)
- [7. Deep Pagination: `search_after`](#7-deep-pagination-search_after)
- [8. High-Yield Interview Pro-Tips](#8-high-yield-interview-pro-tips)

---

## 1. Core Architecture & Storage Model

* **Engine:** Built on **Apache Lucene**. Distributed, JSON-based document search engine.
* **Cluster Nodes:**
  * **Master-Eligible Nodes:** Manage cluster state, index creation/deletion, and shard allocation.
  * **Data Nodes:** Hold index shards, execute search queries, and handle data indexing.
  * **Ingest Nodes:** Pre-process documents before indexing (pipelines, parsing, enrichment).
  * **Coordinating Nodes:** Route client search requests to target shards, aggregate results, and return final response.
* **Shards & Replicas:**
  * **Primary Shards:** Physical Lucene instances. Fixed count set at index creation.
  * **Replica Shards:** Exact copies of primary shards for read scaling and high availability.

---

## 2. Inverted Index Mechanics

Instead of scanning raw documents (Forward Index), Elasticsearch maps **unique terms to the document IDs containing them**:

```
Term Dictionary (Sorted)     Postings List
┌──────────────────────┐     ┌──────────────┐
│ "apple"              │ ──> │ Doc 1, Doc 4 │
│ "banana"             │ ──> │ Doc 2, Doc 3 │
│ "laptop"             │ ──> │ Doc 1, Doc 5 │
└──────────────────────┘     └──────────────┘
```

| Component | What It Stores | Purpose |
| :--- | :--- | :--- |
| **Term Dictionary** | Alphabetically sorted list of all unique terms. | Ultra-fast binary search lookup for query terms. |
| **Postings List** | Sorted array of Document IDs containing each term. | Identifies which documents match the query. |
| **Term Frequency (TF)** | Count of term appearances inside a document. | Input for BM25 relevance scoring. |
| **Positions & Offsets** | Exact character and word positions in text. | Enables phrase searches (`"fast laptop"`) and highlighting. |

---

## 3. Lucene Segments & Immutability

* **Immutable Segments:** An index is composed of multiple read-only, write-once disk files called **segments**.
* **Why Immutable?**
  * Segments are heavily cached in the OS file system cache (Page Cache).
  * No read lock contention; concurrent searches run at full hardware speed.
* **Handling Updates & Deletes:**
  * **Deletes:** Document is **not** deleted from disk immediately; its ID is marked in a `.del` **bitset**. Search queries skip deleted IDs.
  * **Updates:** Writes a brand new document to a new segment and marks the old version as deleted.
* **Segment Merge (Compaction):** Background worker threads periodically merge smaller segments into larger ones, purging deleted records and reclaiming disk space.

---

## 4. Text vs. Keyword Field Types

| Feature | `text` Field | `keyword` Field |
| :--- | :--- | :--- |
| **Analysis** | **Analyzed:** Tokenized, lowercased, stemmed via Analyzer pipeline. | **Unanalyzed:** Stored exactly as-is. |
| **Use Case** | Full-text fuzzy search (e.g., product titles, descriptions, reviews). | Exact filtering, aggregations, sorting (e.g., `status: "ACTIVE"`, `sku`). |
| **Search Matching** | Matches sub-words, typos, variations (e.g., "running" matches "run"). | Exact string match only. |

---

## 5. Text Analysis Pipeline

Before indexing a `text` field, text passes through three sequential stages:
1. **Character Filters:** Strips HTML tags, converts `&` to `and`.
2. **Tokenizer:** Splits text into individual words/tokens on whitespace and punctuation.
3. **Token Filters:** Converts to lowercase, strips stop-words (`the`, `is`), applies stemming (`running` $\rightarrow$ `run`).

---

## 6. Relevance Scoring: BM25 (Best Matching 25)

Elasticsearch ranks search hits using the **BM25 algorithm**, factoring in:
* **Term Frequency (TF):** More occurrences in a doc $\rightarrow$ higher score (with saturation curve).
* **Inverse Document Frequency (IDF):** Rare words across the index count more than common words.
* **Field-Length Normalization:** Matches in short fields (e.g., title) score higher than matches in long fields (e.g., body).

---

## 7. Deep Pagination: `search_after`

**Problem:** `from: 10000, size: 10` makes every shard fetch and sort 10,010 docs, then discard 10,000. It slows with depth and is capped at `from + size <= 10,000` by default.

**`search_after`** is cursor (keyset) pagination: pass the sort values of the last hit, and the next page continues after it.

```json
GET /orders/_search
{
  "size": 10,
  "sort": [ { "created_at": "desc" }, { "order_id": "desc" } ]
}
```
Each hit returns a `sort` array, e.g. `["2026-06-08T12:00:00Z", 1050]`. Pass the **last** hit's array for the next page:

```json
GET /orders/_search
{
  "size": 10,
  "sort": [ { "created_at": "desc" }, { "order_id": "desc" } ],
  "search_after": ["2026-06-08T12:00:00Z", 1050]
}
```

* **Needs a sort,** plus a **unique tiebreaker** (an ID) as the last sort field. Otherwise docs with equal sort values get skipped or repeated.
* **Constant cost:** page 10,000 costs the same as page 1; each shard returns only its next `size` hits.
* **No jumping to page N:** forward-only. Use `from`/`size` for the first few pages, `search_after` beyond.
* **Consistency with a PIT (point in time):** without one, docs indexed or deleted between pages can shift results. Open a PIT and send its `id` on every request:

```json
POST /orders/_pit?keep_alive=1m
```
```json
GET /_search
{
  "size": 10,
  "pit": { "id": "<pit-id>", "keep_alive": "1m" },
  "sort": [ { "created_at": "desc" } ],
  "search_after": ["2026-06-08T12:00:00Z", 1050]
}
```
With a PIT, Elasticsearch adds an implicit `_shard_doc` tiebreaker, so you don't need your own. Do not send an index name in the URL when using `pit`.

| | `from`/`size` | `scroll` | `search_after` (+ PIT) |
| :--- | :--- | :--- | :--- |
| Deep paging | Slow, capped at 10,000 | Fine | Fine |
| Live user pagination | Yes | No (bulk export) | Yes |
| Jump to page N | Yes | No | No |
| Server state | None | Search context | PIT only |

`scroll` is no longer recommended for new code; use `search_after` with a PIT. The same idea in SQL is [keyset pagination](sql-examples/03-dml-filtering-pagination.md).

---

## 8. High-Yield Interview Pro-Tips

* **Near-Real-Time (NRT) Refresh:** New writes are written to memory buffer and flushed to OS cache every **1 second** (`refresh_interval`). Searches cannot see writes until refresh occurs.
* **Never use as Primary Source of Truth:** Elasticsearch lacks strict ACID transactions and relational constraints. Always sync from an authoritative primary DB via CDC (Debezium/Kafka).
* **Deep Pagination Trap:** `from: 10000, size: 10` forces every shard to fetch 10,010 documents and sort them in memory. Use **`search_after`** (see section 7) for deep scrolling.

## Related

- [Choosing a DB, cache, queue](../quick-reference/choosing-db-cache-queue.md)
- [CDC pipelines with Kafka](../fundamentals/message-queues.md)
