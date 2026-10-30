# RiskRails

**Version 3.0.1** · runtimes: Claude Code | Codex · license MIT · [release v3.0.1](https://github.com/vanssata/claude-agentic-sdlc-module/releases/tag/v3.0.1)

**Let an AI agent work on your legacy production code without the agent widening its own scope, reading a production secret, force-pushing or deploying.**

**RiskRails** (`riskrails`) is a plugin for **Claude Code and Codex**, built for codebases with undocumented business rules, old workarounds and behaviour customers rely on today. Each change is **weighed** on six axes and runs in one of three modes — light, guarded, full — so a typo fix stays a one-line edit and a payment change gets a written plan, an adversarial review and a human's approval. Risky actions are stopped by a hook, not by a polite request in a prompt.

```bash
npx riskrails@3.0.1   # detects Claude Code, Codex or both (Node 18+, python3)
```

Then, in any project: `/rr-setup` once, and `/rr-build <what you want>` for every change.

## What you get

- **Guards, not guidelines.** One hook on every tool call refuses an edit outside the task's files, a read of a production secret, a force push, a push to a protected branch, a deploy command, `npm publish`. No agent merges or deploys; a commit, a push or an approval runs only as the command you picked in the runtime's own dialog, verbatim, once — or you run it yourself.
- **Weight, not ceremony.** Scope, reversibility and coverage are measured from the tree; behaviour, domain and novelty are declared with evidence. The sum picks the mode, the mode picks who plans, who reviews and whether you sign off. The mode only rises during a task; lowering it is yours.
- **Deterministic gates.** `state.py` measures and refuses; no model decides whether a step stayed in scope, whether the suite is green on this tree, or whether a budget is spent. Every decision is in a journal a human can read.
- **Cheap by default.** Readers on the cheapest model, the session on the one that thinks, the top tier only on a named trigger, one short always-loaded file per runtime. `/rr-status --cost` shows where the tokens went, at zero model cost.
- **One `.ai/` tree for both runtimes.** Start a task in Claude Code and finish it in Codex; the knowledge base, the policies, the task state and the compact record of every closed task are shared.

Tuned for **one developer who knows the codebase**, on a Claude Pro, Max or Team plan, or a ChatGPT Plus or Pro plan, following the [AI-native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook).

The guards have limits: read [[Known Risks]] before relying on them. What is decided but not built is in [ROADMAP.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/ROADMAP.md).

## Use

The same commands in both runtimes:

| You want to | Run |
| --- | --- |
| set up `.ai/` in a project, or bring it up to the installed plugin | `/rr-setup`, `/rr-setup --update` |
| move another AI tool's files, or the project's own toolbox, into this layout | `/rr-setup --adopt` |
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
| [[Installation and First Task]] | install, `/rr-setup`, a light and a full task, a batch build, the audit, the update, the bill |
| [[Upgrading to 3.0]] | the upgrade steps, in order |
| [[Lifecycle]] | `/rr-spec` → `/rr-plan` → `/rr-build` → `/rr-review` → `/rr-ship`; the two facts, the dialog, batch, the record |
| [[Commands]] | every `rr-*` command and flag, and the `state.py` commands under them |
| [[Weight and Modes]] | the six axes, the three modes, what is measured and what is declared, tuning the table |
| [[Workflows]] | feature, bugfix, refactoring, hotfix, investigation |
| [[Agents]] | the five agents, their contracts, the escalation ladder |
| [[Hooks and Safety]] | every rule the guards enforce, their configuration and limits |
| [[Model Routing and Context]] | the tiers per plan and runtime, the runtime gate, the context |
| [[Architecture and Shared State]] | the installed home, `.ai/`, the state, the compact record, the two adapters |
| [[Updates and Adoption]] | `/rr-setup --update`, the migrations and their rollback, `--adopt` |
| [[Known Risks]] | what the guards do not protect against, and what to do about it |
| [[Troubleshooting]] | why something was blocked, and how to change it |
| [[Tests and Contributing]] | the test suites, contributing, security, license |

## Documentation in the repository

| File | About |
| --- | --- |
| [docs/getting-started.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/getting-started.md) | the first hour: install, `/rr-setup`, a light and a full task, a batch build, the update, the bill |
| [docs/installation.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/installation.md) | every installer option, what it installs per runtime, what loads on every turn, the limits it sets |
| [docs/project-update.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/project-update.md) | shared versus project-owned files, how a file is updated, the migrations and their rollback, `--adopt` |
| [docs/architecture.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/architecture.md) | how the pieces fit: the installed home, `.ai/`, the pipeline, the state, the hooks, the two adapters |
| [docs/weight.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/weight.md) | the six axes, the three modes, what is measured and what is declared, tuning the table |
| [docs/workflows.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/workflows.md) | feature, bugfix, refactoring, hotfix, investigation |
| [docs/agents.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/agents.md) | the five agents, their contracts, the escalation ladder |
| [docs/routing.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/routing.md) | the tiers per plan and runtime, the runtime gate, the Codex differences |
| [docs/hooks.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hooks.md) | every rule the guards enforce, their configuration and limits |
| [docs/hook-performance.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hook-performance.md) | the hot path's budget and how a change is proved behaviour-preserving |
| [docs/local-memory.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/local-memory.md) | the compact record: task ids, packages, recall, the pre-push check, migration |
| [docs/known-risks.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/known-risks.md) | what the guards do not protect against, and what to do about it |
| [docs/faq.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/faq.md) | why something was blocked, and how to change it |
| [docs/sdlc/README.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/sdlc/README.md) | the spec → plan → build artefacts in a project |
| [ROADMAP.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/ROADMAP.md) | what is decided but not built; the open rows |

Site: [vanssata.github.io/claude-agentic-sdlc-module](https://vanssata.github.io/claude-agentic-sdlc-module/) · [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md)
