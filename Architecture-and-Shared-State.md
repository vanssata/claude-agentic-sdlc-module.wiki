# Architecture and Shared State

How the pieces fit: the installed home, a project's `.ai/`, the state, the two runtime adapters.

## Three layers

```
~/.claude/  or  ~/.codex/               the installed home (npx riskrails)
├── CLAUDE.md | AGENTS.md               the managed block: the rules an agent is unsafe without (≤ 2 560 B)
├── settings.json | config.toml         model, effort, limits, hooks — from profiles/<plan>.json
├── agents/                             Explore, log-reader, ai-discovery, ai-reviewer, architect — tier baked in
├── hooks/                              ai-guard.py + guard/, cap-large-read, context-guard, runtime-gate, dialog-gate, …
├── skills/                             rr-setup, rr-spec, rr-plan, rr-build, rr-build-all, rr-review, rr-ship, rr-status (+ aliases)
│   └── ai-task/state.py                the state machine every skill drives
└── riskrails/
    ├── ai/                             the shared tree: policies, agent contracts, workflows, templates
    ├── ai-path                         prints which copy of a shared file applies to a project
    ├── routing.md                      the model ladder and thresholds, read on demand
    └── profile.json                    the plan resolved: tiers, budgets, the dialog tool

<project>/
├── CLAUDE.md | AGENTS.md               the same block, project scope (≤ 2 048 B), the rest is yours
├── docs/sdlc/                          constitution.md; intent/, specs/, plans/, adr/
└── .ai/
    ├── AGENTS.md                       the router: one row per job → the policy that answers it
    ├── VERSION                         the schema (10)
    ├── project/                        the surveyed knowledge base, every claim labelled
    ├── policies/                       weight.json + weight.md, dialog.json, path-guard.json, testing.md, coding.md, safety.md, security.md
    ├── rules/                          rules scoped to directories
    ├── state/                          state.json, handoff.md, session.json, decision.json, consent.jsonl, logs/   (not committed)
    ├── reports/<task-id>/              task.md + events.jsonl per task
    └── memory/                         the compact record, in packages mode
```

A project reads a shared file from `<home>/riskrails/ai/<path>` unless it has its own at `.ai/<path>`, which overrides it and stops receiving the plugin's changes.

## The state — files, not chat

`state.py` is the only writer of the task state, and every decision it makes is a measurement, never a judgement.

| File | Written by | Holds |
| --- | --- | --- |
| `.ai/state/state.json` | `state.py` | the task (schema 7): id, goal, workflow, mode, stage, files, steps, weight and re-scores, verify runs, review passes, the gate, the batch flag |
| `.ai/reports/<id>/events.jsonl` | `state.py`, the hooks | the append-only journal: `weight_set`, `mode_set`, `verify_run`, `review_verdict`, `gate_requested`, `gate_approved`, `consent_*`, `model_fallback` … with runtime and actor |
| `.ai/reports/<id>/task.md` | `state.py` (rendered) | Weight, Plan, Questions (`[Answer]:` lines), Verify, Review, Changes, Verdict |
| `.ai/state/handoff.md` | `state.py` | ≤ 30 lines: mode, step, files, decisions, pending questions, the resume point |
| `.ai/state/session.json` | `context-guard.py` | the runtime driving, prompt count, last human turn |
| `.ai/state/decision.json`, `consent.jsonl` | `state.py`, `dialog-gate.py` | an open decision and the picks you made |
| `.ai/state/logs/<id>/` | `state.py verify` | full test output per run; never committed |

Task ids are `T-YYYY-MM-DD-HHMM-<slug>`.

## Cross-runtime handoff

One `.ai/` tree serves both runtimes. `state.py handoff --to codex` (or `--to claude`) hands the task over and prints the resume command; until the other runtime resumes it, every state change from elsewhere exits 7 `RUNTIME_HANDOFF_PENDING`. `tests/test_end_to_end.py` drives one task through both runtimes over one tree.

## The compact record

A closed task's who, what, how and why travel as a compact record. Files mode (default) keeps `task.md` + `events.jsonl`. `state.py memory enable` (yours, in a terminal) switches to **packages mode**: `close` appends the task's entries to a per-developer batch under `.ai/memory/` and a `pre-push` hook validates them. `state.py recall --files …` gives an agent what the record holds about the files it is about to touch, within a token budget; `memory risks / risk add / risk close` manage known risks. Details: [docs/local-memory.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/local-memory.md).

## The two adapters

Claude Code and Codex differ in four places, each handled once:

| | Claude Code | Codex |
| --- | --- | --- |
| install root, instruction file | `~/.claude/`, `CLAUDE.md` | `~/.codex/`, `AGENTS.md` |
| settings | `settings.json` (deep-merged) | `config.toml` (managed keys only) |
| agents | `agents/*.md`, YAML frontmatter | `agents/*.toml`, model and sandbox pinned |
| hooks | `settings.json` `hooks` block | `hooks.json`, trusted in `/hooks` |
| edits arrive as | `Edit` / `Write` | `apply_patch`, checked path by path |
| the human's dialog | `AskUserQuestion` | `request_user_input` |

Everything else — `.ai/`, `state.py`, the skills, the weight, the guards' rules — is one implementation. More: [docs/architecture.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/architecture.md).
