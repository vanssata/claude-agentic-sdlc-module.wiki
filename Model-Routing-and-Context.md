[[Home]] · [[Agents]] · [[Architecture and Shared State]]

## Tiers, not model names

Shared prompts name a tier; each plan in `profiles/` resolves it. A test keeps the shared prompts model-free.

| Tier | Claude Code | Codex | Does |
| --- | --- | --- | --- |
| FAST | `haiku`, low | Terra, low | reading and running: search, inventories, logs, test output |
| BALANCED | `sonnet` | Terra, medium | discovery, context, mechanical edits, release, the T2/T3 review |
| STRONG | `opus`, high | Sol, high | review from T4, T5 risk and planning, security, root cause after a failed first diagnosis |
| EXPERT | `opus` at `xhigh`; Fable 5.1 [1m] on `architect` only | Astra, `xhigh` | T6, irreversible design, what STRONG could not settle |

The **session** implements, and it is the largest single cost: over 80% of measured cost was the session re-reading its context, not output. So the session model is the lever, and readers go to the cheapest model.

## Plans

| Plan | Session | Notes |
| --- | --- | --- |
| `pro`, `team-pro` | `opusplan`: Opus in plan mode, Sonnet when executing | `ai-expert` and `architect` pinned to `opus` |
| `max`, `team-max` | Opus 5.5 [1m] at `medium`, compacting near 767k | Fable only on `architect`; `/model opus` for a cheaper 200k session |
| `max20` | as `max` | larger budgets: six agents, EXPERT without asking |
| `balanced-max` | Opus 5.5, 200k | only the session is strong; no Fable, no `xhigh`, EXPERT at `high` |
| Codex `pro` | Sol at `high` | six agent threads, Astra at `xhigh` for `ai-expert` |
| Codex `plus` | Sol at `medium` | three threads, Astra at `high`, `xhigh` never used |
| Codex `balanced-max` | Sol | Pro's budgets, FAST readers on Luna, Astra at `high` |

The installer resolves the plan into `<home>/claude-agentic/profile.json`. `state.py profile --tier STRONG` prints a tier's model; `/ai-status` shows the whole table for your machine.

## Fallbacks

`runtime-gate` sends the top model's launches one tier down while it is rate-limited or unreachable (Fable → Opus; on Codex `ai-expert` → `ai-expert-strong`), asks before an EXPERT launch or a fan-out past the plan's budget (Codex explains instead — its hooks cannot ask), and records the quota. Budgets are advice: nothing here blocks work.

## Keep context small

- **One always-loaded file per runtime,** and it is short: the managed block has a 2 560 B budget globally and 2 048 B per project. Everything else loads on demand through `.ai/AGENTS.md`, a router of one row per job.
- **`grep -n`, then read the hits.** A file over ~4 000 lines is read by a FAST reader that returns `file:line` excerpts, never the file. Logs and test output never enter the session.
- **MCP servers are off by default.** A connected server is in every turn's system prompt; a task that needs one names it and turns it off when it closes.
- **Compaction is not permission.** `context-guard.py` snapshots the edited files, latest instruction and task state before a compaction; `handoff.md` is trusted over the summary.

## See what it cost

```text
/usage-report                 # per session, day, project, model
/usage-report --task <id>     # a task against its plan's token figure
```

Token totals come from transcripts; money depends on the pricing data, which says whether each rate is verified. An API-equivalent cost is not a subscription invoice.

Sources: [README — Model tiers](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md), [profiles](https://github.com/vanssata/claude-agentic-sdlc-module/tree/main/profiles), [FAQ](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/faq.md).
