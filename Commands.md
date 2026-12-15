# Commands

Claude Code, Codex and Google Antigravity share eight commands. Each is a skill under `<home>/skills/`, and every one drives `state.py`, the deterministic state machine.

## The `rr-*` skills

| Command | Arguments | What it does |
| --- | --- | --- |
| `/rr-setup` | `[--survey light / full]` | Asks the options not set yet in one dialog (runtime, survey depth, `verify_command`, project memory), scaffolds `docs/sdlc/`, the runtime directory and `.ai/`, surveys the code into `.ai/project/`, writes the Verification commands (`verification.md`), the weight table's project entries (`weight.project.json`) and the constitution. Read-only towards application code. |
| `/rr-setup --options` | | Asks every setup option again on a project that is already set up. |
| `/rr-setup --update` | `[--apply]` | Regenerates a project's files from the installed plugin: a shipped copy is replaced, an edited one waits for you, the project's own files are kept. Run it right after installing a new version. |
| `/rr-setup --audit` | `[context]` | Scores the repository against the twelve plays; writes `docs/ai-sdlc-adoption-plan.md` and nothing else. |
| `/rr-spec` | `<topic or one-line idea>` or `<docs/sdlc/intent/<slug>.md>` | One file, `docs/sdlc/specs/<slug>.md`: an `## Intent` section from a one-question-at-a-time brainstorm recorded through `state.py`, then requirements and design from `architect` on STRONG (it reads `.ai/policies/`, the constitution, the ADRs and the last lessons file first, and has a refine path for an existing spec), checked against the constitution, instruction files, skills and ADRs, ending with flagged concerns. |
| `/rr-plan` | `<docs/sdlc/specs/<slug>.md>` | The programme plan `docs/sdlc/plans/<slug>.md` — files that change, order of work, risks, proof per requirement, rollback. An existing plan is revised, not overwritten by the template; every text a row changes is grepped for in `tests/` and `tests/fixtures/` and each hit goes into that row's files. |
| `/rr-plan` | `<task in one sentence>` | Measures the task's weight (`state.py weight`), takes the mode, shapes the plan by it (inline in light; in the runtime's plan mode in guarded and full), collects every question, registers the task with `state.py start` and arms the scope guard. |
| `/rr-build` | `[what you want done]` or `--resume` | Does the work of one task — resumes it from its handoff, or plans and starts it through `/rr-plan`. Asks who implements, the session or parallel workers (4.6). Edits inside the task's files, runs each step's tests, shows a bugfix's test failing before the fix, runs the verification once to the end, fixes every failure as one batch. Hands over to `/rr-review` and `/rr-ship` by mode. |
| `/rr-build-all` | `[<docs/sdlc/plans/<slug>.md>]` or `--resume` | Runs a whole programme plan as one task: parallel implementers on BALANCED, the suite once, parallel fixers as one batch, one review at the mode's tier, repeated until it passes; keeps a lessons file `docs/sdlc/specs/<slug>.lessons.md`; the pass past three failed reviews is the human's. |
| `/rr-review` | `[B1,H1 …]` | One adversarial `ai-reviewer` pass at the mode's tier — BALANCED in guarded, STRONG in full, security-focused when domain = 2, in light only when `close` reports a red fact. With finding ids: a scoped re-review of those findings. |
| `/rr-ship` | `[--abandon]` | Offers a simplify pass (4.6), then `state.py close` measures the two facts, applies the mode table, archives the task or, in full mode, requests your approval. Writes the commit message body and suggests the commit; never merges or deploys. |
| `/rr-status` | `[--routing] [--cost [flags]]` | Where the task stands in at most twenty lines, opening with `waiting on you: …` or `waiting on the agent: …`; read-only and model-free. |

### `/rr-status --routing`

Show each installed plan, model and effort by tier, even with no task in flight. You can combine this with `--cost`.

### `/rr-status --cost` flags

| Flag | Shows |
| --- | --- |
| (none) | this project |
| `--all` / `--today` | all projects on this machine / the current UTC day |
| `--session <prefix>` | one session (Claude) or thread (Codex) |
| `--provider auto / claude / codex / both` `[--root <dir>]` | one runtime or both |
| `--task <task-id> [--project DIR]` | one task, from its journal's window |
| `--budgets` | the installed plans' budget tables |
| `--no-cache` | ignore the parse cache for this run |

Only the `rr-*` commands exist: the 3.x aliases (`/ai-init`, `/ai-task`, `/ai-status`, `/ai-audit`, `/project-init`, `/project-update`, `/sdlc-*`, `/usage-report`) were removed in 4.0.

## `state.py`

Installed at `<home>/skills/ai-task/state.py`. The skills call it; you call it for the human-only acts.

