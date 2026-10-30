# Installation and First Task

## 1. Install

```bash
npx riskrails@3.0.1                       # detects Claude Code, Codex, or both; proposes the detected plan; Enter confirms
npx riskrails@3.0.1 --target codex        # auto | claude | codex | both
npx riskrails@3.0.1 --plan max --fable no # pro | team-pro | team-max | max | max20 | balanced-max
npx riskrails@3.0.1 --codex-plan plus     # plus | pro | balanced-max
npx riskrails@3.0.1 --context economy     # the plan's compaction window; the context guard also blocks
npx riskrails@3.0.1 --dry-run             # print what would be written, write nothing
npx -y riskrails@latest --yes             # update in place, keeping the recorded plan
```

Node 18+ and `python3` are required. **Pin the version**: the hooks it installs see every command an agent runs.

The installer writes the managed block into `~/.claude/CLAUDE.md` (or `~/.codex/AGENTS.md`), the plan's settings and limits, the five agents with their tiers baked in, the hooks, the skills and the shared tree under `<home>/riskrails/`. Re-running it updates in place with dated backups under `<home>/backups/<date>/`.

Restart the runtime, then check:

- **Claude Code**: `/skills` lists `rr-setup`, `rr-spec`, `rr-plan`, `rr-build`, `rr-build-all`, `rr-review`, `rr-ship`, `rr-status` (plus the deprecated aliases); `/hooks` lists `ai-guard.py`.
- **Codex**: open `/hooks` and **review and trust the entries** — until you do, nothing is enforced.

**The plugin route.** `/plugin install riskrails` carries the skills and hooks only; run `npx riskrails` as well — the plugin format cannot carry the agents, the plan profile, the managed block or the settings. Without `npx` there is no `ai-reviewer` agent.

Every option, every limit and what loads on every turn: [docs/installation.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/installation.md). Coming from 2.x? Read [[Upgrading to 3.0]] first.

## 2. Set up a project

```
/rr-setup
```

It scaffolds `docs/sdlc/` and `.ai/` and surveys the code into `.ai/project/` — a light survey by default (it asks what you know, confirms it with `grep` and sends two `ai-discovery` agents to legacy/risks and tests/data); `--survey full` sends six. It **never touches application code**. It ends with three things only you can give it:

- the **Verification commands** in `.ai/policies/testing.md`: `verify_command` (the fast suite, no fail-fast), `step_test_command` (with `{files}`), `e2e_command` or `none`;
- the **weight table** in `.ai/policies/weight.json`: money/identity/personal-data modules, customer-visible paths, hot paths, directories that need a migration step, irreversible ones — then `state.py weight --mirror`;
- the **constitution** in `docs/sdlc/constitution.md`: at most fifteen non-negotiable principles, cited as `C<n>`.

`.ai/policies/dialog.json` ships **on**, so approvals and guarded git commands come to you as a question in the runtime's own dialog. Commit `.ai/`, `docs/sdlc` and `.gitignore`.

A repository that already carries Spec Kit, Kiro, Cursor or Copilot files, or an oversized instruction file, starts with `/rr-setup --adopt` instead ([[Updates and Adoption]]).

## 3. A first task (light)

```
/rr-build fix the typo in the checkout button label
```

1. No task in flight, so `/rr-plan` runs first: it classifies the request (bugfix), names the files, recalls the record, and weighs them:
   ```
   scope          0  1 reference
   behaviour      0  a label (declared)
   reversibility  0  git revert returns everything
   domain         1  templates/** is customer-visible
   novelty        0  nothing new (declared)
   coverage       1  no test names the file
   W 2 → light
   ```
2. **Light**: an inline plan; `state.py start` registers the task and arms the scope guard. Nobody stops.
3. The session edits. A write to any other file is refused with `SCOPE_CHANGE_REQUIRED`; the answer is `start --amend --files "+<path>" --why "…"`, journaled.
4. `state.py verify --scope all` runs `verify_command` once, to the end, log under `.ai/state/logs/`.
5. `/rr-ship` → `state.py close` measures the **two facts** — the suite is green on this tree, every changed file is inside the task — and closes without a review. It writes the commit message body and suggests the commit, which is yours.

## 4. A dangerous task (full)

```
/rr-build add a 3% surcharge to card payments
```

`src/Payment/**` is in `domain.modules` → domain 2 → **full**. `/rr-plan` asks every question now, writes the plan (steps, files, tests, what stays the same, risks, rollback), sends `architect` on STRONG when the design is open, and you accept it. `/rr-build` works step by step with each step's tests, then the suite and e2e once. `/rr-review` sends one `ai-reviewer` on STRONG with `focus: security`. `/rr-ship` records the gate; you approve in the dialog. A migration that drops a column is `full_irreversible`: approve with `state.py approve --confirm <operation>` in your own terminal.

## Next

[[Lifecycle]] · [[Commands]] · [[Weight and Modes]] · [[Troubleshooting]]
