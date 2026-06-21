# AI Memory and Context Management Plan
**Cache-Optimised Framework with Virtual File System for Long-Running, Token-Efficient Operations**

---

## 1. Three-Tier Prefix Architecture

The system organises context into three strict layers to maximise LLM cache hits. Order is non-negotiable.

```
┌─────────────────────────────────────────────────┐
│ TIER 1 — STATIC (Permanent cache)               │
│ System prompt, tool schemas, project constants  │
│ cache_control: ephemeral                        │
├─────────────────────────────────────────────────┤
│ TIER 2 — APPEND-ONLY (Partial cache hit)        │
│ Conversation history, materialised file content │
│ Never edited, never deleted in-place            │
├─────────────────────────────────────────────────┤
│ TIER 3 — VOLATILE (No cache)                    │
│ Context node summaries, file pointers, status   │
│ Rebuilt every cycle                             │
└─────────────────────────────────────────────────┘
```

**Cache invariant:** Tier 1 and Tier 2 content is immutable once written. All mutations happen in Tier 3. This ensures the cached prefix grows monotonically and invalidation only affects the volatile tail.

---

## 2. Shadow File System (VFS)

The single largest source of token waste in agentic coding is redundant file reading. A 500-line file consumes ~4,000 tokens; reading it three times across a session wastes 8,000 tokens and breaks cache for no reason. The VFS eliminates this.

### 2.1 Principle

File contents are **never written directly to the context window** by default. Instead, the system maintains a shadow store in memory. Tools return lightweight pointers; the AI requests full contents only when strictly necessary.

### 2.2 Shadow Store

An in-memory key-value store mapping file paths to their current content.

| Field         | Type     | Description                                                        |
|---------------|----------|--------------------------------------------------------------------|
| `path`        | string   | Absolute file path                                                 |
| `hash`        | string   | SHA-256 of current content                                         |
| `content`     | blob     | Full file content (never sent to AI unless materialised)           |
| `last_access` | ISO-8601 | Last time content was materialised or modified                     |
| `dirty`       | boolean  | True if modified by `edit_file` since last materialisation         |

### 2.3 File Tools

#### `read_file`

Returns a pointer with metadata and a short preview. Does not inject full content into context.

**Input:**
```json
{ "path": "src/auth/middleware.py" }
```

**Output (Tier 3 pointer):**
```json
{
  "path": "src/auth/middleware.py",
  "hash": "a1b2c3d4",
  "lines": 412,
  "tokens_estimate": 3800,
  "preview": "import jwt\nfrom functools import wraps\n\ndef authenticate(token):\n    \"\"\"Verify JWT token and return user...\"",
  "available": true
}
```

**Behaviour:** Content is loaded into the shadow store. The pointer appears in Tier 3. The AI can reason about the file's existence, size, and structure without consuming its full token budget.

#### `materialise_file`

Injects the full current content of a shadow file into Tier 2 as an append-only entry.

**Input:**
```json
{ "path": "src/auth/middleware.py" }
```

**Behaviour:**
1. Retrieves content from shadow store.
2. Appends to Tier 2 with a header: `[File: src/auth/middleware.py | Hash: a1b2c3d4]`.
3. Updates `last_access` timestamp.
4. From this point, the content is cached in the prefix and available for reference.

**When to use:** The AI needs to analyse exact line content, write a patch, or understand implementation details. If the AI only needs to know *that* a file exists or what it roughly contains, the pointer is sufficient.

**Cache note:** Once materialised, the content stays in Tier 2 permanently (append-only). If the file is later edited, the shadow store updates and `dirty` is set, but the old materialised content remains in Tier 2. The AI can re-materialise to see the new version; both versions coexist in history. This is acceptable because materialisation is rare and deliberate.

#### `edit_file`

Applies a patch to a file in the shadow store.

**Input:**
```json
{
  "path": "src/auth/middleware.py",
  "patch": "--- a/src/auth/middleware.py\n+++ b/src/auth/middleware.py\n@@ -45,7 +45,9 @@\n def authenticate(token):\n-    user = jwt.decode(token, SECRET)\n+    try:\n+        user = jwt.decode(token, SECRET, algorithms=['HS256'])\n+    except jwt.InvalidTokenError:\n+        return None"
}
```

