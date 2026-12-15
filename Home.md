# RiskRails

**Version 4.8.0** · runtimes: Claude Code | Codex | Google Antigravity · license MIT · [release v4.8.0](https://github.com/vanssata/claude-agentic-sdlc-module/releases/tag/v4.8.0)

**Let an AI agent work on your legacy production code without the agent widening its own scope, reading a production secret, force-pushing or deploying.**

**RiskRails** (`riskrails`) is a plugin for **Claude Code, Codex and Google Antigravity with Gemini**, built for codebases with undocumented business rules, old workarounds and behaviour customers rely on today. Each change is **weighed** on six axes and runs in one of three modes — light, guarded, full — so a typo fix stays a one-line edit and a payment change gets a written plan, an adversarial review and a human's approval. Risky actions are stopped by a hook, not by a polite request in a prompt.

```bash
npx riskrails@4.8.0   # detects Claude Code, Codex or both (Node 18+, Python 3.11+)
```

For [Antigravity with Gemini](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/installation.md#google-antigravity-with-gemini), run `agy plugin install .` from the 4.8.0 release directory.

Then, in any project: `/rr-setup` once, and `/rr-build <what you want>` for every change. Coming from 3.x? Run `/rr-setup --update` in each project right after installing; [[Upgrading to 3.0]] points to the steps.

## What you get

- **Guards, not guidelines.** A hook on matched tool calls refuses an edit outside the task's files, a read of a production secret, a force push, a push to a protected branch, a deploy command, `npm publish`. No agent merges or deploys; a commit, a push or an approval runs only as the command you picked in the runtime's own dialog, verbatim, once — or you run it yourself.
- **Weight, not ceremony.** Scope, reversibility and coverage are measured from the tree; behaviour, domain and novelty are declared with evidence. The sum picks the mode, the mode picks who plans, who reviews and whether you sign off. The mode only rises during a task; lowering it is yours.
- **Deterministic gates.** `state.py` measures and refuses; no model decides whether a step stayed in scope, whether the suite is green on this tree, or whether a budget is spent. Every decision is in a journal a human can read.
- **Cheap by default.** Readers on the cheapest model, the session on the one that thinks, the top tier only on a named trigger, one short always-loaded file per runtime. `/rr-status --cost` shows where the tokens went, at zero model cost.
- **One shared `.ai/` tree.** Start a task in Claude Code and finish it in Codex; the knowledge base, the policies and the task state are shared. The record of every closed task stays on your machine by default and travels through git only when you opt in.

Tuned for **one developer who knows the codebase**, on a Claude Pro, Max or Team plan, or a ChatGPT Plus or Pro plan, following the [AI-native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook).

The guards have limits: read [[Known Risks]] before relying on them. What is decided but not built is in [ROADMAP.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/ROADMAP.md).

## What changed since 3.0

| Version | In one line |
| --- | --- |
| 4.0 | regenerates a project instead of migrating it: no migrations, no `--adopt`, no alias commands; schema 12 |
| 4.0.1 | the first 4.0 on npm (`v4.0.0` was tagged, never published) |
| 4.1 | the installer asks with arrow-key menus; `/rr-setup` asks its options, project memory among them, in one dialog |
| 4.2 | the record is local by default; a long task seal fits one line again; a version bump merged to `main` is released by CI |
| 4.3 | a user without a terminal takes a task's routine decisions from the question dialog and sees what waits on them; the installer is a step wizard with a review before it writes, and `--uninstall` |
| 4.4 | the lessons of the 4.3 build go into the base workflow: a wrong step is widened in place with `start --amend --step`, `/rr-build-all` keeps a standing lessons file, and the model's own pick is recorded as its own |
| 4.5 | five storage modes: the record in files or in one SQLite database, local or shared through PostgreSQL |
| 4.6 | you choose who implements, the session or parallel workers; planning in plan mode; a simplify pass before close; the current Claude and ChatGPT plan names |
| 4.8 | Google Antigravity with Gemini, local project notes, a choice of architect model and `/rr-status --routing` for Claude Code and Codex |

Every change: [CHANGELOG.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/CHANGELOG.md).

## Use

Run `/rr-status --routing` before starting a task to check the installed plans. [Project notes](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/notes.md) carry feedback across worktrees. Only feedback you bind becomes a rule.

The eight shared skills work across all three clients.

| You want to | Run |
| --- | --- |
| set up `.ai/` in a project, or bring it up to the installed plugin | `/rr-setup`, `/rr-setup --update` |
| answer the setup options again | `/rr-setup --options` |
| score the repository against the twelve plays | `/rr-setup --audit` |
| turn an idea into intent, requirements and design | `/rr-spec <idea>` |
| plan a spec into tasks, or one task into a mode and a start | `/rr-plan <spec or task>` |
| do the work, or resume it | `/rr-build <request>` (no task in flight: it runs `/rr-plan` first) |
| run a whole plan as one task | `/rr-build-all docs/sdlc/plans/<slug>.md` |
| review the change | `/rr-review` — guarded and full, or when `close` asks |
| close the task, get the human's approval | `/rr-ship` |
| see where the task stands, or what it cost | `/rr-status`, `/rr-status --cost` |

## Wiki pages

| Page | About |
| --- | --- |
| [[Installation and First Task]] | install (the wizard), uninstall, `/rr-setup`, a light and a full task, a batch build, the audit, the update, the bill |
| [[Upgrading to 3.0]] | the 3.0 upgrade steps (history), and the pointer to the 4.0 upgrade |
| [[Lifecycle]] | `/rr-spec` → `/rr-plan` → `/rr-build` → `/rr-review` → `/rr-ship`; the two facts, the dialog, batch, the record |
| [[Commands]] | every `rr-*` command and flag, and the `state.py` commands under them |
| [[Weight and Modes]] | the six axes, the three modes, what is measured and what is declared, tuning the table |
| [[Workflows]] | feature, bugfix, refactoring, hotfix, investigation |
| [[Agents]] | the five agents, their contracts, the escalation ladder |
| [[Hooks and Safety]] | every rule the guards enforce, their configuration and limits |
| [[Model Routing and Context]] | the tiers per plan and runtime, the runtime gate, the context |
| [[Architecture and Shared State]] | the installed home, `.ai/`, the state, the compact record, the two adapters |
| [[Updates and Adoption]] | `/rr-setup --update`: what is regenerated, what is kept, the rollback (`--adopt` is gone) |
| [[Known Risks]] | what the guards do not protect against, and what to do about it |
| [[Troubleshooting]] | why something was blocked, and how to change it |
| [[Tests and Contributing]] | the test suites, contributing, releases, security, license |

## Documentation in the repository

| File | About |
| --- | --- |
| [docs/getting-started.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/getting-started.md) | the first hour: install, `/rr-setup`, a light and a full task, a batch build, the update, the bill |
| [docs/installation.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/installation.md) | every installer option, what it installs per runtime, what loads on every turn, the limits it sets |
| [docs/project-update.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/project-update.md) | shared versus project-owned files, how a file is regenerated, what is kept, the rollback |
| [docs/architecture.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/architecture.md) | how the pieces fit: the installed home, `.ai/`, the pipeline, the state, the hooks, the two adapters |
| [docs/weight.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/weight.md) | the six axes, the three modes, what is measured and what is declared, tuning the table |
| [docs/workflows.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/workflows.md) | feature, bugfix, refactoring, hotfix, investigation |
| [docs/agents.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/agents.md) | the five agents, their contracts, the escalation ladder |
| [docs/routing.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/routing.md) | the tiers per plan and runtime, the runtime gate, the Codex differences |
| [docs/hooks.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hooks.md) | every rule the guards enforce, their configuration and limits |
| [docs/hook-performance.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hook-performance.md) | the hot path's budget and how a change is proved behaviour-preserving |
| [docs/local-memory.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/local-memory.md) | the compact record: task ids, packages, recall, sharing through git, the pre-push check |
| [docs/known-risks.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/known-risks.md) | what the guards do not protect against, and what to do about it |
| [docs/faq.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/faq.md) | why something was blocked, and how to change it |
| [docs/glossary.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/glossary.md) | the words the dialog, the statusline and `/rr-status` use, and what still needs a terminal |
| [docs/dialog-probe.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/dialog-probe.md) | the checklist for Remote Control, the desktop app and the web — not yet filled |
| [CHANGELOG.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/CHANGELOG.md) | what changed in each release, and the upgrade notes |
| [docs/sdlc/README.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/sdlc/README.md) | the spec → plan → build artefacts in a project |
| [ROADMAP.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/ROADMAP.md) | what is decided but not built; the open rows |

Site: [vanssata.github.io/claude-agentic-sdlc-module](https://vanssata.github.io/claude-agentic-sdlc-module/) · [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md)
