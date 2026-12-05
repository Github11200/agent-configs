# Antler x Medina — Harness Hackathon, 5 Dec 2026

Solo, 10am–7pm, 214 King St W, Toronto. Same app, same spec for everyone, revealed at kickoff. Judges then try to break it. Midway, the spec changes.

This folder is the complete pack. `drop-in/` is what you copy into tomorrow's project repo at the root. Everything else here is the briefing.

## Start tomorrow — 3 steps

1. Copy `drop-in/` into the project repo at the root.
2. At 10am, paste the spec into `prompts/kickoff.md` and give it to Claude Code. It starts with `/poteto-mode`, then `/ecc:plan`.
3. Do not start Claude Code before 10am. The 5-hour Pro window starts at your first message.

## The loop (hands-off)

```
spec -> /poteto-mode -> spec-guard checklist -> builder (slice by slice, test first)
  -> test -> break-it subagent (fresh, herdr) -> fix top 3 only -> re-test
  -> commit every 45 min -> repeat until acceptance checklist is green
```

Cap each fix loop at 3 retries, then escalate to you. Stop adding features at 6pm.

## Roles — only 3

| Role | Who | Job |
|---|---|---|
| Builder / Engineer | Main agent, Opus high | Implements slice by slice, tests first, config in one place |
| Spec-guard / PM-lite | 15 min at kickoff, 10 min at the change | Turns spec into testable acceptance criteria; owns the checklist and the final gate |
| Break-it / QA + Security | Fresh subagent, never the builder | Runs tests, tries input/security/state attacks, reports pass/fail with evidence |

Skip BMAD, SuperClaude and full PM/engineer/designer teams. They are built for multi-week product work — 235 files / ~31k tokens for BMAD, sequential handoffs that cost an hour in a 9-hour day, and a PRD the midway change invalidates. ECC already ships planner, architect, reviewer and security-reviewer; duplicating them adds context, not capability.

## Routers — pstack first, ECC for security

- **pstack / poteto-mode is the task router.** `/poteto-mode <task>` restates the goal, picks a playbook (feature, bug-fix, refactoring, shipping…), and routes steps to specialist skills. It does not auto-invoke — you (or `CLAUDE.md`) must type `/poteto-mode`.
- **ECC is the security / verification layer.** Use `/security-scan` and `/verify`, plus AgentShield (`npx ecc-agentshield scan`) before the 6pm freeze. Do not run ECC `/orchestrate` as well — it duplicates pstack's routing.
- **At 6pm:** pstack `/interrogate` (three models try to break the diff) + `/thermo-nuclear-review`, then ECC `/security-scan`.

## Files

| File | What it is |
|---|---|
| `EVENT.md` | Everything about the event: times, travel, weather, format, what to bring |
| `CREDITS.md` | Which plan/model for which job, and what to save |
| `SETUP.md` | Tonight's checklist — verify ECC, pstack, `/usage`, Kiro credits |
| `drop-in/CLAUDE.md`, `drop-in/AGENTS.md` | Project instructions for Claude Code / OpenCode |
| `drop-in/opencode.json` | OpenCode config, pointing at `AGENTS.md` |
| `drop-in/.claude/` and `drop-in/.opencode/` | Skills, agents and commands for both tools |
| `drop-in/prompts/` | Kickoff, break-it and midway-change prompts |
| `drop-in/tests/smoke-checklist.md` | 45-minute smoke check |

## Suggestions that matter most

1. **Verify tonight, in a scratch repo** — `/poteto-mode`, `/ecc:plan`, `/security-scan`. Do not debug plugin installs at 10am.
2. **One orchestrator, fresh subagents.** Never three Opus agents sharing one long context — context is what eats the Pro window.
3. **Midway change is a Sonnet job, not Opus.** Update the single config file first, grep for the old value, re-run tests.
4. **Do not send secrets to free models.** No `.env` or tokens through OpenCode free models — use Pro/Kiro for anything sensitive.
5. **6pm freeze is real.** Fix only crashes, security holes and broken happy paths after 6pm.