| Group | Commands |
| --- | --- |
| task | `start` (`--workflow`, `--amend --files "+<path>" --why`, `--amend --step <id> [--files "+a"] [--tests "+t"] [--after "+s9"] --why "…"`, `--mode … --by`, `--plan-file`, `--batch` / `--no-batch`, `--slug`), `step-done`, `steps`, `batch on / off` (`on` needs `--by`), `verify` (`--scope step --files a,b`, `--scope all`, `--expect fail`, `--after-fix`, `--e2e not-applicable`), `review` (`--verdict --tier --report`; `--unlimited --by`), `choice` (`show`, `ask`, `set`), `close` (`--abandon`) |
| the human's gate | `approve` (`--by`, `--confirm <operation>`), `reject` (`--by --why`) |
| measure and show | `weight` (`--files --goal --declare --json --long --mirror`), `status` (`--json` has a `waiting` key), `handoff` (`--to codex` / `--to claude`, `--print`), `profile` (`--tier`, `set`, `ack`) |
| questions and the dialog | `ask` (`--batch`; prints only the questions it added, then `N pending: Q1, Q3` — the full list is `questions`), `answer` (`--via picker` / `prose`; `--topic SLUG Q1=B --via self`), `questions` (`--sync`), `decision` (`show`, `open` with `--kind commit / setup / install`, `settle`, `fallback`), `consent` (`audit`) |
| storage | `storage` `show`, `export`, `set`, `migrate`, `sync`, `doc` |
| hooks' channel | `event` (refuses the forgeable types) |
| the compact record | `recall --files …`; `memory` `status`, `enable`, `disable`, `export`, `verify`, `show`, `search`, `risks`, `risk add`, `risk close`, `migrate`, `rebuild`, `cleanup`, `restore`, `pack`, `redact` |

**Human-only** — refused from an agent session, allowed in your own terminal or as the dialog's pick: `approve` while a task is in flight, `profile set`, `batch on --by` and any `--by <name>` verdict while the dialog is on and no pick covers it, and `update.py --apply --confirm-delete …`. `memory enable`, `disable`, `cleanup`, `pack`, `redact` and `migrate --move-logs` need the same human route: run from an agent they exit 5. Since 4.3 `batch on --by` without a pick opens a "Batch" decision and the command you pick runs verbatim, once, in the same session (the `batch_set` event records it). `decision open --kind install --command "npx riskrails@X.Y.Z --yes"` offers an update in the dialog; it is refused with the dialog off and, as `INSTALL_DURING_TASK`, while a task is in flight. `/rr-build` and `/rr-spec` put a question through the runtime's question tool when no decision is pending and record the pick with `answer --via picker`. Of these only `memory enable` (`[--author S] [--period P] [--index none|sqlite]`) has a dialog route, and only the one `/rr-setup` opens; `memory enable --share git|local` is for your own terminal.

**Since 4.4.** `start --amend --step <id> … --why "…"` widens one step that is not done yet: files, tests and `after` edges are only added, never removed. A done or unknown step, a cycle, a self edge or an entry starting with `-` is refused, and a refusal writes nothing. In batch an implied edge is printed as `ordered: s12 after s8 (shares a)`; a step in progress that gains an unfinished `after` prints a `note:` that `steps --ready` leaves it out until then. The file-only `start --amend --files` is unchanged. `answer --topic SLUG Q1=B --via self` records the model's own pick on a topic question as `by <runtime> via self` (`questions --sync` keeps the line); `--via self` without `--topic` is refused, and a task's question keeps its earlier routes.

**Since 4.5.** `storage show` prints the mode, the store and the backups; `storage migrate --to <mode>` is a dry run until `--apply`. A storage switch is yours: your own terminal, or your pick in the `/rr-setup` dialog.

**Since 4.6.** `choice` records the workers, research and simplify picks for a task or a topic. `review --unlimited --by <name>` lifts the review limit for one task once the passes are spent; it is yours, and an unattended run cannot use it. `start --plan-doc PATH` stores the approved plan with the task.

**Exit codes you will meet:** 4 a question is pending · 5 rejected, held until the tree changes · 6 `SUITE_BUDGET` · 7 `RUNTIME_HANDOFF_PENDING`.

### Project notes

Use `state.py note search` to find previous decisions and `state.py note status` to inspect the local store. Only a human can bind or unbind feedback. [Notes and recovery](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/notes.md) covers import, verification and export.

## Other tools

| Tool | Does |
| --- | --- |
| `<home>/riskrails/ai-path <path>` | prints which copy of a shared file applies to a project |
| `runtime-gate.py status / clear / quota --json` | the runtime gate's state; re-enable the top model early; the weekly quota |
| `skills/project-update/update.py <root>` | dry run; `--apply`, `--check`, `--check --budget`; `--confirm-delete` and `--confirm-cleanup` are yours |
