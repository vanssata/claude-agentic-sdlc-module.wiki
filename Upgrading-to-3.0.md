# Upgrading to 3.0

3.0 renames the plugin from `claude-agentic` to `riskrails`, replaces the risk tiers with the weight and the three modes, replaces the `/ai-*` and `/sdlc-*` commands with `/rr-*`, ports the guards to one Python process, and moves the task state to `.ai/state/state.json`. Step by step, in this order:

1. **Commit every project's `.ai/`** before anything else; the update tells you when the tree is dirty, and `git restore` is the rollback.
2. **Close or abandon tasks in flight.** A task started by an older version is refused by the new commands as `old surface`; finish it with the version that started it, or drop it with `python3 ~/.claude/skills/ai-task/state.py close --abandon`. Check with `/rr-status`.
3. **Update the home** on every machine, for every runtime:

   ```bash
   npx riskrails@3.0.1              # or: npx -y riskrails@latest --yes
   ```

   It moves `<home>/claude-agentic/` to `<home>/riskrails/`, replaces the old hook entries with `ai-guard.py` and `runtime-gate.py`, retires the old agents and shim files to `backups/<date>/`, and rewrites the managed block. Restart the runtime. In Codex, open `/hooks` and **trust the changed entries** — until you do, nothing is enforced. `--dry-run` shows all of it first.
4. **Update each project:**

   ```
   /rr-setup --update               # dry run first; read it; then --apply
   ```

   Four migrations run inside the dry run, in order, before the merge: `0007` creates `.ai/policies/weight.json`, carrying over the project's edits to its risk-tier table; `0008` renames the managed-block markers and the router's routes; `0009` moves `current.json` to `state.json`; `0010` creates `.ai/policies/dialog.json` with the dialog on. Edited markdown is three-way merged, JSON policies key by key with a confirmation per key; `delete?` proposals are left for you to confirm. The schema becomes 10.
5. **Decide two things the migrations cannot.** Keep the dialog (then amend constitution C5 as `0010` hints) or set `"enabled": false`; and tune the weight table — `domain.modules`, `customer_visible`, `hot_paths`, `needs_step`, `irreversible` — then `state.py weight --mirror`.
6. **Verify**: `/rr-status` shows schema 10 and no task in flight; a `/rr-build` on a small change runs light and closes on the two facts. Commit `.ai/`.

Every machine of a team upgrades the plugin before a project at schema 10 is committed; an older plugin refuses such a project. Rollback and the full migration table are on [[Updates and Adoption]].
