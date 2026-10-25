# claude-agentic

**Risk-tiered agentic SDLC for Claude Code and Codex.** Let an AI agent work on legacy production code without it widening its own scope, reading a production secret, force-pushing or deploying.

Every change gets a risk tier from what it reaches, and the tier decides the ceremony: a typo fix stays a one-line edit, a payment change gets a plan, tests, an adversarial review, a security review and your sign-off. Risky actions are refused by a hook, not by a polite request in a prompt.

```
  SET UP          DEFINE           TASK                                         OBSERVE
 ┌────────┐     ┌─────────┐     ┌──────────────────────────────────────────┐   ┌─────────┐
 │ survey │ ──▶ │ intent  │ ──▶ │ triage ▶ tier ▶ plan ▶ build ▶ verify ▶  │ ─▶│ status  │
 │ the    │     │ spec    │     │ review ▶ YOUR APPROVAL                   │   │ cost    │
 │ repo   │     │ plan    │     │   (no agent commits, pushes or deploys)  │   │         │
 └────────┘     └─────────┘     └──────────────────────────────────────────┘   └─────────┘
  /ai-init      /sdlc-intent     /ai-task <what you want>                       /ai-status
  /ai-audit     /sdlc-spec        T0–T4 direct mode · T5–T6 full pipeline       /usage-report
                /sdlc-plan
```

## Start here

| Page | What you will learn |
| --- | --- |
| [[Installation and First Task]] | Install for one or both runtimes, trust the hooks, run `/ai-init` and a first task |
| [[Lifecycle]] | What `/ai-task` does from your request to your approval, tier by tier |
| [[Commands]] | All ten commands: what each does, when to use it, what it writes |
| [[Agents]] | The roster, the tier each runs on and the trigger that launches it |
| [[Workflows and Risk Tiers]] | The five workflows and the seven tiers T0–T6 |
| [[Hooks and Safety]] | What the guards refuse, and what they cannot |
| [[Model Routing and Context]] | Tiers, plans, the session model and context budgets |
| [[Architecture and Shared State]] | The `.ai/` tree, the shared policy tree and cross-runtime handoff |
| [[Updates and Adoption]] | `/project-update`, schema migrations and `--adopt` |
| [[Known Risks]] | What version 2.0.2 knowingly does not protect against |
| [[Troubleshooting]] | Why something was blocked, and what to do |

## Everyday commands

| What you're doing | Command | Key principle |
| --- | --- | --- |
| Start on a codebase | `/ai-init` | Survey, document, never touch application code |
| Make one change | `/ai-task <request>` | The tier decides the gates, not your impression |
| See where a task stands | `/ai-status` | State is a file, read at zero model cost |
| Agree the problem first | `/sdlc-intent` → `/sdlc-spec` → `/sdlc-plan` | Intent before spec before code |
| Pull in plugin changes | `/project-update` | Untouched files replaced, edits always kept |
| See what it cost | `/usage-report` | Tokens and cost from local transcripts |

The full catalog is on [[Commands]].

## Five principles

- **Guards, not guidelines.** What must not happen is refused by a hook. What should happen is a policy the agent reads on demand.
- **Tier by scope, not size.** The ceremony scales with what a change reaches, and the real diff can only raise the tier.
- **Sensors before reviewers.** Deterministic measurements run first; a model reviews only what they could not settle.
- **Files, not chat.** State, journal, questions and handoff are plain files no model writes or reads, so a task started in Claude Code resumes in Codex.
- **The pipeline ends with you.** No agent commits, pushes, merges or deploys.

## Where else to look

- [Site](https://vanssata.github.io/claude-agentic-sdlc-module/): the catalog, the interactive tier router and the [demo](https://vanssata.github.io/claude-agentic-sdlc-module/demo.html).
- [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md) and the [versioned docs](https://github.com/vanssata/claude-agentic-sdlc-module/tree/main/docs): the detailed contracts.
- A project's own `.ai/policies/risk-tiers.json` is authoritative for its gates; `/ai-status` shows the models each tier resolves to on your plan.

The hooks are defence in depth, not a sandbox. Human review and server-side branch protection stay part of the design.
