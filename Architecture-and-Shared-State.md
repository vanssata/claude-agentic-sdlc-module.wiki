# Architecture and Shared State

How the pieces fit: the installed home, a project's `.ai/`, the state, the runtime adapters.

## Three layers

```
~/.claude/  or  ~/.codex/               the installed home (npx riskrails)
├── CLAUDE.md | AGENTS.md               the managed block: the rules an agent is unsafe without (≤ 2 560 B)
├── settings.json | config.toml         model, effort, limits, hooks — from profiles/<plan>.json
├── agents/                             Explore, log-reader, ai-discovery, ai-reviewer, architect — tier baked in
├── hooks/                              ai-guard.py + guard/, cap-large-read, context-guard, runtime-gate, dialog-gate, …
├── skills/                             rr-setup, rr-spec, rr-plan, rr-build, rr-build-all, rr-review, rr-ship, rr-status
│   ├── ai-task/state.py                the state machine every skill drives (a shim over rr_state/)
│   └── project-update/update.py        what /rr-setup --update runs (a shim over rr_update/)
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
    ├── VERSION                         the schema (12)
    ├── project/                        the surveyed knowledge base, every claim labelled (in git)
    ├── policies/                       weight.project.json + weight.md, verification.md, dialog.json, path-guard.json, testing.md, coding.md, safety.md, security.md
    ├── rules/                          rules scoped to directories
    ├── state/                          state.json, handoff.md, session.json, decision.json, consent.jsonl, logs/   (not committed)
    ├── reports/<task-id>/              task.md + events.jsonl per task   (git-ignored by default)
    └── memory/                         the compact record, in packages mode   (git-ignored by default)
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

## The code behind the entries

`state.py` is a shim over the package `skills/ai-task/rr_state/` (layers 0 to 9, imports only downward), `update.py` over `skills/project-update/rr_update/` (layers 0 to 6), the path guard `hooks/guard/paths.py` over eight `paths_*.py` modules, and packages-mode memory over the `memory_*.py` modules beside `state.py`. The hooks never import the package. The layer maps are in [docs/architecture.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/architecture.md).

## Cross-runtime handoff

The project shares one `.ai/` tree across clients. Antigravity and Gemini sessions use the `antigravity` runtime. `state.py handoff --to codex` (or `--to claude`) hands the task over and prints the resume command; until the other runtime resumes it, every state change from elsewhere exits 7 `RUNTIME_HANDOFF_PENDING`. `tests/test_end_to_end.py` drives one task through both runtimes over one tree.

## The compact record

A closed task's who, what, how and why travel as a compact record. Files mode (default) keeps `task.md` + `events.jsonl`. `state.py memory enable` (yours, in a terminal, or your pick in the `/rr-setup` dialog) switches to **packages mode**: `close` appends the task's entries to a per-developer batch under `.ai/memory/`. `state.py recall --files …` gives an agent what the record holds about the files it is about to touch, within a token budget; `memory risks / risk add / risk close` manage known risks.

**Local by default (4.2).** A new project's `.gitignore` ignores `.ai/memory/` and `.ai/reports/`; `.ai/project/` stays in git. The record is shared exactly when git does not ignore `.ai/memory/`:

| You run (your own terminal) | Result |
| --- | --- |
| `state.py memory enable --share git` | opts in: appends `!.ai/memory/` and `!.ai/reports/` to `.gitignore` and installs the `pre-push` hook that validates the record before it travels |
| `state.py memory enable --share local` | opts out: appends the ignore lines again and removes the plugin's hook |

For a local record the pre-push hook exits 0 and `memory verify --fresh-clone` exits 2; `--range` and `--tree` (the CI form) still validate what the checked commits carry. A task seal that changed many files fits one line again (4.2, #74): `memory export` keeps the longest prefix of `changes` that fits and records `changes_truncated` and `truncated`; a line over the limit for another field is shortened with `state.py memory redact <rid> --field <field>`. Details: [docs/local-memory.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/local-memory.md).

## Storage modes (4.5)

`.ai/policies/storage.json` says where the record lives and what git sees. Without the file nothing changes. The current task, the session and your decisions are never tracked.

| Mode | Store | What git sees |
| --- | --- | --- |
| `files-local` | files | the project knowledge |
| `files-shared-light` | files | the knowledge and topic questions |
| `files-shared-full` | files | the knowledge and the record |
| `db-local` | `.ai/local/riskrails.sqlite3` | the project knowledge |
| `db-shared` | the same file, synced to PostgreSQL | the knowledge and topic questions |

`state.py storage migrate --to <mode> --apply` (yours) moves the originals into `.ai/local/backup/` and deletes nothing.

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
