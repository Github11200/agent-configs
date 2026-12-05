# Credits and model routing — 5 Dec, 10am–7pm

One main builder, cheap parallel reviewers, metered overflow. Never three Opus loops at once.

| Role | Tool / model | Why |
|---|---|---|
| Main builder (orchestrator) | Claude Code, Opus 5.5 high effort, Claude Pro | Best quality; matches your agent-configs (Opus high, ECC/pstack). One session, one spec |
| Routine features / midway change | Claude Code, Sonnet 5.5 | Same Pro pool, far cheaper than Opus; switch when Opus hits its model-specific limit |
| Parallel second builder | Kiro agent, Sonnet 5.5 (not Opus) | Burns Kiro credits at ~1.3×, not 2×; good for a separable feature |
| Cheap subagents: tests, lint, docs | OpenCode free — DeepSeek V4.1 Flash Free / Hy4 flash Free | $0, zero-retention, 200k context on DeepSeek free |
| Break-it / adversarial review | Codex GPT-5.6 Luna or Terra, then Antigravity Gemini 4 Hydrogen | A different lab catches different bugs |
| Overflow, only if Pro hits its wall | $1k GPT credits via Codex, then Kiro Opus | Do not pre-spend; this is 3–7pm insurance |
| Avoid for agentic loops | Copilot Pro, GPT Astra/Sol for bulk work, Claude Fable on Pro | Copilot is ~$15/month of credits; Astra is 5–45 messages/5h on Plus; Fable bills extra |

## Notes

- **Claude Pro:** 5-hour session limit + weekly limit, shared across Claude chat and Claude Code. Roughly 1–3 hours of Claude Code a day in practice. Check `/usage` tonight. Do not start before 10am — 10am start = window 1 ends 3pm, window 2 covers 3–7pm.
- **GPT Plus + $1k credits:** Codex is included, sharing a 5-hour + weekly limit. The $1k credits are overflow only, to keep going after the included allowance.
- **Kiro:** check expiry on your $1k pot tonight — unused monthly credits do not roll over. Kiro's own agent burns Kiro credits, but the Claude Code extension inside Kiro bills your Claude Pro plan, not Kiro.
- **OpenCode free:** free models work only inside OpenCode, each with an unpublished daily limit, and some may train on your prompts. Stick to DeepSeek / Hy4 free (zero-retention).
- **GitHub Copilot Pro:** the "200 credits" figure is out of date — monthly Pro is now 1,500 AI credits/month ($15 value). Treat it as inline completions only, not a builder budget.
- **Antigravity free:** weekly quota, no published number, no overage purchase. Free now keeps only Gemini 4 Hydrogen.
- **Do not send secrets to free models.** No `.env`, tokens, or private repo data through OpenCode free models.
