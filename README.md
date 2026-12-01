# agent-configs

| Path | Goes to |
|---|---|
| `AGENTS.md` | `~/.agents/AGENTS.md` |
| `claude/` | `~/.claude/` (merge `settings.json`) |
| `herdr/AGENTS.local.md` | `~/.config/herdr-app/` |
| `skills/herdr/` | `~/.agents/skills/herdr/` (modified from [herdrdev/herdr](https://github.com/herdrdev/herdr)) |

To share the instructions across agents, symlink them:

```sh
ln -s ~/.agents/AGENTS.md ~/.claude/CLAUDE.md
ln -s ~/.agents/AGENTS.md ~/.codex/AGENTS.md
ln -s ~/.agents/AGENTS.md ~/.config/opencode/AGENTS.md
ln -s ~/.agents/AGENTS.md ~/.pi/agent/AGENTS.md
```
