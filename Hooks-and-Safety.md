[[Home]] · [[Troubleshooting]]

## What the hooks enforce

| Hook | Scope | Purpose |
| --- | --- | --- |
| `ai-git-guard` | All repositories | Reject selected dangerous Git, secret-staging and deployment operations |
| `ai-path-guard` | Repositories with `.ai/` | Protect sensitive paths, control state and policy files |
| `ai-scope-guard` | Registered implementation steps | Limit edits to the current step's permitted files |
| `runtime-gate.py` | Agent launches | Apply fallback behaviour and report runtime budget/quota conditions |
| `context-guard.py` | Session lifecycle | Maintain session context and handoff information |

Claude Code also has the large-read hook and the setup scaffold integration. Codex does not have the same hookable read surface; its large-read discipline is an instruction policy rather than equivalent mechanical enforcement.

## Trust hooks after installation

In Codex, run `/hooks` and review and trust the registrations. A hook being present on disk does not mean it is running. Changed registrations may need renewed trust after an update.

## Scope is part of the plan

A registered implementation step names allowed and forbidden files. An edit outside that scope is refused with `SCOPE_CHANGE_REQUIRED`. Stop and amend the task through the supported workflow rather than changing the command to evade the guard.

A Codex `apply_patch` can touch several files. The guards inspect every relevant path; one protected or out-of-scope file rejects the patch as a whole.

## Protected state and human approval

Task state, questions, journals and handoffs influence later decisions, so agents must use the state tooling instead of rewriting these files directly. Project policy JSON and the guards' own configuration are also protected.

At a human approval gate, use the mechanism presented by the task. The documented routes include approval from the human's own terminal or the gate's answer mechanism tied to a recorded human turn. An agent cannot approve its own plan.

## Limits of enforcement

These hooks provide **defence in depth against ordinary mistakes**. They are not a sandbox or a complete security boundary. Rules depend on matching supported tool payloads and paths; several hooks fail open on errors, and tools outside the hook path are not covered.

Use human review, appropriate runtime permissions and server-side branch protection alongside them. Do not assume a guard's silence proves an operation safe.

## When a legitimate action is blocked

Read the refusal and identify whether it concerns scope, a protected path or an operation. Correct the plan or ask the human maintainer to review the relevant policy. Keep exceptions narrow and documented; do not disable a guard to finish a task.

Sources: [Hook reference](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hooks.md), [Architecture](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/architecture.md).