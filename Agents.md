# Agents

Five agents, each a template under `agents/` that the installer renders with the plan's model and effort for its tier (`~/.claude/agents/*.md`; `~/.codex/agents/*.toml` with model, effort and `sandbox_mode = "read-only"` pinned). **None of them writes code: the main session implements, or the workers you chose.** Each exists for a job the session should not do in its own context — reading a lot, judging a lot, or arguing against the session's own work.

| Agent | Tier | Spawned by | Returns |
| --- | --- | --- | --- |
| `Explore` | FAST, `low`; Read, Grep, Glob | any skill for a lookup, and for a file too large to open (`cap-large-read` points here) | paths with one line each, ≤ ~30 quoted lines, `file:line` |
| `log-reader` | FAST, `low`; no Write/Edit | `/rr-build`, `/rr-build-all` for a long test log or CI output | the failing component, ≤ 30 raw lines, a root-cause hypothesis — every failure listed |
| `ai-discovery` | BALANCED, `low`; read-only | `/rr-setup` (two in a light survey, six in a full one), `--audit`, `/rr-build` for a reader that must judge | `## FACTS` labelled KNOWN FACT / INFERENCE / UNKNOWN / RISK, `## OPEN QUESTIONS` |
| `ai-reviewer` | BALANCED in guarded, STRONG in full (on Codex the file pins STRONG); ~40 / ~80 tool calls | `/rr-review` and `/rr-build-all`, one per pass; in light only on a red fact | `## FINDINGS` (BLOCKER, HIGH, MEDIUM, LOW, INFO with `file:line`, repro, `in_scope`), `## EXAMINED AND CLEAN`, `## VERDICT` |
| `architect` | STRONG in `/rr-spec`; EXPERT on `fable[1m]` at `xhigh` on Max, `opus` `high` on Pro | `/rr-spec`, `/rr-plan` for a full-mode plan whose design is open | a design document with ≥ 2 alternatives and tradeoffs, and an ordered plan with a verification criterion per step |

Batch-build implementers and fixers, and the workers `/rr-build` starts when you choose them (4.6), are not plugin agents: `general-purpose` subagents on BALANCED (Claude Code) or an unnamed spawn (Codex), briefed with one step's files, tests and the `implementer.md` contract; none of them calls `state.py`.

## Output contracts

- **Facts carry a label and a location.** An inference is never written as a fact.
- **A question comes back, never gets asked.** A subagent returns `## QUESTIONS_NEEDED` and stops; the session records it with `state.py ask --batch`.
- **The reviewer is bounded.** It reads the diff and the files it touches, runs only named tests, stops at its cap and writes `not reached (budget)` rather than a clean bill.
- **A verdict is recorded, not announced.** `state.py review --verdict … --tier … --report -` writes it into `task.md` §Review and the journal.

## Escalation

```
FAST → BALANCED → STRONG → EXPERT
```

One step at a time, on a named trigger written into the task record — never a fleet, never starting at EXPERT, never a failed reasoning task retried on a cheaper model. Three or more parallel agents run on FAST or BALANCED.

- **STRONG triggers:** the review of a finished full-mode change; a full-mode plan whose design is open; root cause after a BALANCED diagnosis failed, or a bug in concurrency/retries/caching/data integrity; a costly reversible design choice with two viable options.
- **EXPERT triggers:** STRONG could not settle it (`confidence: uncertain` or two contradicting STRONG results); an irreversible design with several viable options; the final check of a production-incident root cause.

`runtime-gate` enforces the budget: an EXPERT launch past `expert.max_per_task` asks on Claude Code and explains on Codex.

## What is never delegated

The final synthesis, the plan, the weight, the test run and the release: `/rr-plan`, `state.py weight`, `state.py verify` and `/rr-ship` are the session's work.