**Output (Tier 2 append):**
```json
{
  "path": "src/auth/middleware.py",
  "hash": "e5f6g7h8",
  "status": "applied",
  "lines_changed": 4,
  "new_hash": "e5f6g7h8"
}
```

**Behaviour:**
1. Retrieves current content from shadow store.
2. Applies patch. If patch fails (context mismatch), returns error with current content preview for retry.
3. Updates shadow store with new content. Sets `dirty: true`.
4. Appends confirmation to Tier 2. Full file content is not injected.

**Cache note:** Only the small confirmation is appended. Existing cached prefix remains intact.

#### `search_codebase`

Searches across the shadow store and file system. Returns matches with context lines, not full files.

**Input:**
```json
{
  "query": "jwt.decode",
  "scope": "src/",
  "max_results": 20
}
```

**Output (Tier 2 append):**
```json
{
  "matches": [
    {
      "path": "src/auth/middleware.py",
      "line": 47,
      "context": "    user = jwt.decode(token, SECRET)",
      "context_before": "def authenticate(token):",
      "context_after": "    return user"
    }
  ],
  "total_matches": 1
}
```

**Behaviour:** Files not yet in the shadow store are loaded temporarily for searching, then evicted unless they contain matches. Matched files remain in the shadow store for future access.

### 2.4 VFS Eviction

Shadow store has a separate token budget (typically 50% of context limit). When exceeded:

1. Evict files with `dirty: false` and oldest `last_access`.
2. Never evict `dirty: true` files; these have uncommitted changes.
3. Evicted files can be re-read from disk if needed.

This eviction does not affect the context window or cache; it only clears the shadow store.

---

## 3. Memory Layers

### 3.1 Transient Memory (Default)

All tool outputs — file pointers, search results, edit confirmations, web search snippets — append to Tier 2 automatically. The AI retains awareness of prior results without extra steps.

- **Rule:** Everything stays transient unless explicitly promoted.
- **Scope:** Visible across cycles within the same session.
- **Cache behaviour:** Append-only; never breaks existing cache.

### 3.2 Persistent Memory — Context Nodes

When a result carries long-term value, the AI promotes it to a **Context Node**. These durable nodes live in Tier 3 and are rebuilt every cycle from the node store.

**Promotion Trigger — `keep_alive: true`**

| Property    | Value                                                  |
|-------------|--------------------------------------------------------|
| **Type**    | `boolean`                                              |
| **Default** | `false`                                                |
| **Scope**   | Per tool call                                          |
| **Effect**  | Tool response is copied to the node store and rendered as a summary in Tier 3 |

**Promotion Criteria:**

> *Will this result be needed after the current processing cycle ends?*

If **yes** — set `keep_alive: true`. The full payload is stored in the node store; only the summary appears in Tier 3.

**Example:**
```json
{
  "tool": "web_search",
  "parameters": { "query": "Acme Corp Q4 revenue" },
  "keep_alive": true
}
```

**Behavioural Rule:** The AI **must** set `keep_alive: true` when promotion is warranted; omitting it risks data loss. Conversely, setting it indiscriminately wastes Tier 3 capacity.

---

## 4. Context Node Schema & Lifecycle

### 4.1 Node Structure

| Field         | Type     | Description                                                        |
|---------------|----------|--------------------------------------------------------------------|
| `node_id`     | UUID     | Unique identifier                                                  |
| `tool_name`   | string   | Source tool                                                        |
| `timestamp`   | ISO-8601 | Creation timestamp                                                 |
| `token_count` | integer  | Storage footprint in tokens (payload, not summary)                 |
| `summary`     | string   | Fact-dense abstract (max 50 tokens). Rendered in Tier 3. Must answer: *"If this is the only node I can read, what key facts must I know?"* |
| `payload`     | blob     | Full content. Stored in node store, never injected to context.     |

**Key constraint:** There is no `expand_context_node` tool. The AI interacts with nodes only through their summaries. If a summary is insufficient, the AI should re-run the original tool call or extract the needed facts before purging. This forces concise summarisation at creation time and avoids token bloat from lazy, expand-on-demand patterns.

### 4.2 Lifecycle

- **Created:** Tool call returns with `keep_alive: true`.
- **Rendered:** Summary injected into Tier 3 every cycle.
- **Merged:** Combined with related nodes via `merge_context_nodes`.
- **Purged:** Removed via `purge_context_nodes`.

