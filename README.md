# LLM Skills

A small collection of prompts and skills for LLMs, in standard `SKILL.md` format.

| Skill | What it does | Use it when |
| --- | --- | --- |
| [memory-audit](skills/memory-audit/) | Audits and cleans up what a chat assistant remembers about you, with your approval | ChatGPT or Claude has stale, duplicate or guessed facts about you |
| [memory-context-management](skills/memory-context-management/) | Architecture for cache-friendly agent memory: tiered context, purge/recall/compaction, token budgets | You're building an agent harness that runs long sessions |

## Quick start: memory-audit

1. Open the **[plain prompt (raw text)](https://raw.githubusercontent.com/neuronaline/llm-skills/main/skills/memory-audit/prompt.md)** and copy the whole page (no frontmatter or markup).
2. Set `My language` at the top to your language and paste it into a new chat with memory on.
3. Reply with `apply all` or e.g. `all except 2`. Nothing changes without your approval.

Examples and notes: [`skills/memory-audit/README.md`](skills/memory-audit/README.md).

## Install as skills (`SKILL.md`)

```bash
git clone https://github.com/neuronaline/llm-skills.git
cd llm-skills

# Copy the folder(s) you need into personal skills (~/.claude/skills) or a project's .claude/skills:
mkdir -p ~/.claude/skills
cp -r skills/memory-audit ~/.claude/skills/
```

Or use the `skills` CLI (lets you pick skills interactively):

```bash
npx skills add neuronaline/llm-skills
```

## memory-context-management

- **Overview and example:** [`skills/memory-context-management/README.md`](skills/memory-context-management/README.md)
- **Full specification:** [`skills/memory-context-management/DESIGN.md`](skills/memory-context-management/DESIGN.md)
- **Agent skill file:** [`skills/memory-context-management/SKILL.md`](skills/memory-context-management/SKILL.md)

This is a design specification, not a reference implementation or a runtime prompt: tools like `purge` work only if your agent harness implements them. Benchmarks have not been run yet.

## License

MIT — see [LICENSE](LICENSE).
