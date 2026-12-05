# Tonight — setup checklist (4 Dec evening)

Do this tonight. Do not debug installs at 10am tomorrow.

## Omarchy / Linux path check

Omarchy is Arch Linux, so the standard paths apply — `~/.claude`, `~/.config/opencode`, `~/.agents/skills/herdr`. The pack uses project-relative paths (`.claude/`, `.opencode/`) for everything in `drop-in/`, so those work wherever the repo is. The only absolute home path in the pack is `~/.agents/skills/herdr/SKILL.md`, taken verbatim from your global `AGENTS.md`.

Verify on your laptop tonight:

```sh
ls ~/.claude/skills ~/.config/opencode ~/.agents/skills/herdr
which claude opencode herdr-app hc
echo $HOME $XDG_CONFIG_HOME
```

- [ ] In Claude Code: `/plugin list` — `ecc@ecc` enabled (already in your global settings, do not reinstall globally), `pstack@cursor-plugins` or `pstack@pstack-claude` enabled
- [ ] Run `/setup-pstack` once — it writes `claude/rules/pstack-models.md` (already in your agent-configs repo; keep your Opus-high feature/bug-fix/judgment lines)
- [ ] In a scratch repo, run `/poteto-mode` on a small task, then `/ecc:plan` on a small spec, then `/security-scan`. Confirm all three work.
- [ ] In OpenCode: `opencode plugin add 'github:michael-denyer/pstack-claude#main'`, then `opencode reload`, then `/setup-pstack`
- [ ] Claude Code: `/usage` — check your Pro window before tomorrow, not at 10am
- [ ] Kiro: check expiry on the $1k credits pot
- [ ] Copy `drop-in/` into a scratch repo and confirm Claude Code and OpenCode both pick up the skills
- [ ] Charge laptop, pack charger, ID, headphones, warm coat
- [ ] Message Shaivi Jain for her birthday (5 Dec) tonight, before the Christmas Potluck 6–10pm
