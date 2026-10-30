# RiskRails 3.0

**Let an AI agent work on your legacy production code without the agent widening its own scope, reading a production secret, force-pushing or deploying.**

**RiskRails** (`riskrails`, formerly *claude-agentic*) is a plugin for **Claude Code and Codex**, built for codebases with undocumented business rules, old workarounds and behaviour customers rely on today. Each change is **weighed** on six axes and runs in one of three modes — **light**, **guarded**, **full** — so a typo fix stays a one-line edit and a payment change gets a written plan, an adversarial review and a human's approval. Risky actions are stopped by a hook, not by a polite request in a prompt.

```bash
npx riskrails@3.0.1   # detects Claude Code, Codex or both (Node 18+, python3)
```

Then, in any project: `/rr-setup` once, and `/rr-build <what you want>` for every change.

```
  SET UP           DEFINE            TASK                                              OBSERVE
 ┌──────────┐    ┌──────────┐    ┌───────────────────────────────────────────────┐   ┌──────────┐
 │ survey   │ ─▶ │ spec     │ ─▶ │ weigh ▶ mode ▶ plan ▶ build ▶ verify ▶        │ ─▶│ status   │
 │ the repo │    │ plan     │    │ review ▶ close on the two facts ▶ YOUR OK     │   │ cost     │
 │          │    │          │    │   (no agent merges or deploys)                │   │          │
 └──────────┘    └──────────┘    └───────────────────────────────────────────────┘   └──────────┘
  /rr-setup       /rr-spec        /rr-build <request>   /rr-review   /rr-ship         /rr-status
  --update        /rr-plan        /rr-build-all <plan>  light · guarded · full        --cost
  --adopt --audit
```

## Start here

| Page | What you will learn |
| --- | --- |
| [[Installation and First Task]] | Install for one or both runtimes, trust the hooks, `/rr-setup` and a first task |
| [[Upgrading to 3.0]] | Moving from 2.x (`claude-agentic`, tiers, `/ai-*`) to 3.0, step by step |
| [[Lifecycle]] | What happens from `/rr-build` to the commit, mode by mode |
| [[Commands]] | Every `rr-*` command, its flags, and the old aliases |
| [[Weight and Modes]] | The six axes, the three modes, what is measured and what is declared |
| [[Workflows]] | feature, bugfix, refactoring, hotfix, investigation |
| [[Agents]] | The five agents, their tier, their trigger and their output contract |
| [[Hooks and Safety]] | What the guards refuse, the dialog, and what they cannot do |
| [[Model Routing and Context]] | Tiers per plan and runtime, the runtime gate, context budgets |
| [[Architecture and Shared State]] | The installed home, the `.ai/` tree, `state.py`, the compact record |
| [[Updates and Adoption]] | `/rr-setup --update`, schema 10 migrations, `--adopt` |
| [[Known Risks]] | What 3.0 knowingly does not protect against |
| [[Troubleshooting]] | Why something was blocked, and what to do |

## Everyday commands

| You want to | Run |
| --- | --- |
| set up `.ai/` in a project, or bring it up to the installed plugin | `/rr-setup`, `/rr-setup --update` |
| turn an idea into intent, requirements and design | `/rr-spec <idea>` |
| plan a spec, or weigh and start one task | `/rr-plan <spec or task>` |
| do the work, or resume it | `/rr-build <request>` |
| run a whole plan as one task | `/rr-build-all docs/sdlc/plans/<slug>.md` |
| review the change | `/rr-review` |
| close the task, get the human's approval | `/rr-ship` |
| see where the task stands, or what it cost | `/rr-status`, `/rr-status --cost` |

The full catalog is on [[Commands]].

## Three modes at a glance

| Mode | When | Plan | Review | Human stops |
| --- | --- | --- | --- | --- |
| **light** | W ≤ 2 | inline: files, test, rollback | only when a fact at close is red | none |
| **guarded** | W 3–7 | plan mode, which you accept | one pass on BALANCED | the plan |
| **full** | W ≥ 8, or reversibility or domain = 2 | written; `architect` on STRONG when the design is open | one pass on STRONG, security focus when domain = 2 | the plan, and the tree at close |

Details on [[Weight and Modes]].

## Five principles

- **Guards, not guidelines.** What must not happen is refused by a hook. What should happen is a policy the agent reads on demand.
- **Weight, not ceremony.** Scope, reversibility and coverage are measured from the tree; behaviour, domain and novelty are declared with evidence. The mode only rises during a task; lowering it is yours.
- **Deterministic gates.** `state.py` measures and refuses; no model decides whether a step stayed in scope, whether the suite is green on this tree, or whether a budget is spent.
- **Files, not chat.** State, journal, questions and handoff are plain files written by `state.py` and the hooks, so a task started in Claude Code resumes in Codex.
- **The pipeline ends with you.** No agent merges or deploys; a commit, a push or an approval runs only as the command you picked in the dialog, verbatim, once — or you run it yourself.

## Where else to look

- [Site](https://vanssata.github.io/claude-agentic-sdlc-module/) and the [demo](https://vanssata.github.io/claude-agentic-sdlc-module/demo.html).
- [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md) and the [versioned docs](https://github.com/vanssata/claude-agentic-sdlc-module/tree/main/docs): the detailed contracts this wiki summarises.
- [Release v3.0.1](https://github.com/vanssata/claude-agentic-sdlc-module/releases/tag/v3.0.1) · [ROADMAP](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/ROADMAP.md)
- A project's own `.ai/policies/weight.json` is authoritative for its modes; `/rr-status` shows the models each tier resolves to on your plan.

The hooks are defence in depth, not a sandbox. Human review and server-side branch protection stay part of the design.
