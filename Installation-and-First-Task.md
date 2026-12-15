# Installation and First Task

## Google Antigravity with Gemini

From a RiskRails 4.8.0 checkout or extracted npm package, use Python 3.11+ and the Antigravity CLI.

```bash
agy plugin validate . --json
agy plugin install .
agy plugin list --json
```

Look for eight skills and one hook group. The loader can warn about files for other clients. It reads the root `hooks.json`. Open the project in Antigravity and run `/rr-status` or `/rr-setup` for a new project. Use `--runtime gemini` in both scaffold commands to create `GEMINI.md` and `.gemini/`.

Antigravity uses a fresh native subagent with `ai/agents/reviewer.md` for reviews. The RiskRails dialog recorder, pending-decision hook and explicit handoff targets are limited to Claude Code and Codex. Run approvals, commits and pushes in a human terminal.

The state command recognizes `GEMINI_CLI`. Gemini support runs through Antigravity. A standalone Gemini CLI extension is outside this release. See [installation and limits](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/installation.md#google-antigravity-with-gemini) for custom paths, worktrees and removal.

## Claude Code and Codex

```bash
npx riskrails@4.8.0                       # detects Claude Code, Codex, or both; proposes the detected plan
npx riskrails@4.8.0 --target codex        # auto | claude | codex | both
npx riskrails@4.8.0 --plan max --fable no # pro | team-pro | team-max | max | ultra | balanced-max
npx riskrails@4.8.0 --codex-plan plus     # free | go | plus | pro-100 | pro-200 | pro-500 | business | balanced-max
npx riskrails@4.8.0 --context economy     # the plan's compaction window; the context guard also blocks
npx riskrails@4.8.0 --statusline own      # keep your own statusline command (default: the plugin's two-line statusline)
npx riskrails@4.8.0 --dry-run             # print what would be written, write nothing
npx -y riskrails@latest --yes             # update in place, keeping the recorded plan
```

More options: `--home <dir>` / `--codex-home <dir>` for another runtime home (the installer does not read `CLAUDE_CONFIG_DIR` or `CODEX_HOME`), `--context default`, `--statusline-context no`. From a checkout, `node bin/riskrails.js` takes the same flags.

**The wizard (from 4.3).** On a terminal the questions are one wizard: a stepper line, one screen per step, a one-line note on the highlighted option, the keys at the bottom. Steps: runtimes (Space toggles each; nothing checked asks again), plan, Fable (Max, Ultra and Team Max only), context, statusline, Codex plan, review; a step a choice makes irrelevant is left out. ↑/k and ↓/j, Home/End or 1–9 move, Enter or → confirms, ←, h or Backspace goes back a step; Esc, q or Ctrl-C stop with nothing written (exit 130). A flag such as `--plan max` only pre-selects its answer: the step is still shown. Enter through every step installs what detection proposes.

The last step is the **review**: "nothing is written until you pick Install", the text `--dry-run` prints for these choices and `same as: <command>`; then Install, Back or Cancel. Only Install writes. A box at the end names the next step (`/rr-setup` in a project) and the same command again for the next machine.

The wizard does not start — the 4.2 menus and typed prompts apply — with `--yes`, with no terminal on stdin, with `RISKRAILS_MENU=off` (or `0`), with `TERM=dumb`, with `--dry-run` and with `--uninstall`. Without a terminal and with `--yes` the output is byte for byte that of 4.2.0. Colour goes to stderr on a terminal only; `NO_COLOR` (non-empty) or `TERM=dumb` turns it off.

Pin the version: the hooks it installs see every command an agent runs. It installs the managed block, the plan's settings and limits, the five agents with their tiers baked in, the hooks, the skills, the shared tree at `<home>/riskrails/ai/` and the resolved profile; re-running it updates in place with backups under `backups/<stamp>/`: `<date>`, or `<date>T<HHMMSS>` (then `-2`, `-3`) when that folder exists — a backup never overwrites another. Node 18+ and Python 3.11+ (`python3`) are required.

**Uninstall (from 4.3).** `npx riskrails@<version> --uninstall [--target T] [--home DIR] [--codex-home DIR] [--dry-run] [--yes]` (any other flag exits 2; without a terminal it needs `--yes` or `--dry-run`, on a terminal it prints the plan and asks `[y/N]`). Nothing is deleted. Settings are edited first, after a copy to `backups/<stamp>/`: our hook entries go, `statusLine` returns to your own command, and any other key goes only where it still equals what the install wrote — each is printed as `removed: settings.json: <key>` with an `earlier:` line naming the oldest settings backup, where a value of yours the install replaced may be. Then the agents, hooks, skills and `riskrails/` move under `backups/<stamp>/`. Printed as `kept:`: changed settings keys, the Codex `config.toml` values, the plugin and every project's `.ai/`. A move that fails stops with what was done and what is left (exit 1); a second run finishes it. Exits: 0, 1, 2, 130.

**Which runtimes.** `--target auto` installs for each runtime whose CLI is on `PATH`; `--target both` includes a home whose CLI is not on this shell's `PATH`. With neither CLI found it stops and tells you which `--target` to name.

**Plan names (from 4.6).** Max 20x is `ultra`; `max20` still works. `--codex-plan pro` is refused, because a ChatGPT login does not say which Pro it is: name `pro-100`, `pro-200` or `pro-500`.

**The plugin route.** `/plugin install riskrails` carries the skills and hooks only — run `npx` as well. With the plugin alone there is no `ai-reviewer` agent. The plugin route and the npm route are separate copies: reinstall both if you use both.

Restart the runtime afterwards:

- **Claude Code**: `/skills` lists `rr-setup`, `rr-spec`, `rr-plan`, `rr-build`, `rr-build-all`, `rr-review`, `rr-ship` and `rr-status`; `/hooks` lists `ai-guard.py`, the one guard command.
- **Codex**: `/hooks` shows the hooks — **you must review and trust them there before they run.** Until you do, nothing is enforced.

## Set up a project

```
/rr-setup
```

First, one dialog asks the options that are not set yet: the runtime, the survey depth, `verify_command` and **project memory** — off, packages, or packages with the SQLite index. With the dialog off, an unattended run or an unverified Codex tool, the same questions are asked in prose. `/rr-setup --options` asks them all again. A memory pick runs as the command you picked, verbatim, once.

Then it scaffolds `docs/sdlc/` and `.ai/`, surveys the code into `.ai/project/` — a light survey by default (it asks what you know, confirms it with `grep` and sends two `ai-discovery` agents to legacy and risks, tests and data); `--survey full` sends six for a codebase new to you — and never touches application code. It ends with three things only you can give it:

- the **Verification commands** in `.ai/policies/verification.md`: `verify_command` (the fast suite, no fail-fast), `step_test_command` (with `{files}`), `e2e_command` or `none` — proposed from the project's own configuration, written only after you say yes;
- the **weight table's project entries** in `.ai/policies/weight.project.json`, laid over the plugin's table: the money, identity and personal-data modules, the customer-visible paths, the hot paths, the directories that need a migration step, the irreversible ones;
- the **constitution** in `docs/sdlc/constitution.md`: at most fifteen lines, cited as `C<n>`.

The project's `CLAUDE.md` or `AGENTS.md` gets the managed block once; the rest stays yours. `.ai/policies/dialog.json` ships on. Commit `.ai/`, `docs/sdlc` and `.gitignore`. `.ai/memory/` and `.ai/reports/` are git-ignored (the record stays local; `.ai/project/` stays in git), so the commit carries policies, rules and project knowledge only. There is no `--adopt` any more: another tool's files stay where they are.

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
/rr-setup --update              # the project: a dry run, then --apply; regenerates from the plugin
/rr-status --cost               # tokens and cost per task, session, model and tier, from local transcripts
```

In Codex, re-trust the changed hook entries in `/hooks` after every update. Details: [[Updates and Adoption]].
