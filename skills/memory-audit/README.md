# Memory Audit

A prompt that makes an AI assistant review what it remembers about you, propose cleanup and change nothing until you approve.

- **Approval first.** You get a full backup and a plan, then the assistant stops and waits.
- **No invented facts.** Entries can get shorter or merge, never grow beyond what you said.
- **Self-contained questions.** Each question quotes the entry and suggests an answer.
- **Works without edit access.** Gives you Remove / Add lists to apply by hand.

## What the plan looks like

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

1. Open the **[plain prompt (raw text)](https://raw.githubusercontent.com/neuronaline/llm-skills/main/skills/memory-audit/prompt.md)** and copy the whole page. (Or use [`prompt.md`](prompt.md) / [`SKILL.md`](SKILL.md).)
2. Set **My language** at the top and paste it into a **new chat with memory on**.
3. Reply to the plan, e.g.:
   ```
   apply all except 2. 4: yes, still learning
   ```
   `apply all` applies only Delete and Rewrite. Unanswered questions stay unchanged.
4. After applying, open a fresh chat and ask `List everything you remember about me` to verify.

### As an Agent Skill

Copy this `memory-audit` folder into `.claude/skills/` (project) or `~/.claude/skills/` (personal), then invoke `memory-audit`. Pasting the prompt directly is usually simpler for ChatGPT or Claude.ai memory.

If your assistant keeps separate memory per project, run it once in each project.

## Good to know

- **Keep the backup private.** It contains everything in the assistant's memory, including in this chat — save the backup elsewhere, then delete the chat so deleted facts aren't picked up again from it.
- **Secrets are masked.** Passwords and API keys show only their last 4 characters; save them elsewhere before approving deletion.
- **Undo.** Paste an entry from the backup and ask the assistant to save it again.
- **Background saving.** A prompt can't stop assistants from saving new things later on their own. Tested with Claude and ChatGPT.
