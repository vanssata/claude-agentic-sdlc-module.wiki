[[Home]] · [[Commands]] · [[Model Routing and Context]]

The main session manages the task and implements it. Every other role is an agent with its own context window, a pinned tier and an output contract. Agents never ask you questions — they return `QUESTIONS_NEEDED` and stop — and never commit.

## The roster

| Agent | Tier | Role | Runs when |
| --- | --- | --- | --- |
| `Explore` | FAST | finds files and code; returns `file:line` excerpts, never the file | a file is not found in a few `grep` calls, or is too large to open |
| `log-reader` | FAST | reads logs, test output, CI output; returns the errors and a short diagnosis | output too long to read inline |
| `ai-indexer` | FAST | file listings, symbol extraction, git-log summaries | before a discovery fan-out on a large area |
| `ai-tester` | FAST | classifies a red run: pass, existing failure, new regression, environment, unknown | only when a test run is red |
| `ai-discovery` | BALANCED | traces an area: implementation, callers, tests, configuration, hidden coupling; labelled facts with `file:line` | T6, or an area you say is unfamiliar |
| `ai-context` | BALANCED | compresses discovery into the one task context every later agent reads | T5–T6 |
| `ai-implementer` | BALANCED | one mechanical, pattern-copying plan step; answers `SCOPE_CHANGE_REQUIRED` rather than touch anything else | when you ask for it |
| `ai-release` | BALANCED | assembles the release report from the task's files; adds no opinion | T5–T6 |
| `ai-reviewer` | BALANCED at T2–T3, STRONG from T4 | adversarial review: unintended behaviour change, hidden coupling, races, idempotency, contract breaks, scope creep, weakened checks | T2–T3 only on a red sensor; always from T4 |
| `ai-risk` | STRONG | assigns exactly one tier and names the trigger that decided it | T5–T6 |
| `ai-planner` | STRONG | steps, files per step, compatibility, tests, migration impact, rollback, observability, risks | T5; at T4 only on a `delegate_anyway_when` trigger |
| `ai-security` | STRONG | auth, secrets, personal and payment data, webhooks, injection, SSRF, IDOR, deserialization, dependencies, AI context safety | T5–T6, or any diff touching auth or personal data |
| `architect` | STRONG; Fable 5.1 on Max | design questions outside a task, or in a repository without `.ai/` | on request |
| `ai-expert` | EXPERT | last resort: T6 migration or infrastructure decisions, what STRONG could not settle | asks before it starts |

## Rules the roster follows

- **The session implements.** A subagent is sent for a separate context or a specialist stage, on a stated trigger — never because it exists.
- **STRONG and EXPERT run one at a time,** only on a named trigger. Never a fleet on the top tier.
- **A failed thinking task is never retried on a cheaper model.**
- **Readers return excerpts, not files.** That is what keeps the session's context small.
- **A review is a fresh context** that did not write the code, briefed with the tier.

## Codex differences

Codex resolves an agent's own file ahead of a model asked for at spawn time, so escalation by `model:` would be ignored. The Codex roster therefore carries dedicated `ai-risk-strong`, `ai-planner-strong` and `ai-reviewer-balanced` agents, and `ai-expert-strong`, which the runtime gate reroutes `ai-expert` to while the EXPERT model is unavailable.

Sources: [Agents](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/agents.md), [agent templates](https://github.com/vanssata/claude-agentic-sdlc-module/tree/main/agents).
