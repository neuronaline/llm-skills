# LLM Skills

Prompts, skills and context/memory designs for LLMs and AI agents.

**Which one do you need?**
- **"ChatGPT / Claude remembers old projects, stale facts or guesses about me."** → Use **[memory-audit](skills/memory-audit/)**. Paste one prompt into a chat, review the cleanup plan, approve.
- **"My agent's context window fills up on long tasks, or rewriting history breaks the prompt cache."** → Use **[memory-context-management](skills/memory-context-management/)**. A full architecture spec for building (or improving) an agent's memory system.

They solve different problems: **memory-audit** cleans up facts an assistant has stored *about you*; **memory-context-management** manages *a model's context window and history* during long agent sessions.

## Quick start

### 1. Use `memory-audit` as a prompt (no install, ~1 minute)

1. Open the **[plain prompt (raw text)](https://raw.githubusercontent.com/neuronaline/llm-skills/main/skills/memory-audit/prompt.md)** — it has no frontmatter or extra markup, so you can copy the whole page in one go. (File view: [`prompt.md`](skills/memory-audit/prompt.md).)
2. Change `**My language:** English` at the top to your language, then paste into a **new chat with memory turned on**.
3. Read the report, then reply e.g. `apply all` or `all except 2` — nothing changes without your approval.

Full walkthrough, sample output and safety notes: [`skills/memory-audit/README.md`](skills/memory-audit/README.md).

### 2. Use as Agent Skills (`SKILL.md`)

Works with Claude Code and other tools that load `SKILL.md` packages. From a local clone:

```bash
git clone https://github.com/neuronaline/llm-skills.git
cd llm-skills

# Personal skills (available in all Claude Code projects):
mkdir -p ~/.claude/skills
cp -r skills/memory-audit ~/.claude/skills/
# Also want the agent-memory design reference? Copy it the same way:
cp -r skills/memory-context-management ~/.claude/skills/

# Or install into a specific project's .claude/skills/ folder instead:
# cp -r skills/memory-audit /path/to/project/.claude/skills/
```

Prefer a CLI? The `skills` CLI discovers `skills/*/SKILL.md` and lets you pick which skill(s) to install interactively:

```bash
npx skills add neuronaline/llm-skills
```

## About `memory-context-management`

A cache-optimised memory architecture for long-running LLM agents: three-tier context, `purge` / `recall` / `compact_context` maintenance tools, token budgeting and sub-agent delegation.

- **Overview:** [`skills/memory-context-management/README.md`](skills/memory-context-management/README.md)
- **Full specification:** [`skills/memory-context-management/DESIGN.md`](skills/memory-context-management/DESIGN.md) (rules, schemas, validation, agent loop, provider notes)
- **Agent skill file:** [`skills/memory-context-management/SKILL.md`](skills/memory-context-management/SKILL.md)

> **Important:** This is a design specification, not a reference implementation or a runtime prompt. Tools like `purge` and `compact_context` only work if your agent harness implements them. Benchmarks have not been run yet (see the benchmark plan in `DESIGN.md`).

## Background

- `memory-context-management` was originally published as the standalone `ai-memory-context-management` repository. The old root `DESIGN.md` now links to its new location.
- `memory-audit` was merged here from [`neuronaline/memory-audit`](https://github.com/neuronaline/memory-audit). The prompt text is unchanged and also kept as a plain, frontmatter-free copy in [`skills/memory-audit/prompt.md`](skills/memory-audit/prompt.md).

## License

MIT — see [LICENSE](LICENSE).

<!-- Maintainer note: skills/memory-audit/prompt.md is the frontmatter-free copy of skills/memory-audit/SKILL.md. Keep both in sync when editing the prompt. -->
