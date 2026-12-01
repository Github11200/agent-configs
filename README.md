# agent-configs

My setup for coding agents (Claude Code, Codex, OpenCode, pi, herdr).

| Path here | Goes to |
|---|---|
| `AGENTS.md` | `~/.agents/AGENTS.md`, symlinked as below |
| `claude/settings.json`, `claude/rules/` | `~/.claude/` |
| `codex/config.toml` | `~/.codex/config.toml` |
| `opencode/` | `~/.config/opencode/` |
| `pi/` | `~/.pi/agent/` |
| `herdr/AGENTS.local.md` | `~/.config/herdr-app/` |
| `skills/herdr/` | `~/.agents/skills/herdr/` |

One instructions file is shared by every agent:

```sh
ln -s ~/.agents/AGENTS.md ~/.claude/CLAUDE.md
ln -s ~/.agents/AGENTS.md ~/.codex/AGENTS.md
ln -s ~/.agents/AGENTS.md ~/.config/opencode/AGENTS.md
ln -s ~/.agents/AGENTS.md ~/.pi/agent/AGENTS.md
```

The settings files are trimmed to the portable parts, so merge them into yours rather than overwriting.

`skills/herdr/SKILL.md` is my modified version of the skill from [herdrdev/herdr](https://github.com/herdrdev/herdr). It mentions a `reference-herdr-tui.md` fallback file that is not included here.

## Third-party skills I use

Not copied here; install them from their authors, for example `npx skills add <owner/repo>`.

| Source | Skills |
|---|---|
| [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | threejs-animation, threejs-fundamentals, threejs-geometry, threejs-shaders |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | cavecrew, caveman, caveman-commit, caveman-compress, caveman-discover, caveman-evidence-review, caveman-explore, caveman-help, caveman-learn, caveman-manage, caveman-optimize, caveman-review, caveman-setup, caveman-stats, investigate-first, lean-build, migration, safe-refactor, surgical-patch, verify-and-stop |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | design-taste-frontend |
| [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | spacing-system |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | hipaa-compliance |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | soc2-compliance |
| [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal) | legal-writing |
| [anthropics/skills](https://github.com/anthropics/skills) | frontend-design |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | i-have-adhd |
| [cesartevisual/threejs-skills](https://github.com/cesartevisual/threejs-skills) | threejs-physics |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | data-privacy-compliance |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | apple-design |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | gsap-core |
| [huntabyte/shadcn-svelte](https://github.com/huntabyte/shadcn-svelte) | shadcn-svelte |
| [iart-ai/web-animation-skills](https://github.com/iart-ai/web-animation-skills) | svg-animation |
| [mukul975/Privacy-Data-Protection-Skills](https://github.com/mukul975/Privacy-Data-Protection-Skills) | canada-pipeda |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | ui-ux-pro-max |
| [paramchoudhary/resumeskills](https://github.com/paramchoudhary/resumeskills) | resume-ats-optimizer, resume-bullet-writer, resume-tailor |
| [secondsky/claude-skills](https://github.com/secondsky/claude-skills) | threejs |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | find-skills |
| [vinvcn/mattpocock-skills-zh-cn](https://github.com/vinvcn/mattpocock-skills-zh-cn) | ask-matt, code-review, codebase-design, diagnosing-bugs, domain-modeling, git-guardrails-claude-code, grill-me, grill-with-docs, grilling, handoff, implement, improve-codebase-architecture, migrate-to-shoehorn, prototype, research, resolving-merge-conflicts, scaffold-exercises, setup-matt-pocock-skills, setup-pre-commit, tdd, teach, to-questionnaire, to-spec, to-tickets, triage, wait-what, wayfinder, wizard, writing-for-agents, claude-handoff, implement-spec, loop-me, retro, setup-ts-deep-modules, writing-beats, writing-fragments, writing-shape |
| [wshobson/agents](https://github.com/wshobson/agents) | gdpr-data-handling |
