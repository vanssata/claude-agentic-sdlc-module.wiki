# Updates and Adoption

`npx riskrails` updates the runtime home and the shared tree at `<home>/riskrails/ai/`. What a project owns is brought up to the installed plugin with one command:

```
/rr-setup --update        # dry run, confirm the policy changes, --apply, merge conflicts
```

Under the skill: `skills/project-update/update.py <root>` (dry run), `--apply`, `--check` (is the project behind?), `--check --budget` (is an instruction file over its byte budget?). `/rr-status` also says when a project is behind.

## Shared vs project-owned

The shared tree (policies, agent contracts, workflows, templates) is read from the home unless the project keeps its own copy under `.ai/` — then it overrides and stops receiving updates; `<home>/riskrails/ai-path <path>` prints which copy applies.

Project-owned: `.ai/project/*.md`, `weight.json` + `weight.md`, `dialog.json`, `path-guard.json`, `testing.md`, `coding.md`, `safety.md`, `security.md`, `memory.json`, `.ai/AGENTS.md`, `.ai/rules/`, `.ai/VERSION`, `.ai/state/`, `.ai/reports/`, `.ai/memory/`, `docs/sdlc/` and the managed block.

## How a file is updated

| The project file is | What happens |
| --- | --- |
| missing | created |
| a version the plugin once shipped | replaced — nobody edited it |
| edited, markdown | three-way merged; every edit kept |
| edited, JSON policy | merged key by key; your value wins; each change confirmed |
| edited where the plugin changed the same lines | left alone; the plugin's version goes to `.ai/local/plugin-update/` |
| `.ai/project/**`, `CLAUDE.md` outside the block, `.claude/settings.json` | never touched |
| proposed for deletion | listed as `delete?` until a human runs `update.py <root> --apply --confirm-delete <name>` in their own terminal |

## Schema and migrations

`.ai/VERSION` carries the project's schema; the current one is **10**. Migrations run in order inside the dry run, before the merge, and the version is written last.

| Schema | Migration | What it does |
| --- | --- | --- |
| 1–6 | `0001`–`0006` | schema file, journal, context diet, deterministic gates, runtimes and plans, shared files |
| 7 | `0007_weight_model` | creates `.ai/policies/weight.json`, carrying over your risk-tier edits |
| 8 | `0008_renames` | `claude-agentic` → `riskrails` in the managed-block markers and the router |
| 9 | `0009_state_file` | `.ai/state/current.json` → `state.json` |
| 10 | `0010_dialog_switch` | creates `.ai/policies/dialog.json` with the dialog on — decide on it and amend constitution C5 if you keep it |

Every machine of a team upgrades the plugin before a schema-10 project is committed; an older plugin refuses it with exit 2. The 2.x → 3.0 walkthrough is [[Upgrading to 3.0]].

## Rollback

Commit `.ai/` before the run, then:

```bash
git restore --source=<commit before the migration> --staged --worktree -- .ai
```

Without a commit, the originals under `.ai/reports/project-update-<date>/original/` bring deleted files back; write the schema back by hand (`printf '9\n' > .ai/VERSION`) or an older plugin refuses the project.

## Adopting another AI tool's layout

```
/rr-setup --adopt         # dry run: every file mapped through adopt-map.json, nothing written
```

Spec Kit (`.specify/`, `specs/`), Kiro (`.kiro/`), Cursor (`.cursorrules`, `.cursor/rules/`), Copilot (`.github/copilot-instructions.md`), AI-DLC, or an oversized `CLAUDE.md` / `AGENTS.md`. `--adopt --diff` prints the diff; `--adopt --apply` moves the content into `docs/sdlc/` and `.ai/`, keeps originals under `.ai/reports/adopt-<date>/original/` and checks that **no line is lost** and no reference points at an old path. `--mode coexist` only routes to the files; `--tool` limits the run; `--split proposal|fallback` handles an oversized instruction file. Foreign files are deleted only by a separate `--adopt --cleanup` with `--apply --confirm-delete` typed by a human outside the agent.

The same flag reads the project's **own** toolbox — skills, hooks, agents, scripts — into `.ai/policies/toolbox.md` and router rows, so the pipeline uses them.
