# Global agent instructions

These apply to every project. A project's own `AGENTS.md` or `CLAUDE.md`, and what I ask for in chat, take priority.

## Answering me

- Be concise. Lead with the answer.
- Use a table for comparisons and an ASCII diagram for pipelines or data flow.
- A question is a question: explain, and don't edit files or run tests unless I ask.
- When I have to run something, give the exact command and say where to run it (laptop, server or container).

## Changing code

- Look for existing code and scripts first, and reuse them.
- Keep it simple and readable. No extra scripts, docs, reports or wrapper functions unless I ask.
- Prefer one script with a flag over several near-identical ones.
- Change only what the task needs.
- Delete temporary files you created.
- Commit or push only when I ask.

## Verifying

- Run and test your changes yourself before saying they work.
- For UI work, check it in a browser, then start the local server and give me the URL.
- For long jobs, show progress and tell me what is running and roughly how long is left.

## My machine

- Linux laptop. Don't run heavy inference or process whole rosbags on it; use the remote server.
- Never open, print or edit secrets files (`.env`, `secrets.h`, credential configs) unless I ask.

## UI design

- Keep it minimal: no boxes inside boxes, no filler badges or labels, no "demo" wording.
- Keep spacing, fonts and button styles consistent.
- Check phone, tablet and desktop sizes. Text must stay readable and uncramped.

## Subagents

- "Spawn a subagent" means the `herdr` skill (`~/.agents/skills/herdr/SKILL.md`): use herdr-app and `hc`, never the `herdr` TUI.
- Give each one a small, exact scope, use cheaper models for simple work, and remove finished ones you started.
