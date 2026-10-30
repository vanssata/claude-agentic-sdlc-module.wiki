# Commands

The same commands in Claude Code and Codex. Each is a skill under `<home>/skills/`; every one of them drives `state.py`, the deterministic state machine.

| Command | What it does | Writes |
| --- | --- | --- |
| `/rr-setup` | Scaffolds `docs/sdlc/` and `.ai/`, surveys the code into `.ai/project/` (light, or `--survey full`), proposes the Verification commands, the weight table's project entries and the constitution. Read-only towards application code. | `.ai/`, `docs/sdlc/`, the managed block |
| `/rr-setup --update` | Brings a project's files up to the installed plugin: migrations, three-way merges, the managed block. Dry run first, then `--apply`. | project-owned files under `.ai/` |
| `/rr-setup --adopt` | Moves a foreign AI-tool structure (Spec Kit, Kiro, Cursor, Copilot, AI-DLC, an oversized `CLAUDE.md`/`AGENTS.md`) — or the project's own toolbox — into this layout with nothing lost. | `docs/sdlc/`, `.ai/`, originals under `.ai/reports/adopt-<date>/` |
| `/rr-setup --audit` | Scores the repository against the twelve plays of the AI-native SDLC. | `docs/ai-sdlc-adoption-plan.md` only |
| `/rr-spec <idea>` | A one-question-at-a-time brainstorm recorded through `state.py` → `## Intent`, then requirements and design from `architect` on STRONG, checked against the constitution, ending with flagged concerns. Accepts an existing `docs/sdlc/intent/<slug>.md`. | `docs/sdlc/specs/<slug>.md` |
| `/rr-plan <spec>` | The programme plan: files that change, order of work, risks, proof per requirement, rollback. | `docs/sdlc/plans/<slug>.md` |
| `/rr-plan <task>` | Weighs one task (`state.py weight`), takes its mode, shapes the plan by the mode, collects every question, registers the task with `state.py start` and arms the scope guard. | `.ai/state/state.json`, `.ai/reports/<id>/` |
| `/rr-build <request>` | Does the work of one task, or resumes it from the handoff; runs `/rr-plan` first when no task is in flight. Edits inside the task's files, each step's tests, the suite once to the end, failures as one batch. Hands over to `/rr-review` and `/rr-ship` by mode. | application code (in scope only) |
| `/rr-build-all <plan>` | Runs a whole programme plan as one task: parallel implementers on BALANCED, one suite run, parallel fixers, review loop until it passes or the budget stops at the human. | application code |
| `/rr-review` | One adversarial `ai-reviewer` pass at the mode's tier; records FINDINGS and VERDICT; in-scope BLOCKER/HIGH fixed as one batch. | `task.md` §Review (via `state.py`) |
| `/rr-ship` | `state.py close` on the two facts; archives the task or, in full mode, requests your approval. Writes the commit message body and suggests the commit. Never merges or deploys. | the archived task |
| `/rr-status` | Where the task stands in ≤ 20 lines; read-only, model-free. | nothing |
| `/rr-status --cost` | Token usage and cost per task, session, model and tier from local Claude Code and Codex transcripts. | nothing |

## `state.py` — the commands under the skills

Installed at `~/.claude/skills/ai-task/state.py` (or the Codex home). Skills call it; you call it for human-only acts.

| Group | Commands |
| --- | --- |
| task | `start` (`--amend`, `--mode … --by`, `--plan-file`, `--batch`, `--slug`), `step-done`, `steps`, `batch`, `verify`, `review`, `close` (`--abandon`) |
| human gate | `approve` (`--by`, `--confirm <operation>`), `reject` |
| measure / show | `weight` (`--files --goal --declare --json --long --mirror`), `status`, `handoff` (`--to codex` / `--to claude`), `profile` |
| questions & dialog | `ask`, `answer`, `questions` (`--sync`), `decision show / settle / fallback`, `consent audit` |
| record | `recall --files …`, `memory enable / search / show / risks / risk add / risk close` |

Human-only (refused from an agent, allowed as the dialog's pick or in your terminal): `approve` while a task is in flight, `profile set`, any `--by <name>` verdict while the dialog is on, `memory enable`, and `update.py --apply --confirm-delete …`.

## Old names (aliases for one version)

| 2.x | 3.0 |
| --- | --- |
| `/ai-init`, `/project-init` | `/rr-setup` |
| `/project-update` | `/rr-setup --update` |
| `/ai-audit` | `/rr-setup --audit` |
| `/ai-task` | `/rr-build` |
| `/ai-status` | `/rr-status` |
| `/usage-report` | `/rr-status --cost` |
| `/sdlc-intent`, `/sdlc-spec` | `/rr-spec` |
| `/sdlc-plan` | `/rr-plan` |
