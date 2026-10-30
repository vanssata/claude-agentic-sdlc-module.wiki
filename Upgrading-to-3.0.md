# Upgrading to 3.0

3.0 renames the plugin from `claude-agentic` to **`riskrails`**, replaces the risk tiers T0–T6 with the **weight** and **three modes**, replaces the `/ai-*` and `/sdlc-*` commands with `/rr-*`, ports the guards to one Python process (`ai-guard.py`), and moves the task state to `.ai/state/state.json`. The old command names stay as aliases for this version.

## What changed

| 2.x | 3.0 |
| --- | --- |
| package / home dir `claude-agentic` | `riskrails`, `<home>/riskrails/` (symlink at the old path for one version) |
| risk tiers T0–T6 in `risk-tiers.json` | six axes → W → **light / guarded / full** in `.ai/policies/weight.json` |
| `/ai-init`, `/ai-task`, `/ai-status`, `/ai-audit` | `/rr-setup`, `/rr-build`, `/rr-status`, `/rr-setup --audit` |
| `/sdlc-intent`, `/sdlc-spec`, `/sdlc-plan` | `/rr-spec` (intent is part of the spec), `/rr-plan` |
| `/project-init`, `/project-update`, `/usage-report` | `/rr-setup`, `/rr-setup --update`, `/rr-status --cost` |
| — | new: `/rr-review`, `/rr-ship`, `/rr-build-all` |
| shell guards `ai-git-guard.sh`, `ai-path-guard.sh`, `ai-scope-guard.sh` | one `ai-guard.py`: decision → git → paths → scope |
| `fable-gate.py`, `codex-model-gate.py` | `runtime-gate.py` |
| — | `dialog-gate.py` and `.ai/policies/dialog.json`: approvals as a pick in the runtime's dialog |
| `.ai/state/current.json` | `.ai/state/state.json` (task schema 7) |
| project schema ≤ 6 | schema **10** |
| a large agent roster (`ai-planner`, `ai-implementer`, `ai-security` …) | five agents: `Explore`, `log-reader`, `ai-discovery`, `ai-reviewer`, `architect` |

## Step by step, in this order

1. **Commit every project's `.ai/`** before anything else; the update tells you when the tree is dirty, and `git restore` is the rollback.
2. **Close or abandon tasks in flight.** A task started by 2.x is refused by the new commands as `old surface`; finish it with the version that started it, or drop it with `python3 ~/.claude/skills/ai-task/state.py close --abandon`. Check with `/rr-status`.
3. **Update the home** on every machine, for every runtime:
   ```bash
   npx riskrails@3.0.1              # or: npx -y riskrails@latest --yes
   ```
   It moves `<home>/claude-agentic/` to `<home>/riskrails/`, replaces the old hook entries with `ai-guard.py` and `runtime-gate.py`, retires the old agents and shim files to `backups/<date>/`, and rewrites the managed block. Restart the runtime. In Codex, open `/hooks` and **trust the changed entries** — until you do, nothing is enforced. `--dry-run` shows all of it first.
4. **Update each project:**
   ```
   /rr-setup --update               # dry run first; read it; then --apply
   ```
   Four migrations run inside the dry run, in order, before the merge: `0007` creates `.ai/policies/weight.json`, carrying over the project's edits to its risk-tier table; `0008` renames the managed-block markers and the router's routes; `0009` moves `current.json` to `state.json`; `0010` creates `.ai/policies/dialog.json` with the dialog on. The schema becomes 10.
5. **Decide two things the migrations cannot.** Keep the dialog (then amend constitution C5 as `0010` hints) or set `"enabled": false`; and tune the weight table — `domain.modules`, `customer_visible`, `hot_paths`, `needs_step`, `irreversible` — then `state.py weight --mirror`.
6. **Verify**: `/rr-status` shows schema 10 and no task in flight; a `/rr-build` on a small change runs light and closes on the two facts. Commit `.ai/`.

Every machine of a team upgrades the plugin before a project at schema 10 is committed; an older plugin refuses such a project.

## Home-side details

- the hook entries naming `ai-git-guard.sh`, `ai-path-guard.sh`, `ai-scope-guard.sh`, `fable-gate.py` or `codex-model-gate.py` are replaced; the old files go to `backups/<date>/`; the statusline wrapper is rewritten;
- the old agents (`ai-context`, `ai-expert`, `ai-implementer`, `ai-indexer`, `ai-planner`, `ai-release`, `ai-risk`, `ai-security`, `ai-tester` and the Codex `*-strong` twins) are retired;
- the `<!-- claude-agentic:start/end -->` block becomes a `riskrails` block; an older `claude-routing` block is removed on the way.

Every other hook, agent and settings key you have is kept. Rollback and the full migration table: [[Updates and Adoption]].
