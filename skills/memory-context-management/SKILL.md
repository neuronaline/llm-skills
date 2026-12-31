---
name: memory-context-management
description: Cache-optimised memory and context management architecture for long-running LLM agents — three-tier context, purge/recall/compact_context maintenance, token budgets, and sub-agent delegation. Use when designing or implementing an agent orchestrator, context window management, prompt-cache-friendly history compaction, or sub-agent result envelopes.
---

# AI Memory and Context Management (Design Skill)

**Purpose:** Design and implementation guide for a long-running agent orchestrator that keeps prompt caches warm while controlling context size.

> **Important:** This is an architecture specification, not a runtime prompt and not a reference implementation. Do **not** attempt to call `purge`, `recall` or `compact_context` yourself unless the host environment explicitly provides them as tools. Use this skill when designing, reviewing or coding an agent harness that implements them. Benchmarks are planned but not yet measured.

For the complete specification (schemas, validation rules, pseudocode, configuration, provider notes, sources), read **[DESIGN.md](DESIGN.md)** in this folder.

## Core Architecture

Three tiers, with Tiers 1 and 2 forming the cached prefix:

```text
TIER 1 · STATIC      System prompt, tool schemas, constants — fixed for the session
TIER 2 · DEFAULT     Messages, tool outputs, summaries (with IDs) — append-only except purge/compact_context
TIER 3 · VOLATILE    Status line and warnings for this turn — placed after the last cache breakpoint
                     (purge / compact_context move removed entries to an on-disk ARCHIVE; recall brings them back)
```

**Cache invariant:** Between maintenance operations, the prefix formed by Tiers 1 and 2 only grows.

- Tier 3 always comes after Tier 2 and after tool results; it contains only orchestrator-produced values, never tool or web text.
- Tool schemas, tool choice, reasoning settings and output format stay constant during a session. Reject disallowed tool calls in code instead.
- Parallel tool results are added to Tier 2 in one step, ordered by completion, before the next model call. A failed call stores its error as its result.

## Entries and IDs

- Keep everything by default. The orchestrator assigns monotonically increasing, never-reused IDs: `msg`, `tool_call`, `tool_res`, `sum` (purge marker), `state` (compaction baseline).
- Store AI replies exactly as returned; attach their IDs to the following user-side entry (e.g. `[tool_res_107 for tool_call_106, after msg_105]`).
- Resolve IDs from orchestrator metadata (author, token count, trust label, linked entries), **never** by parsing text labels — web pages can forge labels. Hide imitated labels in displayed text without editing storage.

## Archive

Session-scoped storage outside the context window. Receives removed entries, results above size caps, and oversized user messages.

- **Write to archive before removing from Tier 2.** If archive write fails, Tier 2 stays unchanged.
- Purging is not erasure: destroying sensitive data requires deleting it from the archive separately.

## Memory Tools

`purge` and `compact_context` are **maintenance calls**:
- Run **alone** (if mixed with other tool calls in one reply, the maintenance call errors and the others run).
- Leave **no trace of their own** (the reply containing the call is not stored; Tier 3 reports the outcome next cycle).
- Are **atomic** (all changes apply or none do).

| Tool | Behaviour and constraints |
| --- | --- |
| `purge` | `{ ids, summary? }` — removes entries and inserts one `sum` marker at the earliest removed position. Pair every `tool_call` with its `tool_res` automatically; reject whole call on unknown ID; require `summary` when removing a user message; never purge `state` entries; if any removed entry is untrusted, the `sum` marker is untrusted. AI must never purge a user message with a standing instruction. |
| `recall` | `{ id, offset_tokens?, max_result_tokens? }` — appends an archived entry to the **end** of Tier 2 (existing prefix unchanged). Keeps trust label and counts against budget. |
| `compact_context` | `{ resume_instruction }` (required from AI, optional from user) — replaces Tier 2 with a validated baseline in 5 steps: **Pause → Archive full Tier 2 → Generate (separate LLM call with same prefix to reuse cache, no tools) → Validate in code (max 1 retry, else keep old history) → Swap atomically.** |
| `web_search_agent` | `{ query, focus?, max_result_tokens? }` — read-only sub-agent searches and synthesises pages. |
| `summarized_fetch` | `{ url, focus, max_result_tokens? }` — read-only sub-agent extracts specific info from a URL. |
| `delegate_task` | `{ goal, constraints?, context?, max_result_tokens? }` — multi-step task in an isolated sub-agent. |
| `resume_operation` | `{ operation_id, max_result_tokens? }` — runs a previously budget-blocked operation once, after re-checking budget. Never auto-resumes. |

