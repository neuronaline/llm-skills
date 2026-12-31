# Design

[← Back to README](README.md)

**Contents:** [Tiers](#tiers) · [Entries and IDs](#entries-and-ids) · [Archive](#archive) · [Memory tools](#memory-tools) · [Cost of a purge](#cost-of-a-purge) · [Context budget](#context-budget) · [Sub-agents](#sub-agents) · [Untrusted content](#untrusted-content) · [Agent loop](#agent-loop) · [Configuration](#configuration) · [Provider notes](#provider-notes) · [Benchmark plan](#benchmark-plan) · [Sources](#sources)

## Tiers

| Tier | Contents | Behaviour |
| --- | --- | --- |
| 1 · Static | System prompt, tool schemas, project constants | Fixed for the session |
| 2 · Default memory | Messages, tool outputs, summaries | Append-only, except through `purge` and `compact_context` |
| 3 · Volatile | Status line, warnings, maintenance outcomes | Applies to the current turn only |

**Cache invariant:** between maintenance operations, the prefix formed by Tiers 1 and 2 only grows.

- The order is fixed. Tier 3 comes after the last cache breakpoint and after any tool results.
- Tier 3 contains only values produced by the orchestrator, never text from tools or web pages.
- Tool schemas, tool choice, reasoning settings and output format stay the same during a session. Changing them can invalidate the cache. The orchestrator rejects disallowed calls in code instead.
- Results of parallel calls are ordered by completion and added to Tier 2 in one step, before the next model call. A failed call stores its error as its result.

## Entries and IDs

Everything is kept by default. The orchestrator gives every Tier 2 entry an ID.

| Prefix | Entry |
| --- | --- |
| `msg` | User or AI message |
| `tool_call`, `tool_res` | Tool call and its result |
| `sum` | Marker left by `purge` |
| `state` | Baseline created by `compact_context` |

**AI replies are stored exactly as returned.** Their IDs are shown on the next user-side entry instead:

```text
[msg_104] User: Find the auth errors in the logs.
[tool_res_107 for tool_call_106, after msg_105] Sub-agent report ...
```

- Numbers come from one session-wide counter and are never reused. They identify entries but do not guarantee order.
- The orchestrator also records each entry's author, token count, trust label and linked entries.
- IDs are resolved from this record, never by parsing text. A fake label in a web page has no effect.
- If a reply still begins with an imitated label, it is hidden from the user but not edited in storage.

## Archive

The archive is session-scoped storage outside the context window. It receives removed entries, results above their size cap, and user messages that do not fit.

Content is archived before it leaves Tier 2. If the archive write fails, Tier 2 stays unchanged.

Purging is not erasure. Sensitive data that must be destroyed has to be deleted from the archive separately.

## Memory Tools

`purge` and `compact_context` are **maintenance calls**:

- **They run alone.** If a reply mixes one with other tool calls, the maintenance call returns an error and the others run normally.
- **They leave no trace of their own.** The reply containing the call is not stored or shown to the user. Tier 3 reports the outcome on the next cycle.
- **They are atomic.** Either the whole change is applied or nothing changes.

### `purge`

Removes entries and leaves one `sum` marker at the position of the earliest one.

```json
{
  "ids": ["msg_104", "tool_call_105", "tool_res_106"],
  "summary": "User requested auth log analysis. Sub-agent found 3 timeout errors related to Redis."
}
```

`summary` is optional. Without it, the marker only lists the removed IDs. Use `purge` when a sub-task is finished, a large output is no longer needed, or a dead end should be cleared.

The orchestrator enforces these rules:

- A tool call and its result are removed together. If the AI names only one, the other is included and reported.
- The remaining history must be valid for the provider.
- An unknown ID rejects the whole call.
- Removing a user message requires a summary.
- `state` entries cannot be purged.
- If any removed entry is untrusted, the marker is untrusted too.

The AI must not purge a user message that contains a standing instruction.

### `recall`

Adds an archived entry to the end of Tier 2. The existing prefix does not change.

```json
{ "id": "tool_res_106", "offset_tokens": 0, "max_result_tokens": 2000 }
```

Only `id` is required. The result includes the source ID, total size and next offset. It keeps its trust label and counts against the budget.

### `compact_context`

Replaces the whole history when individual purges are no longer enough. The AI can call it, or the user can trigger it from the interface.

```json
{ "resume_instruction": "We were about to fix the Redis timeout in auth.py. Start by inspecting the retry logic." }
```

`resume_instruction` is required from the AI and optional for the user. If it is missing, the AI waits for the next user message.

1. **Pause.** No new operations start. Running ones finish or are cancelled, and their results are stored.
2. **Archive.** The full Tier 2 history is saved.
3. **Generate.** A separate LLM call receives the same prefix and settings, with the compaction request added at the end. This lets it reuse the cache. The request tells the model not to call tools.
4. **Validate.** The result is checked in code. After one failed retry, compaction stops and the old history stays in place.
5. **Swap.** The new baseline replaces Tier 2 in one step.

**New baseline, in order:**

1. The verified user constraints, sent as user text
2. The rest of the `CompactedState`
3. The most recent complete turns, with their text and tool calls unchanged, up to a token cap
4. The `resume_instruction`

When the recent turns exceed the cap, the oldest are dropped first.

```json
{
  "schema_version": 1,
  "project_summary": "Migrating the authentication module to async/await.",
  "user_constraints": [{ "id": "msg_003", "quote": "Maintain backward compatibility." }],
  "retired_constraints": [],
  "decisions": [
    {
      "decision": "Keep the synchronous wrapper.",
      "reason": "Existing callers depend on it.",
      "refs": ["msg_041"]
    }
  ],
  "tasks": {
    "completed": ["Converted the session store."],
    "current": ["Fix the Redis timeout in auth.py."]
  },
  "blockers": ["Three Redis timeouts found in the auth logs."],
  "affected_files": ["auth.py"],
  "archive_refs": [{ "id": "tool_res_106", "note": "Full auth log analysis." }],
  "pending_operations": []
}
```

All fields are required, and lists may be empty. The orchestrator fills in `pending_operations`. Validation checks that:

- the output matches the schema and its token cap
- every ID exists
- every `quote` is an exact copy of text from a message written by the user, so text from a web page cannot become a user constraint
- every earlier constraint is carried over, or listed in `retired_constraints` with the message that withdrew it: `{ "id": "msg_003", "withdrawn_by": "msg_212" }`
- the new context is below the Warning threshold

Validation proves that quotes are real, not that the summary is complete. The archive and recent turns are there for what it misses.

## Cost of a Purge

Prompt caches match an exact prefix. Changing an entry invalidates that entry and everything after it, so removing recent content is cheap and removing old content is expensive.

```text
break-even turns ≈ ((w − r) / r) × (T + U) / (S − U)

w = cache write multiplier     S = tokens removed
r = cache read multiplier      U = tokens in the summary
                               T = Tier 2 tokens kept after the removal point
```

| Write | Read | Factor `(w − r) / r` |
| --- | --- | --- |
| 1 | 0.1 | 9 |
| 1.25 | 0.1 | 11.5 |
| 1.25 | 0.05 | 24 |
| 1.25 | 0.025 | 49 |
| 2 | 0.05 | 39 |

With a factor of 24 and no summary, removing 20,000 tokens that have 5,000 tokens after them pays off in about 6 turns. With 80,000 tokens after them, it takes about 96.

The formula assumes a warm cache that is reused up to the removal point. It covers input cost only. A purge can still be right when it frees needed space or removes misleading content.

- Combine several removals into one `purge` call.
- The cheapest moment to purge is after the cache has expired, for example after a long pause, because the prefix has to be rebuilt anyway.

## Context Budget

The orchestrator checks that every operation fits before it starts. It can block an operation, but it never removes or summarises Tier 2 on its own initiative.

```text
usable_limit =
    context_limit
    - reserved_completion_tokens
    - protocol_overhead_tokens
    - safety_margin_tokens
    - maintenance_reserve_tokens

available_tokens =
    usable_limit
    - current_context_tokens
    - tokens_reserved_by_running_operations
```

**The maintenance reserve prevents a deadlock.** Normal operations cannot use it, so there is room for a `purge` call or a compaction even when the context is full. It must cover the compaction request plus the largest allowed output of that call, including any reasoning tokens.

Tier 3 reports the current state:

```text
Context: 88,400 / 104,000 usable (85%) | Status: Warning
Largest entries: tool_res_106 (12,400 tokens, purge pays off in ~8 turns)
                 tool_res_061 (9,800 tokens, purge pays off in ~127 turns)
Last maintenance: purge removed 3 entries, freed 6,200 tokens
```

| Level | Usage of usable limit | Effect |
| --- | --- | --- |
| Optimal | Below 80% | No restrictions beyond the budget check |
| Warning | From 80% | The AI should avoid unnecessary growth and consider `purge` |
| High Risk | From 90% | Default result caps are halved |
| Critical | From 95% | Operations reserving more than 1,000 tokens are blocked |
| Over Limit | Above 100% | Only `purge` and `compact_context` are accepted |

**Reservations.** Every operation has a result cap, reserved in full before it starts. Parallel calls are reserved in invocation order. Those that do not fit are blocked, and the rest run.

**Oversized content.** A result above its cap is archived in full, with a reference in Tier 2. A user message that does not fit is archived, and Tier 2 keeps its opening part and a reference.

**Over Limit.** A reply can push usage above 100%, because replies have their own reserve. The next call then accepts only maintenance. Any other reply is discarded.

**Escalation.** Two failed maintenance attempts in a row trigger escalation. Over the limit, a purge that frees too little space also counts as failed. If `auto_compact` is on, the orchestrator starts a compaction. If not, it asks the user. If compaction is declined or fails, the session stops with its history intact and the user is told why.

### Blocked operations

A blocked operation has not started, so it has no side effects.

```json
{
  "status": "context_budget_exceeded",
  "pending_operation_id": "op_1842",
  "current_context_tokens": 88400,
  "reserved_result_tokens": 20000,
  "available_operation_tokens": 15600,
  "required_action": "purge_or_compact"
}
```

`required_action` is `reduce_scope` when the operation would not fit even with an empty Tier 2.

`resume_operation` runs a blocked operation with its original parameters. The result cap can be lowered.

```json
{ "operation_id": "op_1842", "max_result_tokens": 8000 }
```

The budget is checked again. Each operation runs at most once, survives compaction while pending, and never resumes automatically.

## Sub-Agents

The orchestrator has no direct access to raw web pages. It delegates web access and long tasks to sub-agents.

| Tool | Required | Optional |
| --- | --- | --- |
| `web_search_agent` | `query` | `focus`, `max_result_tokens` |
| `summarized_fetch` | `url`, `focus` | `max_result_tokens` |
| `delegate_task` | `goal` | `constraints`, `context`, `max_result_tokens` |

```json
{
  "goal": "Refactor the authentication module to use async/await",
  "constraints": "Maintain backward compatibility.",
  "context": "The module is auth.py. Existing callers use the synchronous API.",
  "max_result_tokens": 4000
}
```

- A sub-agent sees only its input, so user constraints that affect the task must be passed on.
- Sub-agents that may change the same files run one after another or in separate workspaces.

### Result envelope

```json
{
  "status": "completed",
  "trust": "untrusted",
  "summary": "The /users endpoint requires a bearer token.",
  "findings": [
    {
      "finding": "Requests need an Authorization header.",
      "evidence": "Stated in the authentication section.",
      "confidence": "high",
      "source_ids": ["s1"]
    }
  ],
  "sources": [
    { "id": "s1", "url": "https://api.example.com/v2/docs", "title": "API documentation" }
  ],
  "actions_taken": [],
  "artifacts": [],
  "open_questions": [],
  "warnings": [],
  "agent_commentary": "Short free-form interpretation or recommendation."
}
```

- `status` and `summary` are always required. The orchestrator sets `trust`. `sources` and `source_ids` are required for web results.
- `status` is `completed`, `partial` or `failed`. A partial result lists what remains in `open_questions`. A failed one includes an `error` with a `code` and `message`.
- `confidence` is `high`, `medium` or `low`. It is the sub-agent's own judgement, not a verified score.
- Sub-agents may add fields such as `modified_files` or `tests_run`. Malformed output is archived and reported as `failed` with the code `invalid_envelope`.

If a result exceeds its cap, Tier 2 keeps only `status`, `trust`, `summary`, `error`, `open_questions`, `warnings` and a reference such as `"full_result": { "id": "tool_res_131", "tokens": 23500 }`. If that is still too large, it keeps `status`, `trust` and the reference.

## Untrusted Content

Web pages can contain text written to manipulate an AI, and summarising a page does not remove that risk.

- The orchestrator marks a result `untrusted` if the sub-agent read web pages or other outside content. The sub-agent cannot change the label.
- Untrusted text is delivered only inside tool results, never as system or plain user text. This includes `sum` and `state` entries based on it. The orchestrator can write the tool call and result itself to carry them.
- Labels persist through `purge`, `recall` and `compact_context`.
- Web sub-agents are read-only. They cannot change files, send messages or access secrets.

No known method prevents prompt injection completely. Actions with real consequences, such as sending data, deleting files or spending money, need a permission check in code or approval from the user.

## Agent Loop

```python
def run_turn(user_message):
    add_user_entry(user_message)              # oversized input goes to the archive
    failed_maintenance = 0

    while True:
        over_limit = context_tokens() > usable_limit
        tier3 = build_tier3(over_limit)
        reply = call_model(tier1, tier2, tier3)

        if is_single_maintenance_call(reply):
            # purge or compact_context. The reply is not stored.
            ok = apply_maintenance(reply) and context_tokens() <= usable_limit
        elif over_limit:
            ok = False                        # only maintenance is accepted here
        else:
            store(tier3, reply)               # reply unmodified; tier3 only if the provider needs it
            if not reply.tool_calls:
                return hide_imitated_label(reply.text)
            store(run_within_budget(reply.tool_calls))
            continue

        failed_maintenance = 0 if ok else failed_maintenance + 1
        if failed_maintenance == 2:
            escalate()                        # compact, ask the user, or stop
            failed_maintenance = 0
```

## Configuration

Example values for a 128,000-token context window. They are starting points, not measured optima.

| Setting | Example |
| --- | --- |
| `context_limit` | 128,000 |
| `reserved_completion_tokens` | 8,000 |
| `protocol_overhead_tokens` | 2,000 |
| `safety_margin_tokens` | 4,000 |
| `maintenance_reserve_tokens` | 10,000 |
| **`usable_limit`** | **104,000** |
| Warning / High Risk / Critical | 83,200 / 93,600 / 98,800 |
| Default `max_result_tokens` | 4,000 |
| `CompactedState` cap | 6,000 |
| Recent turns cap | 8,000 |
| `auto_compact` | Off |

Set the model's maximum output to `reserved_completion_tokens`, and on maintenance calls to an amount that fits the maintenance reserve. Reasoning models may need larger values for both. Take token counts from the provider's usage data or tokenizer. If they are estimates, increase the safety margin.

## Provider Notes

Checked against official documentation on 27 December 2026. Prices, limits and beta features change, so check them again before relying on them.

### Caching

| | Anthropic | OpenAI (GPT-5.6 and later) |
| --- | --- | --- |
| Lifetime | 5 minutes by default, 1 hour optional | 30 minutes by default, 12 hours optional |
| Write multiplier | 1.25 / 2 | 1.25 / 2.5 |
| Read multiplier | 0.1, 0.05 or 0.025, depending on the model | 0.1 or 0.05, depending on the model |
| Limit per request | 4 breakpoints | 4 cache writes in explicit mode |

On Anthropic:

- `ephemeral` is the name of the cache type. No cache is permanent.
- The lifetime restarts on each use and is measured from the start of the request. A sub-agent that runs longer than that lets the orchestrator's cache expire.
- Put one breakpoint at the end of Tier 1 and one at the end of Tier 2.
- Each breakpoint looks back over at most 20 positions for an earlier cache entry. After a purge deep in the history, place a breakpoint on the last unchanged entry.

### Claude models with preserved thinking

This applies to Claude Fable and Mythos 5.1 and 5.2, Opus and Sonnet 5.5 and 5.6, and Haiku 5.5. Each thinking block is tied to everything that came before it. If earlier content changes, the blocks after it become invalid, and the request can fail with a 400 error. Three parts of this design need special handling:

| Part | Problem | Handling |
| --- | --- | --- |
| Tier 3 | Removing last cycle's status line changes the history | Send it as a system message with `clear_at: "next_user_message"` and keep it in the stored history. Once cleared, the model no longer sees it and it costs no input tokens |
| `purge` | Thinking after the removal point becomes invalid | Set `prefix_mismatch_behavior: "drop_block"` for as long as the history contains those blocks. Also remove status messages left without the turns around them |
| `compact_context` | Thinking in the kept turns becomes invalid | Remove the thinking blocks from the kept turns |

- Purging therefore also costs Claude its earlier reasoning after that point. Purge rarely and in large steps.
- The turn-scoped message and `drop_block` settings each need a beta header. Sending `prefix_mismatch_behavior` with thinking turned off is an error.
- Claude Sonnet 5.5 may ignore a status message that follows every tool result. Send it only when the status level changes.

Anthropic also has server-side alternatives. Context editing clears old tool results without invalidating thinking, but it follows rules instead of selecting entries by ID. On-demand compaction can replace the generation step and accepts custom instructions, but its output has to be sent back unchanged.

### Tool results

On Anthropic, tool results must directly follow the reply that requested them. All results of a parallel batch belong in one user message, ahead of any text.

## Benchmark Plan

**Status: not yet measured.** The question is whether the framework finishes long tasks at least as reliably as a simpler agent, at a lower cost.

- **Compare** an append-only agent, a sliding-window agent and this framework, with the same model, tasks and base tools.
- **Use** at least three task types that exceed the context limit: multi-file coding, web research and a session with several topic changes. Run each at least five times per setup.
- **Measure** task success against criteria written beforehand, total cost including sub-agents and compaction, retention of early facts and user constraints, and the number of maintenance calls.
- **Record** the cache hit rate as `cache_read / (cache_read + cache_write + uncached_input)`. It means little without task success, because a bloated context can also have a high hit rate.
- **Report** medians and ranges with the model, date, prices, settings and raw usage logs.

## Sources

- Anthropic: [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Anthropic: [Prefix checks on thinking blocks](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks)
- Anthropic: [Change tools or instructions without failing the prefix check](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/change-tools-or-instructions)
- Anthropic: [Mid-conversation system messages](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages)
- Anthropic: [Compaction on demand](https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand)
- Anthropic: [Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing)
- Anthropic: [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
- OpenAI: [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- OWASP: [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
