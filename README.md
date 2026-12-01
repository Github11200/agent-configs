# agent-configs

| File | What it changes |
|---|---|
| `AGENTS.md` | Global instructions: concise answers, small tested changes, commits only on request, no secrets or heavy jobs on the laptop, minimal UI, subagents through herdr |
| `claude/settings.json` | Opus at high effort, hold-to-talk voice, no co-author line in commits, ECC, pstack, frontend-design and clangd plugins |
| `claude/rules/pstack-models.md` | Which model and effort each pstack role uses |
| `herdr/AGENTS.local.md` | Tells agents to use the herdr-app window instead of the old TUI, and how to spawn subagents |
| `skills/herdr/SKILL.md` | [herdr](https://github.com/herdrdev/herdr) skill rewritten around herdr-app and `hc`, with the TUI only as a fallback |
