# Lifecycle

What `/rr-build` does from your request to the commit. Every task runs the same path; the **mode** decides how deep each part goes.

```
/rr-spec   idea → docs/sdlc/specs/<slug>.md        brainstorm on record, architect on STRONG, Flagged concerns
/rr-plan   spec → docs/sdlc/plans/<slug>.md        files, order, risks, proof per requirement, rollback
           task → weight → mode → plan → start     six axes, three modes; the scope guard armed
/rr-build  edit inside the task's files; each step's own tests; the suite once, to the end; failures as one batch
/rr-review one adversarial pass at the mode's tier; BLOCKER and HIGH fixed as one batch; one scoped re-review
/rr-ship   close measures the two facts; full mode asks the human; the commit is the human's
```

## 1. Plan — `/rr-plan`

- Classifies the request into a [[workflow|Workflows]]: feature, bugfix, refactoring, hotfix or investigation. A request that mixes two is two tasks.
- Names the files, runs `state.py recall --files …` for what the record already knows about them.
- Runs `state.py weight`: six axes, seven lines, a verdict ([[Weight and Modes]]).
- Collects **every question the plan depends on now** (`state.py ask --batch`); answers come in the conversation or on the `[Answer]:` lines of `task.md`.
- Shapes the plan by the mode: **light** inline; **guarded** in plan mode, which you accept; **full** written, also in plan mode (4.6), with `architect` on STRONG when the design is open.
- `state.py start` registers the task and **arms the scope guard**.

## 2. Build — `/rr-build`

- Resumes from `.ai/state/handoff.md` when a task is in flight (`/rr-build --resume`).
- `/rr-build` asks who implements (4.6): the session, step by step, or parallel workers on BALANCED, one per step, on steps that share no file. Either way only inside the step's files. An edit elsewhere is refused with `SCOPE_CHANGE_REQUIRED` → `start --amend --files "+<path>" --why "…"` (`--amend --step <id>` widens one step's files, tests or `after`, 4.4).
- Each step runs its own tests (`verify --scope step --files a,b`); `step-done` measures what the step changed.
- A **bugfix** shows its test failing first: `verify --scope step --files <test> --expect fail`.
- Then the whole suite **once, to the end** (`verify --scope all`), log under `.ai/state/logs/`, read by `log-reader`; every failure fixed as **one batch**; e2e once in guarded and full.
- `verify` re-scores reversibility and domain from the real diff; the **mode can only rise**.

**Budgets:** two whole-suite runs per task (`SUITE_BUDGET` on the third), two review passes (`REVIEW_BUDGET`). Running past one is the human's decision; `state.py review --unlimited --by <name>` lifts the review limit for one task (4.6).

## 3. Review — `/rr-review`

| Mode | Review |
| --- | --- |
| light | only when `close` reports a red fact |
| guarded | one `ai-reviewer` pass on BALANCED |
| full | one pass on STRONG; `focus: security` when domain = 2 |

The reviewer assumes the implementation is wrong, is bounded (≈40 / ≈80 tool calls), and returns FINDINGS + VERDICT (`pass`, `pass_with_findings`, `blockers_open`). In-scope BLOCKER and HIGH are fixed as one batch and closed by a green verify or one scoped re-review; MEDIUM and LOW go into the record (`state.py memory risk add`). `/rr-review B1,H1` runs a scoped re-review of those findings only.

## 4. Ship — `/rr-ship`

Before close it offers a simplify pass, then runs the whole suite once more (4.6; `simplify: off` removes the question).

`state.py close` measures, never asks:

- **(a)** a green whole-suite `verify` on the tree as it is now (tree hashes, not timestamps);
- **(b)** every changed file inside the task's files.

Green and green in light mode closes the task. In **full** mode `close` records `gate_requested` and stops: you approve in the dialog (or `state.py approve --by <name>` in your terminal), then `close` archives the task. A tree that changed after the approval invalidates it. `full_irreversible` takes `approve --confirm <operation>` in your own terminal, never the dialog.

`/rr-ship` writes the commit message body from `task.md` and suggests the commit. **No agent merges or deploys**; with the dialog on, the `git commit` / `git push` you pick runs once, verbatim.

## The dialog

With `.ai/policies/dialog.json` on (the default), the approval at close, a budget refusal and a guarded `git commit` or `git push` come to you as a question in the runtime's own dialog. The pick is recorded by a hook and the command runs once, verbatim; a command that is not the pick is refused as `CONSENT_REQUIRED`. Off, the same decisions are commands you run in your own terminal.

## Abandoning a task

`/rr-ship --abandon` (`state.py close --abandon`) drops the task in flight.

## A whole plan as one task — `/rr-build-all`

```
/rr-spec checkout-redesign
/rr-plan docs/sdlc/specs/checkout-redesign.md
/rr-build-all docs/sdlc/plans/checkout-redesign.md
```

Every row becomes a step; ready rows go to parallel implementers on BALANCED (`after` serialises dependents); the suite runs once; parallel fixers take the failures as one batch; one review at the mode's tier; findings fixed; tests and review again until it passes. Batch budgets: three review rounds, eight suite runs, three parallel agents. After three failed reviews the next verdict is yours.

**Standing lessons (4.4).** `/rr-build-all` copies the lessons template to `docs/sdlc/specs/<slug>.lessons.md`, adds one row per step and a totals row before `/rr-ship`; `/rr-spec` reads the last lessons file before its first question. A fixer writes its test first and reports `failing_before:`. A wrong step is widened in place with `start --amend --step <id> … --why`, which only adds. The planner greps `tests/` and `tests/fixtures/` for every text a row changes and puts each hit into that row's files.

## The record

A closed task's who, what, how and why travel as a compact record, **local to your machine by default** (`.ai/memory/` and `.ai/reports/` are git-ignored). `state.py memory enable` (yours, in a terminal, or your pick in the `/rr-setup` dialog) switches a project to packages mode, in which `close` appends the task's entries to a per-developer batch under `.ai/memory/`; `state.py memory enable --share git` (your own terminal) shares it through git and installs the pre-push hook that validates it. `state.py recall --files …` gives an agent what the record holds about the files it is about to touch, within a token budget. Task ids are `T-YYYY-MM-DD-HHMM-<slug>`.

## Observe — `/rr-status`

At most twenty lines, zero model cost: task, mode and weight, stage and next action, steps, verify runs vs budget, the two facts, review, the gate, pending questions, the schema, the last journal event. `--cost` adds tokens and cost from local transcripts of both runtimes.
