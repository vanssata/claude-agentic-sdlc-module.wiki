# Upgrading to 3.0

> **Historical page.** Today's version is 4.8.0. To upgrade now, install 4.x and run `/rr-setup --update` in each project right away; a project last updated before 3.1.0 goes through 3.1.0 first (`npx riskrails@3.1.0`, `/rr-setup --update`, then 4.x and `/rr-setup --update` again) — see [CHANGELOG 4.0.0](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/CHANGELOG.md) and [[Updates and Adoption]]. The README has the steps under "Upgrade to 4.0". What follows is how 3.0 was done; the migrations it mentions no longer exist in 4.x.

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

   Four migrations ran inside the dry run, in order, before the merge: `0007` created `.ai/policies/weight.json`, carrying over the project's edits to its risk-tier table; `0008` renamed the managed-block markers and the router's routes; `0009` moved `current.json` to `state.json`; `0010` created `.ai/policies/dialog.json` with the dialog on. The schema became 10.
5. **Decide two things the migrations cannot.** Keep the dialog (then amend constitution C5) or set `"enabled": false`; and tune the weight table, then `state.py weight --mirror`.
6. **Verify**: `/rr-status` shows no task in flight; a `/rr-build` on a small change runs light and closes on the two facts. Commit `.ai/`.

In 4.x the alias commands (`/ai-*`, `/sdlc-*`, `/project-*`, usage-report) are removed: use the `/rr-*` commands.
