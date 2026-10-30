# Installation and First Task

## Install

```bash
npx riskrails@3.0.1                       # detects Claude Code, Codex, or both; proposes the detected plan
npx riskrails@3.0.1 --target codex        # auto | claude | codex | both
npx riskrails@3.0.1 --plan max --fable no # pro | team-pro | team-max | max | max20 | balanced-max
npx riskrails@3.0.1 --codex-plan plus     # plus | pro | balanced-max
npx riskrails@3.0.1 --context economy     # the plan's compaction window; the context guard also blocks
npx riskrails@3.0.1 --dry-run             # print what would be written, write nothing
npx -y riskrails@latest --yes             # update in place, keeping the recorded plan
```

More options: `--home <dir>` / `--codex-home <dir>` for another runtime home (the installer does not read `CLAUDE_CONFIG_DIR` or `CODEX_HOME`), `--context default`, `--statusline-context no`. From a checkout, `node bin/riskrails.js` takes the same flags.

Pin the version: the hooks it installs see every command an agent runs. It installs the managed block, the plan's settings and limits, the five agents with their tiers baked in, the hooks, the skills, the shared tree at `<home>/riskrails/ai/` and the resolved profile; re-running it updates in place with dated backups. Node 18+ and `python3` are required.

**Which runtimes.** `--target auto` installs for each runtime whose CLI is on `PATH`; `--target both` includes a home whose CLI is not on this shell's `PATH`. With neither CLI found it stops and tells you which `--target` to name.

**The plugin route.** `/plugin install riskrails` carries the skills and hooks only — run `npx` as well. With the plugin alone there is no `ai-reviewer` agent.

Restart the runtime afterwards:

- **Claude Code**: `/skills` lists `rr-setup`, `rr-spec`, `rr-plan`, `rr-build`, `rr-build-all`, `rr-review`, `rr-ship` and `rr-status`; `/hooks` lists `ai-guard.py`, the one guard command.
- **Codex**: `/hooks` shows the hooks — **you must review and trust them there before they run.** Until you do, nothing is enforced.

## Set up a project

```
/rr-setup
```

It scaffolds `docs/sdlc/` and `.ai/`, surveys the code into `.ai/project/` — a light survey by default (it asks what you know, confirms it with `grep` and sends two `ai-discovery` agents to legacy and risks, tests and data); `--survey full` sends six for a codebase new to you — and never touches application code. It ends with three things only you can give it:

- the **Verification commands** in `.ai/policies/testing.md`: `verify_command` (the fast suite, no fail-fast), `step_test_command` (with `{files}`), `e2e_command` or `none` — proposed from the project's own configuration, written only after you say yes;
- the **weight table** in `.ai/policies/weight.json`: the money, identity and personal-data modules, the customer-visible paths, the hot paths, the directories that need a migration step, the irreversible ones — followed by `state.py weight --mirror`;
- the **constitution** in `docs/sdlc/constitution.md`: at most fifteen lines, cited as `C<n>`.

The project's `CLAUDE.md` or `AGENTS.md` gets the managed block once; the rest stays yours. `.ai/policies/dialog.json` ships on. Commit `.ai/`, `docs/sdlc` and `.gitignore`. A repository with Spec Kit, Kiro, Cursor or Copilot files, or an oversized instruction file, starts with `/rr-setup --adopt`.

## A small task, end to end

```
/rr-build fix the typo in the checkout button label
```

1. No task in flight, so `/rr-plan` runs first: it classifies the request (a bugfix), names the files, recalls what the record holds about them, and weighs them:
   ```
   scope          0  1 reference
   behaviour      0  a label (declared)
   reversibility  0  git revert returns everything
   domain         1  templates/** is customer-visible
   novelty        0  nothing new (declared)
   coverage       1  no test names the file
   W 2 → light
   ```
2. **Light**: the plan is inline — the file, the test, the rollback — and `state.py start` registers the task and arms the scope guard. Nobody stops.
3. The session edits. A write to any other file is refused with `SCOPE_CHANGE_REQUIRED`; the answer is `start --amend --files "+<path>" --why "…"`, journaled.
4. `state.py verify --scope all` runs `verify_command` once, to the end, with the log under `.ai/state/logs/`; a light task runs no e2e.
5. `/rr-ship` → `state.py close` measures the two facts and closes without a review. It writes the commit message body from `task.md` and suggests the commit, which is yours: with the dialog on, the `git commit` you pick runs once, verbatim.

## A dangerous task, end to end

```
/rr-build add a 3% surcharge to card payments
```

1. `src/Payment/**` is in the project's `domain.modules`, so domain is 2 — **full**, whatever the sum. `/rr-plan` asks every question the plan depends on now, writes the plan — steps, files, tests, what stays the same, risks, rollback — and, when the design is open, sends `architect` on STRONG. You accept the plan before `start`.
2. `/rr-build` works step by step: each step's own tests (`verify --scope step`), `step-done`, then the suite once and e2e once, every failure fixed as one batch. `verify` re-scores reversibility and domain from the real diff; the mode can only rise.
3. `/rr-review` sends one `ai-reviewer` on STRONG with `focus: security`, bounded to about eighty tool calls. BLOCKER and HIGH in scope are fixed as one batch; MEDIUM and LOW go into the record.
4. `/rr-ship` → `close` records the gate and stops. In the dialog you pick the approval; `close` runs again and archives the task. A tree that changed after the approval invalidates it.
5. The commit is yours. Nothing merged, nothing deployed.

A migration that drops a column, or a production manifest, is `full_irreversible`: the approval is `state.py approve --confirm <operation>` in your own terminal, never the dialog.

## A whole plan as one task

```
/rr-spec checkout-redesign
/rr-plan docs/sdlc/specs/checkout-redesign.md
/rr-build-all docs/sdlc/plans/checkout-redesign.md
```

## Audit, update, cost

```
/rr-setup --audit               # scores the repo against the twelve plays → docs/ai-sdlc-adoption-plan.md
```
```bash
npx -y riskrails@latest --yes   # the home: settings, hooks, agents, the shared tree
```
```
/rr-setup --update              # the project: a dry run, then --apply; migrations first, then the merge
/rr-status --cost               # tokens and cost per task, session, model and tier, from local transcripts
```

In Codex, re-trust the changed hook entries in `/hooks` after every update.
