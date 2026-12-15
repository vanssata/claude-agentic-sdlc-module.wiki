# Updates and Adoption

> **`/rr-setup --adopt` was removed in 4.0**, with `adopt.py`, `adopt-map.json` and the `--mode`, `--tool`, `--split-request`, `--split`, `--diff` and `--cleanup` flags of `update.py` (they exit 2). This page is about updates only; the file keeps its name so older links work. A project's own toolbox is no longer inventoried into `policies/toolbox.md`.

`npx riskrails` updates the runtime home and the shared tree at `<home>/riskrails/ai/`. What a project owns is brought up to the installed plugin with one command, **run right after every new install**:

```
/rr-setup --update        # dry run; then --apply; regenerate? and delete? rows wait for a human
```

**Update through the dialog (4.3).** With the dialog on and no task in flight, say "update RiskRails": the session opens `state.py decision open --kind install --command "npx riskrails@X.Y.Z --yes"` and the update runs as the command you pick, once. The update notice reads `Say "update RiskRails" and the session asks you in the dialog`. With the dialog off the notice is the 4.2 one; in a task, `INSTALL_DURING_TASK` — close or abandon it first.

Under the skill: `skills/project-update/update.py <root>` (dry run), `--apply`, `--check` (is the project behind?), `--check --budget` (is an instruction file over its byte budget?). `/rr-status` also says when a project is behind.

4.0 **regenerates instead of migrating**: there are no migrations and no schema ladder. Until you run the update on a project, its old shapes are not read — the weight lacks its `domain.modules`, no `verify_command` is found, and a task in the old state file is not scope-guarded.

## Shared vs project-owned

The shared tree (policies, agent contracts, templates; 27 files) is read from the home unless the project keeps its own copy under `.ai/` — then it overrides and stops receiving updates; `<home>/riskrails/ai-path <path>` prints which copy applies.

Project-owned: `.ai/project/*.md`, `weight.project.json` (with the generated `weight.md` beside it), `dialog.json`, `path-guard.json`, `verification.md`, `testing.md`, `coding.md`, `safety.md`, `security.md`, `memory.json` (once memory is enabled), `storage.json` and `workers.json` (once you chose them), `.ai/AGENTS.md`, `.ai/rules/`, `.ai/VERSION`, `.ai/state/`, `.ai/reports/`, `.ai/memory/`, `docs/sdlc/` and the managed block. `.ai/reports/` and `.ai/memory/` are local (git-ignored) by default.

## How a file is updated

| The project file is | What happens |
| --- | --- |
| missing | created |
| a version the plugin once shipped | `regenerate` — replaced; nobody edited it |
| generated, but edited | `regenerate?` — waits for a human's `--confirm-delete`; the original is first copied to `.ai/reports/project-update-<date>/original/` |
| `weight.md` | rendered from the plugin's table with `weight.project.json` laid over it |
| a rule source `.ai/rules/<slug>.md` | `delete?` (`[rules]`): the update does not keep rule sources; confirming deletes it and its rendered blocks |
| `.ai/project/**`, `.ai/state`, `.ai/reports`, `.ai/memory`, `docs/sdlc`, `verification.md`, `weight.project.json`, `dialog.json`, `CLAUDE.md` outside the block, `.claude/settings.json` | kept, never rewritten |
| a file the update keeps but cannot read | `KEPT_UNREADABLE`, exit 6: nothing is written until it is fixed or removed |
| a shared file the plugin once shipped, unedited | `delete?` — the project reads the shared tree instead, once a human confirms |
| a shared file the project edited | kept as an override, with a hint: it no longer receives the plugin's changes |
| old run logs, files of abandoned or idle tasks | `[cleanup]` rows, settled only by `--apply --confirm-cleanup <name>` in your own terminal |

`--confirm-delete` and `--confirm-cleanup` are the human's: from an agent session they exit 5 (`CONFIRM_REFUSED`).

**The one conversion left.** A project that still carries the mixed `testing.md` and `weight.json` of a 3.x tree gets `verification.md` (the command lines of `testing.md`, verbatim) and `weight.project.json` (what its `weight.json` changed against the plugin's table), once.

**From 4.2 to 4.3.** No migration, schema still 12. The update replaces an unedited `.ai/policies/coding.md` with the new template (three lines on what a function is); an edited copy waits for you (`regenerate?`). Install backups of the home go to `backups/<date>/`, and a second one of a day to `backups/<date>T<HHMMSS>/` (then `-2`, `-3`) instead of sharing the first one's folder.

**Upgrading to 4.4.0.** `npx riskrails@4.4.0` brings the spec and lessons templates and the skills; `/rr-setup --update` brings the new `.ai/policies/testing.md` (a pty test waits for its output with a timeout, never a sleep), and an edited copy waits for you.

**Upgrading to 4.5.0.** `/rr-setup --update` brings the new `.ai/policies/safety.md`; an edited copy waits for you. Switching to a database mode is your choice ([[Architecture and Shared State]]).

**Upgrading to 4.6.0.** `npx riskrails@4.6.0`; on Codex pick your Pro tier. A script that passes `--codex-plan pro` must name `pro-100`, `pro-200` or `pro-500`. A task in flight keeps running without workers.

**Upgrading from 4.6 to 4.8.0.** Run `npx riskrails@4.8.0` for each runtime and `/rr-setup --update` in each project. Review changed hooks in Codex with `/hooks`. Check the installed profiles with `/rr-status --routing`. Notes are optional and stay in the primary checkout under `.ai/local/`, even when task history is shared.

**The record is local (4.2).** The update appends `.ai/memory/` and `.ai/reports/` to `.gitignore` of an existing project (unless the negations are already there) and prints a hint. Files git already tracks stay tracked until you untrack them (`git rm -r --cached --ignore-unmatch .ai/memory .ai/reports`, yours to run), or you keep sharing with `state.py memory enable --share git` ([[Architecture and Shared State]]).

## Schema

`.ai/VERSION` carries the project's schema; the current one is **12**. 4.0 refuses a tree that still holds an old shape it detects (the old task-state file without `state.json`, a risk-tier policy without a weight table, an old `claude-agentic` or `Codex-agentic` marker) with `KEPT_UNREADABLE`, naming the file. Any other older tree is regenerated without the conversions it missed. **A project last updated before 3.1.0 goes through 3.1.0 first**: install `npx riskrails@3.1.0`, run `/rr-setup --update` with it, then install 4.x and run it again. Every machine of a team upgrades the plugin before a project at a newer schema is committed; an older plugin refuses it with exit 2.

## Exit codes of `update.py`

| Exit | Means |
| --- | --- |
| 0 | done; with `--check`, the project is current |
| 1 | `--check`: an update is pending; `--check --budget`: an instruction file is over its budget |
| 2 | usage error (a removed flag exits 2 too), missing templates, or an unreadable or newer `.ai/VERSION` |
| 3 | an apply aborted part-way; nothing after the failing item was written |
| 5 | `--confirm-delete` or `--confirm-cleanup` without a human |
| 6 | a kept file cannot be read (`KEPT_UNREADABLE`); nothing written |

## Rollback

Commit `.ai/` before the run, then:

```bash
git restore --source=<commit before the update> --staged --worktree -- .ai
```

Without a commit, the originals under `.ai/reports/project-update-<date>/original/` bring replaced or deleted files back, and nothing else. Roll projects back before installing an older plugin.

Full reference: [docs/project-update.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/project-update.md).
