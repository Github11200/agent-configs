# Herdr app — my setup notes

## Agents: herdr-app is the interface, not the `herdr` TUI

This machine runs the **herdr-app window**. The old `herdr` TUI is not in use
and I can't see it, so:

- Drive the window with `herdr-app do …`, `herdr-app ls`, `herdr-app status`.
- Run, read, message and wait on agents and programs with `hc`.
- Never run bare `herdr`, and never use `herdr <group> <command>`, unless I
  explicitly ask for the TUI.

## Spawning subagents (this is what I mean by "spawn a subagent")

A subagent is a terminal started from inside your own terminal — herdr-core
records you as its `parent`, so it shows under you in the agents list and has
no pane of its own. Do **not** create a space or tab for it.

```sh
hc run --bg --name <name> --cwd <dir> <agent-kind>        # always --bg for agents
hc wait <name>                                            # until ready
hc send <name> "Scope: … . No subagents. Report with: hc send $HC_TERMINAL_ID \"<result>\"".
hc wait --children all                                    # collect
hc read --lines 100 <name>                                # actual output
```

- One job per child, exact scope, exact `--cwd`, interactive agents only
  (never `opencode run`, `claude -p`, …).
- claude/codex/pi take the first task as an argument; opencode does not —
  launch it, `hc wait`, then `hc send`.
- Never sleep or poll: `hc wait`, `hc wait --children any|all`.
- Show one with `herdr-app do terminal.peek --terminal <t>` or
  `herdr-app do terminal.keep --terminal <t>`.