### New baseline after `compact_context` (in order)

1. Verified user constraints as user text
2. Rest of `CompactedState`
3. Most recent complete turns unchanged (text + tool calls), up to recent-turns token cap (drop oldest first)
4. `resume_instruction` (if absent, AI waits for next user message)

Validation checks: schema and token cap match; all IDs exist; **every `quote` in `user_constraints` is an exact substring of a real user message**; every prior constraint is carried over or listed in `retired_constraints` with `withdrawn_by`; total is below Warning threshold.

## Context Budget

```text
usable_limit = context_limit - reserved_completion_tokens - protocol_overhead_tokens
               - safety_margin_tokens - maintenance_reserve_tokens

available_tokens = usable_limit - current_context_tokens
                   - tokens_reserved_by_running_operations
```

- **Maintenance reserve** is never usable by normal operations; it guarantees space for `purge` or `compact_context` even at 100% (must cover compaction prompt + max output + reasoning tokens).
- Reserve each operation's `max_result_tokens` in full before starting (parallel calls reserved in invocation order; block ones that don't fit, run the rest).
- Oversized results are archived in full with a reference left in Tier 2.

| Level | Usage of usable limit | Effect |
| --- | --- | --- |
| Optimal | < 80% | Normal |
| Warning | ≥ 80% | Avoid growth, consider `purge` |
| High Risk | ≥ 90% | Default result caps halved |
| Critical | ≥ 95% | Operations reserving > 1,000 tokens blocked |
| Over Limit | > 100% | Only `purge` and `compact_context` accepted |

- Blocked operations have no side effects; return `{ status: "context_budget_exceeded", pending_operation_id, ..., required_action: "purge_or_compact" }` (or `"reduce_scope"` if it wouldn't fit with empty Tier 2).
- **Escalation:** 2 consecutive failed maintenance attempts → `auto_compact` (if enabled), ask the user, or stop cleanly with history intact if compaction fails/declined. Over limit, a purge freeing too little space also counts as failed.

## Cost of a Purge

Prompt caches match exact prefixes: removing old entries invalidates everything after them.

```text
break-even turns ≈ ((w − r) / r) × (T + U) / (S − U)
w = write multiplier, r = read multiplier, S = tokens removed,
T = Tier 2 tokens kept after removal point, U = summary tokens
```

- Combine several removals into **one** `purge` call.
- Purging recent entries is cheap; purging old entries with lots of history after them can take ~100 turns to pay off.
- Cheapest moment to purge is **after cache expiry** (e.g. after a long pause), since the prefix is rebuilt anyway.

## Sub-Agents and Untrusted Content

- Main agent has no direct raw web access; delegate web fetching and heavy multi-step work to sub-agents.
- Pass relevant user constraints explicitly in `constraints` (sub-agent sees only its input). Sub-agents modifying the same files run sequentially or in separate workspaces.
- Sub-agents return a structured envelope (`status`, `summary` always required; `trust` set by orchestrator, not sub-agent; `findings` with `confidence` and `source_ids`, `sources`, `open_questions`, etc.). Malformed output is archived and returned as `failed` / `invalid_envelope`.
- If over cap, Tier 2 keeps only `status`, `trust`, `summary`, `error`, `open_questions`, `warnings` and a `full_result` archive reference (or minimal fields + reference if still too large).
- Mark any result touching web/outside content **`untrusted`** in orchestrator code. Untrusted text appears **only inside tool results**, never as system/user text — including `sum`/`state` derived from it. Trust labels survive `purge`, `recall` and `compact_context`.
- Web sub-agents are strictly read-only. High-consequence actions (sending data, deleting files, spending money) need code-level permission checks or user approval.

## Provider Notes (summary — verify current docs before relying)

- **Anthropic caching:** default 5-min TTL (1h optional), write 1.25x/2x, read 0.1x/0.05x/0.025x, max 4 breakpoints. Place breakpoints at end of Tier 1 and end of Tier 2; breakpoints look back at most 20 positions, so after a deep purge put a breakpoint on the last unchanged entry.
- **Preserved thinking (Claude models with thinking tied to prefix):**
  - Tier 3: send as system message with `clear_at: "next_user_message"` and retain in stored history.
  - `purge`: set `prefix_mismatch_behavior: "drop_block"` while history contains thinking blocks (needs beta header; invalid if thinking is off). Purge rarely and in large steps.
  - `compact_context`: strip thinking blocks from kept recent turns.
- **Anthropic tool results:** must directly follow the assistant reply requesting them; all results of a parallel batch go in one user message ahead of text.
