[← All skills in llm-skills](../../README.md) · [Agent skill file (SKILL.md)](SKILL.md)

# AI Memory and Context Management

**A cache-optimised memory architecture for long-running LLM agents.**

Long agent sessions tend to fail in one of two ways. Either the context window fills up with stale tool output, or constant history rewriting destroys the prompt cache and drives up cost. This framework addresses both: history is append-only by default, the AI decides when something is worth removing, and everything it removes stays recoverable during the session.

> This is a design specification. It does not include a reference implementation or benchmark results.

## How It Works

```text
┌──────────────────────────────────────────────┐
│ TIER 1 · STATIC                              │
│ System prompt, tool schemas, constants       │
├──────────────────────────────────────────────┤
│ TIER 2 · DEFAULT MEMORY                      │   purge / compact    ┌─────────┐
│ Messages, tool outputs, summaries (with IDs) │ ───────────────────▶ │ ARCHIVE │
│                                              │ ◀─────────────────── │ on disk │
├──────────────────────────────────────────────┤        recall        └─────────┘
│ TIER 3 · VOLATILE                            │
│ Status line and warnings for this turn       │
└──────────────────────────────────────────────┘
```

Tiers 1 and 2 form the cached prefix. Status information that changes every cycle comes after it, so it never invalidates what comes before.

## Key Ideas

- **Keep by default.** Every entry has an ID, such as `msg_104`, that the AI can refer to.
- **Remove deliberately.** The AI clears finished work with `purge` and resets long sessions with `compact_context`.
- **Keep removals recoverable.** Removed entries go to an archive, and `recall` brings them back.
- **Delegate heavy reading.** Sub-agents handle web pages and multi-step tasks, then return a structured result with a size cap.
- **Always leave room to clean up.** Part of the context window is reserved for maintenance, so a full context can still be reduced.

## Tools

| Tool | Purpose |
| --- | --- |
| `purge` | Remove selected entries and leave a short summary in their place |
| `recall` | Read an archived entry back into context |
| `compact_context` | Replace the history with a validated, compacted state |
| `web_search_agent` | Search the web, read several pages, return a synthesised answer |
| `summarized_fetch` | Extract specific information from a known URL |
| `delegate_task` | Hand a multi-step task to an isolated sub-agent |
| `resume_operation` | Run an operation that was blocked for lack of space |

## Example

A finished sub-task takes up three entries:

```text
msg_104        User: Find the auth errors in the logs.
tool_call_105  AI -> delegate_task: { ... }
tool_res_106   Sub-agent report ...
```

The AI calls `purge`:

```json
{
  "ids": ["msg_104", "tool_call_105", "tool_res_106"],
  "summary": "User requested auth log analysis. Sub-agent found 3 timeout errors related to Redis."
}
```

One short entry remains. The originals can still be recalled by ID:

```text
[sum_107] (replaces msg_104, tool_call_105, tool_res_106) User requested auth log analysis. Sub-agent found 3 timeout errors related to Redis.
```

## Quick Start

To add this design to an existing agent, build it in this order:

1. The three tiers, entry IDs, the archive and the budget check
2. `purge` and `recall`
3. `compact_context`
4. Sub-agents

Before you start, read the [provider notes](DESIGN.md#provider-notes). Some models reject requests whose earlier history has changed, and need extra handling.

The full specification, including the agent loop and example settings, is in **[DESIGN.md](DESIGN.md)**.
