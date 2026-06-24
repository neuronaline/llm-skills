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

### 1.1 Concurrency Constraint

When the AI issues parallel tool calls, responses may complete in non-deterministic order. The system enforces:

- **Tier 2 ordering:** Parallel tool responses are appended to Tier 2 in completion order, not invocation order. This introduces no cache penalty; the prefix remains append-only in either ordering.
- **Write lock:** Parallel `edit_file` calls targeting the same file path are forbidden. The second invocation is queued or rejected until the first completes.
- **Shadow store consistency:** Concurrent `read_file` and `edit_file` on the same path is allowed; the `edit_file` applies atomically, and subsequent `read_file` calls see the post-patch state.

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

**Cache note:** Once materialised, the content stays in Tier 2 permanently (append-only). If the file is later edited, the shadow store updates and `dirty` is set. To prevent double token waste—where both the old and new version occupy Tier 2—the system automatically inserts an **invalidation marker** (`[INVALIDATED: src/auth/middleware.py]`) after the edit confirmation. The AI treats invalidated Tier 2 materialisations as stale and ignores them. Re-materialisation is still available when the AI needs to re-examine the full file content.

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
  "new_hash": "e5f6g7h8",
  "snippet_after": "    try:\n        user = jwt.decode(token, SECRET, algorithms=['HS256'])\n    except jwt.InvalidTokenError:\n        return None"
}
```

**Behaviour:**
1. Retrieves current content from shadow store.
2. Applies patch. If patch fails (context mismatch), returns error with current content preview for retry.
3. Writes patched content to disk atomically (temp file + rename). If disk write fails, the patch is rolled back and an error is returned.
4. Updates shadow store with new content. Sets `dirty: true`.
5. Appends confirmation to Tier 2, including a `snippet_after` of the patched region so the AI can verify correct indentation and placement without a separate `materialise_file` call. Full file content is not injected.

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

#### `list_files`

Lists files in a directory with lightweight metadata. Does not inject file contents into context.

**Input:**
```json
{ "path": "src/", "recursive": false }
```

**Output (Tier 3 pointer):**
```json
{
  "entries": [
    { "path": "src/auth/middleware.py", "type": "file", "lines": 412, "tokens_estimate": 3800 },
    { "path": "src/auth/routes.py", "type": "file", "lines": 89, "tokens_estimate": 720 }
  ],
  "total": 2
}
```

**Behaviour:** Returns directory structure without consuming token budget on file contents. Use before `read_file` to confirm file existence and rough size.

### 2.4 VFS Eviction & Crash Recovery

Shadow store has a separate token budget (typically 50% of context limit). When exceeded:

1. Evict files with `dirty: false` and oldest `last_access`.
2. Files with `dirty: true` indicate that the shadow store content is newer than the last Tier 2 materialisation. These files may still be evicted if the budget is critically exceeded, since `edit_file` commits to disk atomically (see Section 2.3) and the content can be recovered.
3. Evicted files can be re-read from disk if needed.

**Dirty flag semantics:** `dirty: true` means the Tier 2 materialised copy (if any) is stale relative to the shadow store. It no longer means "unwritten to disk", since `edit_file` performs atomic disk writes immediately. The dirty flag is a cache-coherence indicator, not a data-loss risk.

**Crash recovery:** Shadow store is in-memory and lost on crash. However, because `edit_file` writes to disk atomically before acknowledging the patch, no file modifications are lost. On restart, the shadow store repopulates from disk on demand.

This eviction does not affect the context window or cache; it only clears the shadow store.

---

## 3. Memory Layers

### 3.1 Ephemeral History (Default)

All tool outputs — file pointers, search results, edit confirmations, web search snippets — append to Tier 2 automatically. This keeps the AI aware of prior results without extra steps. The content is part of the cache prefix, not a persistent memory store.

- **Rule:** Everything stays ephemeral unless explicitly promoted to a Context Node.
- **Scope:** Visible across cycles within the same session.
- **Cache behaviour:** Append-only; never breaks existing cache.

**Exception — Memory management tools are ephemeral:** Calls to `purge_context_nodes`, `merge_context_nodes`, and `list_context_summary` are executed but their tool call/response pairs are **silently pruned from conversation history** after processing (ephemeral flag = true). They are never appended to Tier 2. This prevents the "log poisoning" problem where cleanup operations themselves consume more tokens than they free.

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

Set `keep_alive: true` **ONLY IF** at least one of the following holds:

- The result contains a decision or architectural conclusion that will guide future cycles.
- The result contains non-reproducible data (e.g., user-provided input, API response that may change, runtime output from a crashed sub-agent).
- The result will be specifically referenced in a later cycle by node ID.

Do **not** set `keep_alive: true` for: routine file pointers, standard edit confirmations, reproducible search results, or any data the AI can regenerate with a fresh tool call.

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
| `summary`     | string   | Fact-dense abstract (soft limit 50, hard limit 100 tokens). Rendered in Tier 3. Must answer: *"If this is the only node I can read, what key facts must I know?"* |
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

Lightweight audit of all nodes without loading full payloads. Supports pagination to avoid bloating Tier 3 on its own.

**Input:** `sort_by` — `timestamp` (default) or `token_count`. `limit` — max entries to return (default 10, max 50). `offset` — number of entries to skip (default 0).

**Output:**
```json
{
  "nodes": [
    { "node_id": "uuid", "summary": "short abstract", "token_count": 1200, "timestamp": "ISO-8601" }
  ],
  "total": 42,
  "limit": 10,
  "offset": 0
}
```

### 5.2 `merge_context_nodes`

Combine related nodes into one denser record.

**Input:**
```json
{
  "nodes": ["uuid1", "uuid2"],
  "new_summary": "Condensed summary covering all merged nodes (soft limit 50, hard limit 100 tokens)"
}
```

**Behaviour:** Source payloads are concatenated into a new node. Sources are tombstoned (hidden from rendering, retained in store). The new node inherits the current timestamp at merge time (not the earliest source timestamp), reflecting when the merge actually occurred. Tombstones are physically deleted during the next compaction event.

### 5.3 `purge_context_nodes`

Permanently remove specified nodes.

**Input:**
```json
{
  "nodes": ["uuid1", "uuid2"],
  "reason": "shared description for the batch (optional)"
}
```

**Summarisation Rule:** If a node contains goal-critical data (facts, figures, decisions needed later), extract and condense the key content (soft limit 50, hard limit 100 tokens) into a new node or append to a related existing node before purging. If the node is entirely irrelevant, delete directly without summarisation.

---

## 6. Token Management Protocol

### 6.1 Dynamic Status Line

Every cycle receives telemetry in the Tier 3 header:

> **Status:** Context: 42,100 / 128,000 (32%) | Buffer: 85,900 | Nodes: 4 active, 2 tombstoned | VFS: 12 files, 18,400 tokens, 2 dirty

### 6.2 Pre-Execution Check

Before any tool call that could return a large result, the system estimates worst-case cost.

**Decision:**
- If `current_usage + estimated_cost > 92% of total limit`, the operation is **hard-rejected**.
- The AI receives a warning and must purge nodes, narrow query scope, materialise fewer files, or split the task.

### 6.3 Compaction Events

Compaction is a controlled cache-break operation that cleans up tombstoned nodes. Triggered only when:

- Tombstone count exceeds 15, **or**
- Token usage exceeds 85%, **or**
- User explicitly requests cleanup.

During compaction:
1. All tombstoned nodes are physically deleted from the store.
2. The AI may merge low-value nodes to reduce Tier 3 footprint.
3. This cycle incurs a cache miss on Tier 2. Acceptable cost for long-term stability.

After compaction, the cache stabilises and subsequent cycles resume normal hit rates.

### 6.4 Tier 2 Hard Limit & Context Pruning

Tier 2 is append-only but not infinite. Without a hard ceiling, long-running sessions inevitably exhaust the context window (OOM risk). The system enforces:

- **Hard limit:** Tier 2 must not exceed **80%** of the total context window.
- **Threshold cascade:** Compaction fires at 85%, hard rejection fires at 92%, and Tier 2 pruning fires at 80%. These thresholds are staggered so the system never handles two crises at once.

When Tier 2 approaches the 80% ceiling:

1. The system identifies the oldest materialised file contents and the oldest conversation history blocks in Tier 2.
2. These entries are identified as pruning candidates by the system. The AI is prompted to summarise them into Context Nodes via `merge_context_nodes` or new node creation. The AI performs the summarisation; the system only enforces removal after summarisation is confirmed. If the AI fails to produce a summary within the cycle (e.g., token budget exhausted), the system prunes the entries without summarisation as a lossy fallback and logs a warning.
3. An invalidation marker is left in Tier 2 noting the pruning event so the AI is aware of the context gap.
4. This is a **Context Reset** event: the AI is notified that older Tier 2 content has been pruned. Subsequent cycles experience a cache miss on the pruned prefix, but this is preferable to an OOM crash.

The pruning is lossy by design — summarised content is condensed, not preserved verbatim. If the AI later needs the exact original content, it must re-run the relevant tool calls (e.g., re-materialise files, re-execute searches). This trade-off is acceptable because the alternative is session failure.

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

**Orchestrator rules:**

- **Read-only sub-tasks:** Trust the summary. Re-verification defeats the purpose of context offloading.
- **Write sub-tasks (sub-agent performed `edit_file`):** The orchestrator must verify the result. Call `read_file` on each modified path, compare the returned hash against the hash reported in the sub-agent summary. If hashes match, trust the write. If mismatched or missing, flag for manual resolution.
- **Failure handling:** If a sub-agent times out, returns an error, or produces no response, the orchestrator must treat the sub-task as failed. Do not assume success or partial completion. Re-delegate the task to a fresh sub-agent instance, or fall back to executing the task in the orchestrator's own context if delegation overhead is too high.
- **No response (silent crash):** If the sub-agent produces no output within the timeout window, treat the delegation as failed. All file modifications from the crashed sub-agent are discarded; only the orchestrator's `edit_file` calls persist.

---

## 8. Memory Cleanup & Eviction

### 8.1 Goal-Driven Eviction Criteria

When cleanup is necessary, evaluate candidates in this priority order:

1. **Goal Alignment:** Nodes unrelated to the current task are primary targets.
2. **Recency of Access:** Nodes never referenced since creation are low-value.
3. **Dependency Links:** Orphaned nodes (unreferenced by others) are candidates.
4. **VFS Staleness:** Shadow files with `dirty: false` and old `last_access` can be evicted from the shadow store (does not affect context).

**Stopping Condition:** Stop once recovered tokens bring usage below 85%. Evict the minimum necessary.

### 8.2 Decision Tree

| Step | Condition | Action |
|------|-----------|--------|
| 1 | Node is small, goal-critical, or usage is below 85%. | **Keep as-is.** |
| 2 | Multiple small, related nodes exist. | **Merge** via `merge_context_nodes`. |
| 3 | Node is irrelevant to the current goal. | **Purge** via `purge_context_nodes`. |
| 4 | Tombstone accumulation is high. | **Trigger compaction event** (Section 6.3). |
| 5 | Shadow store exceeds its budget. | **Evict files** with oldest `last_access`. Dirty files are included; see Section 2.4 for dirty flag semantics. |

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
| Compaction is threshold-triggered (automatic at limits) or user-initiated. | Section 6.3 trigger logic. |
| Sub-agent results are summaries only. | Delegation contract. |

**Core principle:** The context window is a curated, append-only log. All volatility is isolated to Tier 3. File system state lives in the shadow store. Sub-tasks run in disposable contexts. The result is sustained cache hit rates above 80% across sessions of 100+ cycles.
