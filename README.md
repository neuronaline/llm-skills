# AI Memory and Context Management

**Cache-Optimised Framework for Long-Running, Token-Efficient Operations**

## 1. Three-Tier Prefix Architecture

The system organises context into strict layers to maximise LLM cache hits. Order is non-negotiable.

```text
┌─────────────────────────────────────────────────┐
│ TIER 1 — STATIC (Permanent cache)               │
│ System prompt, tool schemas, project constants  │
│ cache_control: ephemeral                        │
├─────────────────────────────────────────────────┤
│ TIER 2 — DEFAULT MEMORY (Partial cache hit)     │
│ Conversation history, tool outputs, summaries   │
│ Every entry has a unique ID (e.g., [msg_01])    │
│ Append-only unless explicitly purged/compacted  │
├─────────────────────────────────────────────────┤
│ TIER 3 — VOLATILE (No cache)                    │
│ Status telemetry and dynamic warnings           │
│ Rebuilt every cycle                             │
└─────────────────────────────────────────────────┘
```

**Cache invariant:** Tier 1 and Tier 2 content is inherently append-only. All passive mutations happen in Tier 3. This ensures the cached prefix grows monotonically. *Exception:* Deliberate physical deletion via `purge` or `compact_context` tools breaks the cache for one cycle but permanently reduces token bloat.

### 1.1 Concurrency Constraint

When the AI issues parallel tool calls, responses may complete in non-deterministic order. The system enforces:

* **Tier 2 ordering:** Parallel tool responses are appended to Tier 2 in completion order, not invocation order.

## 2. ID-Based Default Memory

### 2.1 Universal Retention

Everything stays in memory by default. All user messages, AI responses, and tool outputs inherently append to Tier 2.

### 2.2 Native ID System

To manage this accumulating memory seamlessly, every single block in Tier 2 is assigned a unique, visible ID by the system before injection.

**Example Tier 2 Stream:**

```text
[msg_104] User: Find the auth errors in the logs.
[tool_call_105] AI -> web_search_agent: { ... }
[tool_res_106] System: Sub-agent report ...
```

The AI explicitly references these IDs to manage its memory footprint.

## 3. Context Management Toolset

Memory is managed proactively by the AI using two distinct tools, depending on the severity of the context bloat.

### 3.1 The `purge` Tool (Surgical Cleanup)

Permanently removes specific IDs from the Tier 2 context window and optionally replaces them with a dense summary.

**Input:**

```json
{
  "ids": ["msg_104", "tool_call_105", "tool_res_106"],
  "summary": "User requested auth log analysis. Sub-agent found 3 timeout errors related to Redis."
}
```

**Usage Philosophy:**
The AI should use this tool when a specific sub-task is completed, when large chunks of token-heavy but irrelevant data are present, or when a dead-end path needs to be cleared.

**Cache Warning:** Purging physically modifies the historical prefix, triggering a mandatory cache miss. Therefore, the AI should only use `purge` when the token savings significantly outweigh the temporary cost of rebuilding the cache. It is highly recommended, but ultimately at the AI's discretion.

### 3.2 The `compact_context` Tool (Full Reset)

When the session is extremely long and the context window is nearing its absolute hard limit, surgical purges are no longer sufficient. This tool performs a complete state reset without losing vital project knowledge.

**The 4-Step Compaction Flow:**

1. **Initiation:** This can be triggered in two ways:
* **By the AI:** Detects critical token limits or severe context bloat and decides to reset.
* **By the User (UI Trigger):** The user manually initiates a reset from the interface (e.g., when switching to a completely new topic but needing to retain general context).
    
*In both cases, a `resume_instruction` is provided (e.g., "We were about to fix the Redis timeout in auth.py. Start by inspecting the retry logic.").*

2. **Background LLM Call:** The system pauses the main orchestrator and makes a separate LLM call. This background process analyses the entire conversation history and generates a dense `CompactedState` JSON. This JSON captures:
* Project summary & established context.
* Key decisions made so far.
* Completed vs. current tasks.
* Active blockers or errors.
* Affected files/components.

3. **History Wipe & Injection:** The system permanently wipes the current conversation history (Tier 2). It then injects the generated `CompactedState` JSON followed by the `resume_instruction` as the new, ultra-lean Tier 2 baseline.

4. **Resumption:** The AI resumes its work seamlessly, behaving as if there was no interruption, guided by the fresh state and the new instructions.

## 4. Web Intelligence & Summarized Fetch

The main orchestrator AI does not have direct access to raw web browsing or HTML fetching. Raw web data is notoriously token-heavy. Instead, web interactions are delegated to specialised sub-agents.

**Crucial Rule:** There are no token limits on the outputs returned by these sub-agents. Because the orchestrator avoids reading raw HTML, any synthesized report generated by a sub-agent is considered high-value intelligence.

### 4.1 `web_search_agent`

Spawns a sub-agent to search the web, read multiple pages, and return a synthesized answer.

**Input:**

```json
{
  "query": "Latest React 18 concurrent rendering best practices",
  "focus": "Look specifically for performance impacts in large lists."
}
```

*(Note: `focus` is optional but highly recommended to guide the sub-agent. If omitted, the sub-agent returns a free-format, general summary).*

### 4.2 `summarized_fetch`

When the AI already has a specific URL, it uses this tool to extract meaning rather than raw markup.

**Input:**

```json
{
  "url": "https://api.example.com/v2/docs",
  "focus": "Extract the authentication headers required for the /users endpoint."
}
```

**Behaviour:** A sub-agent fetches the raw HTML/text, processes it according to the requested `focus`, and returns a clean, concise markdown summary directly to the orchestrator's Tier 2.

## 5. Sub-Task Delegation

For complex, multi-step tasks, the AI uses `delegate_task` to keep its own context clean.

**Input:**

```json
{
  "tool": "delegate_task",
  "parameters": {
    "goal": "Refactor the authentication module to use async/await",
    "constraints": "Maintain backward compatibility."
  }
}
```

**Delegation Rules:**

* The sub-agent runs in total isolation.
* Upon completion, it returns a free-form, detailed summary of its actions, findings, and any modified systems.
* This summary is appended directly to the orchestrator's Tier 2.

## 6. Token Management & Telemetry

### 6.1 Dynamic Status Line

Tier 3 displays essential telemetry, rebuilt every cycle to keep the AI aware of its limits:

```text
Status: Context: 112,000 / 128,000 (87%) | System Status: Optimal
```

### 6.2 Pre-Execution Warnings

Before any tool call, the AI monitors its usage:

* **Warning Threshold (80%):** If context hits 80%, the system warns the AI. The AI should consider using `purge` on old IDs or prepare for a `compact_context` reset.
* **Critical Limit:** The responsibility of keeping the context functional rests entirely on the AI's usage of its memory management tools.
