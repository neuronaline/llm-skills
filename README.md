# LLM Skills

A collection of prompts, skills and context/memory designs for LLMs and AI agents.

| Skill | What it is | Use it when | Where it runs |
| --- | --- | --- | --- |
| [memory-audit](skills/memory-audit/) | Ready-to-paste prompt + `SKILL.md` | You want to review and clean up what an AI assistant remembers about you | Chat assistants with memory (ChatGPT, Claude, etc.) |
| [memory-context-management](skills/memory-context-management/) | Architecture spec + `SKILL.md` | You are designing or building a long-running LLM agent harness with prompt caching, token budgets and context compaction | Agent orchestrator (your code) |

They solve different problems: **memory-audit** cleans up facts an assistant has stored *about you*; **memory-context-management** manages *a model's context window and history* during long agent sessions.

## How to use

### As a prompt

- **memory-audit:** Open [`skills/memory-audit/SKILL.md`](skills/memory-audit/SKILL.md), copy everything below the frontmatter (from `# Memory Audit and Cleanup` down), set **My language**, and paste it into a new chat with memory turned on. Detailed examples are in [`skills/memory-audit/README.md`](skills/memory-audit/README.md).
- **memory-context-management:** Read [`skills/memory-context-management/README.md`](skills/memory-context-management/README.md) for the overview and [`skills/memory-context-management/DESIGN.md`](skills/memory-context-management/DESIGN.md) for the full specification.

### As an Agent Skill (`SKILL.md`)

Each folder under `skills/` is a self-contained skill package. Copy the folder you want into your tool's skills directory, for example for Claude Code:

```bash
# Project-level (only this repo)
mkdir -p .claude/skills
cp -r skills/memory-audit .claude/skills/

# Or personal (all projects)
mkdir -p ~/.claude/skills
cp -r skills/memory-audit ~/.claude/skills/
```

Or install with the `skills` CLI, which discovers `skills/*/SKILL.md`:

```bash
npx skills add neuronaline/llm-skills
```

> **Note on `memory-context-management`:** This is a design specification for an orchestrator, not a runtime prompt and not a reference implementation. An AI tool loading its `SKILL.md` gets the architecture and rules to design or build with — tools like `purge` and `compact_context` only work if your agent harness implements them. No benchmark results are included yet; the benchmark plan is in `DESIGN.md`.

## Background

- `memory-context-management` was originally published as the standalone `ai-memory-context-management` repository. Its full specification is preserved verbatim in [`skills/memory-context-management/DESIGN.md`](skills/memory-context-management/DESIGN.md) (old root `DESIGN.md` links redirect there).
- `memory-audit` was merged here from [`neuronaline/memory-audit`](https://github.com/neuronaline/memory-audit) (now archived), with the prompt text unchanged.

## License

MIT — see [LICENSE](LICENSE).