Nodes are never edited in-place. Merges create a new node; sources are tombstoned then garbage-collected during compaction events (Section 6.3).

---

## 5. Context Management Toolset

### 5.1 `list_context_summary`

Lightweight audit of all nodes without loading full payloads.

**Input:** `sort_by` — `timestamp` (default) or `token_count`.

**Output:**
```json
[
  { "node_id": "uuid", "summary": "short abstract", "token_count": 1200, "timestamp": "ISO-8601" }
]
```

### 5.2 `merge_context_nodes`

Combine related nodes into one denser record.

**Input:**
```json
{
  "nodes": ["uuid1", "uuid2"],
  "new_summary": "Condensed summary covering all merged nodes (max 50 tokens)"
}
```

**Behaviour:** Source payloads are concatenated into a new node. Sources are tombstoned (hidden from rendering, retained in store). The new node inherits the earliest source timestamp. Tombstones are physically deleted during the next compaction event.

### 5.3 `purge_context_nodes`

Permanently remove specified nodes.

**Input:**
```json
{
  "nodes": ["uuid1", "uuid2"],
  "reason": "shared description for the batch (optional)"
}
```

**Summarisation Rule:** If a node contains goal-critical data (facts, figures, decisions needed later), extract and condense the key content (max 50 tokens) into a new node or append to a related existing node before purging. If the node is entirely irrelevant, delete directly without summarisation.

---

## 6. Token Management Protocol

### 6.1 Dynamic Status Line

Every cycle receives telemetry in the Tier 3 header:

> **Status:** Context: 42,100 / 128,000 (32%) | Buffer: 85,900 | Nodes: 4 active, 2 tombstoned | VFS: 12 files, 18,400 tokens, 2 dirty

### 6.2 Pre-Execution Check

Before any tool call that could return a large result, the system estimates worst-case cost.

**Decision:**
- If `current_usage + estimated_cost > 90% of total limit`, the operation is **rejected**.
- The AI receives a warning and must purge nodes, narrow query scope, materialise fewer files, or split the task.

### 6.3 Compaction Events

Compaction is a controlled cache-break operation that cleans up tombstoned nodes. Triggered only when:

- Tombstone count exceeds 5, **or**
- Token usage exceeds 90%, **or**
- User explicitly requests cleanup.

During compaction:
1. All tombstoned nodes are physically deleted from the store.
2. The AI may merge low-value nodes to reduce Tier 3 footprint.
3. This cycle incurs a cache miss on Tier 2. Acceptable cost for long-term stability.

After compaction, the cache stabilises and subsequent cycles resume normal hit rates.

---

## 7. Sub-Task Delegation Guidelines

For large, multi-step tasks, the AI should consider delegating sub-tasks to fresh agent instances. This keeps the orchestrator's context lean and cache stable.

### 7.1 When to Delegate

| Condition | Delegate? | Reason |
|-----------|-----------|--------|
| Task involves deep analysis of 3+ files not yet in context | **Yes** | Loading all files into orchestrator context is expensive and may not be needed after the task. |
| Task is self-contained with a clear input/output | **Yes** | Sub-agent can work in isolation and return a concise result. |
| Task requires iterative refinement (e.g., debug-edit-test loop) | **Yes** | Sub-agent can iterate without polluting orchestrator context with failed attempts. |
| Task requires cross-file reasoning with files already in context | **No** | Re-loading files in a sub-agent wastes tokens. |
| Task is a single tool call or quick lookup | **No** | Delegation overhead exceeds task cost. |

### 7.2 Delegation Pattern

```json
{
  "tool": "delegate_task",
  "parameters": {
    "goal": "Refactor the authentication module to use async/await",
    "scope": ["src/auth/middleware.py", "src/auth/routes.py"],
    "constraints": "Maintain backward compatibility with existing API contracts. Do not modify test files."
  }
}
```

**Behaviour:**
1. System spawns a new agent instance with a fresh context window.
2. Sub-agent receives the goal, scope files (loaded into its own VFS), and constraints.
3. Sub-agent executes autonomously, using its own tool calls and context management.
4. On completion, sub-agent returns a summary of actions taken and any critical findings.
5. Orchestrator receives only the summary (Tier 2 append). Sub-agent context is discarded.

