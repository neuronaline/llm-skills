[← All skills in llm-skills](../../README.md)

# Memory Audit

AI assistants that remember you collect clutter over time: finished projects, duplicates, outdated facts, and guesses saved as if you had said them. The prompt in [SKILL.md](SKILL.md) makes the assistant review its own memory, then clean it up with your approval.

- **Asks before changing anything.** The prompt tells the assistant to show you a backup and a plan, then wait for your approval.
- **Easy to answer.** Questions explain themselves and come with a suggested answer.
- **No invented facts.** Entries can get shorter, never more than what you said.
- **Works without edit access too.** If the assistant cannot change its memory, it gives you lists to apply by hand.

## What the plan looks like

A made-up example:

```
Delete
1. "Has a job interview on 12 March": the date has passed.
2. "Asked for a banana bread recipe": one-off detail.

Rewrite
3. "Uses Python" + "Writes scripts in Python"
   → "Writes scripts in Python". Nothing is lost.

Ask
4. The entry says "learning Spanish", but it hasn't come up in months.
   Are you still learning it? (Suggestion: delete)

Entries: 24 before, 21 after (20 if you also delete 4)
```

## How to use

### Option A: Paste as a prompt (simplest)

1. Open the **[plain prompt (raw text)](https://raw.githubusercontent.com/neuronaline/llm-skills/main/skills/memory-audit/prompt.md)** and copy the whole page in one go. (Or open [`prompt.md`](prompt.md) → **Raw**; [`SKILL.md`](SKILL.md) contains the same prompt below its frontmatter.)
2. Set **My language** at the top to the language you want replies in.
3. Paste it into a new chat with memory turned on.
4. Read the plan and reply, for example:

   ```
   apply all except 2. 4: yes, still learning
   ```

   `apply all` never touches the questions. Those change only if you answer them.
5. Save the backup and the plan somewhere private, then delete the chat. Otherwise the assistant may pick the deleted facts up again from there.
6. Check the result: open a new chat, write `List everything you remember about me`, and compare the answer with the plan.

### Option B: Install as an Agent Skill (`SKILL.md`)

Copy this `memory-audit` folder into your skills directory (e.g. `.claude/skills/memory-audit/` for a project or `~/.claude/skills/memory-audit/` personally in Claude Code), then invoke `memory-audit` in a chat where memory tools are available. Note that skill installation works best for coding/file agents with file-based memory; for ChatGPT or Claude.ai consumer memory, Option A is usually simpler.

If your assistant keeps separate memory for projects, run it once in each project.

## Good to know

- The backup contains everything the assistant showed you from its memory. Keep it private.
- To undo a change, paste the entry from the backup and ask the assistant to save it again. Passwords and keys are masked in the backup, so save those separately before you approve deleting them.
- Some assistants also save things on their own in the background. A prompt cannot stop that.
- Tested with Claude and ChatGPT. Should work with any assistant that has memory.