**Orchestrator rule:** After delegation, do not re-verify the sub-agent's work unless the summary indicates uncertainty. Trust the delegation; spot-checking defeats the purpose of context offloading.

---

## 8. Memory Cleanup & Eviction

### 8.1 Goal-Driven Eviction Criteria

When cleanup is necessary, evaluate candidates in this priority order:

1. **Goal Alignment:** Nodes unrelated to the current task are primary targets.
2. **Recency of Access:** Nodes never referenced since creation are low-value.
3. **Dependency Links:** Orphaned nodes (unreferenced by others) are candidates.
4. **VFS Staleness:** Shadow files with `dirty: false` and old `last_access` can be evicted from the shadow store (does not affect context).

**Stopping Condition:** Stop once recovered tokens bring usage below 90%. Evict the minimum necessary.

### 8.2 Decision Tree

| Step | Condition | Action |
|------|-----------|--------|
| 1 | Node is small, goal-critical, or usage is below 90%. | **Keep as-is.** |
| 2 | Multiple small, related nodes exist. | **Merge** via `merge_context_nodes`. |
| 3 | Node is irrelevant to the current goal. | **Purge** via `purge_context_nodes`. |
| 4 | Tombstone accumulation is high. | **Trigger compaction event** (Section 6.3). |
| 5 | Shadow store exceeds its budget. | **Evict non-dirty files** with oldest access. |

---

## 9. Example Workflow

> **Task:** Analyse a codebase, identify a bug in the authentication middleware, and submit a fix.

**Step 1 — Discovery:**
AI calls `list_files` and `read_file` on key entry points. `read_file` returns pointers (Tier 3); file contents load into VFS. Cache prefix grows; no break.

**Step 2 — Persistent State:**
AI creates a context node with `keep_alive: true`:
`"Project: Node API, MVC pattern. Bug reported in auth middleware — tokens expire immediately."` (52 tokens).

**Step 3 — Targeted Analysis:**
AI calls `materialise_file` for `src/auth/middleware.py` (estimated 3,800 tokens). Status line shows 22% usage. System permits it. Content appends to Tier 2.

**Step 4 — Bug Identification:**
AI reads the materialised content and identifies the issue: `jwt.decode` is called without specifying `algorithms`, causing a version-specific failure. AI creates a context node:
`"Root cause: jwt.decode in middleware.py:47 missing 'algorithms' param. Fix: add ['HS256']."` (48 tokens).

**Step 5 — Fix Application:**
AI calls `edit_file` with a targeted patch. Shadow store updates; confirmation appends to Tier 2 (120 tokens). File is now `dirty: true` in VFS.

**Step 6 — Verification:**
AI calls `delegate_task` to run the test suite:
```json
{
  "tool": "delegate_task",
  "parameters": {
    "goal": "Run auth test suite and report failures",
    "scope": ["tests/auth/"],
    "constraints": "Report pass/fail counts and any error messages."
  }
}
```
Sub-agent runs tests, returns: `"All 12 auth tests pass. No failures."` Orchestrator appends this to Tier 2.

**Step 7 — Capacity Pressure (Hypothetical):**
Later in the session, AI requests a large search. Forecast shows 92% utilisation; system denies it.

1. AI runs `list_context_summary`.
2. Identifies three nodes from earlier research now irrelevant.
3. No goal-critical data found; purges directly.
4. Two tombstoned nodes from a prior merge are present.
5. AI triggers compaction. Tombstones deleted. Cache miss this cycle; accepted.
6. Freed capacity brings utilisation to 71%.
7. AI retries the search and succeeds.

---

## 10. Summary of Invariants

| Rule | Enforced By |
|------|-------------|
| Tier 1 and Tier 2 are append-only. | Architecture constraint. |
| Tier 3 is rebuilt every cycle. | Architecture constraint. |
| File contents never enter context without explicit `materialise_file`. | VFS design. |
| Node payloads never enter context. | No `expand_context_node` tool exists. |
| Tombstones are cleaned only during compaction events. | Compaction trigger logic. |
| Compaction is triggered, not automatic. | Threshold-based gating. |
| Sub-agent results are summaries only. | Delegation contract. |

**Core principle:** The context window is a curated, append-only log. All volatility is isolated to Tier 3. File system state lives in the shadow store. Sub-tasks run in disposable contexts. The result is sustained cache hit rates above 80% across sessions of 100+ cycles.
