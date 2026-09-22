[[Home]] · [[Hooks and Safety]]

## Start with the kind of work

`/ai-task <request>` selects a workflow. Workflow, risk tier and pipeline profile are separate choices.

| Workflow | Main obligation |
| --- | --- |
| Feature | Add requested behaviour while identifying what must stay unchanged |
| Bugfix | Reproduce the failure, establish its cause and make a bounded correction |
| Refactoring | Characterise existing behaviour and verify that it is preserved |
| Hotfix | Contain the incident with a minimal change and record follow-up work |
| Investigation | Produce an evidence-backed answer without implementation |

A refactoring is separate from a feature change. Refactoring requires plan review regardless of tier. Urgency does not lower a hotfix's risk classification.

## Risk controls the gates

| Tier | Typical scope | Expected treatment |
| --- | --- | --- |
| T0 | Documentation and comments without logic changes | Direct work |
| T1 | Formatting or an isolated presentation change | Direct work with relevant verification |
| T2 | An isolated feature with limited reach | Short plan, registered steps and review requirements |
| T3 | Shared business behaviour, workflows, async processing | Full pipeline, plan review and human plan approval |
| T4 | Payments, tax, auth, order state or customer data | T3 obligations plus security, rollback, monitoring and retry analysis |
| T5 | Infrastructure, migration strategy or destructive schema changes | Expert planning, migration analysis and rehearsed rollback |

The exact gates come from the project's **`.ai/policies/risk-tiers.json`**. Its Markdown counterpart is a readable mirror. A tiny payment change can still be T4: risk follows the affected behaviour, not the line count. Agents may raise a tier; lowering it is a documented human decision.

## Solo and team profiles

The default `solo` profile uses a direct path for T0–T2 and the full SDLC path from T3. T0/T1 avoid a task state file; T2 uses a short recorded plan. The `team` profile delegates more stages while retaining the same risk obligations.

For T2, the configured deterministic review gate can record `skipped_green` when every required sensor passes. An unavailable check is not a passing check. From T3, independent review remains required.

## Verification

The project records its commands in `.ai/policies/testing.md`:

1. Run tests named by each implementation step when that step changes the relevant code.
2. Run the verification command after the final implementation step.
3. Run the required end-to-end suite at the end of the task.

A bugfix establishes a failing test first. Failures are classified and handled together within the configured retry limits. If no end-to-end suite exists, record that explicitly instead of leaving its command undefined.

## Larger ideas

Use the documentation chain when the problem and design need agreement first:

```text
/sdlc-intent <topic>
/sdlc-spec docs/sdlc/intent/<slug>.md
/sdlc-plan docs/sdlc/specs/<slug>.md
/ai-task build the plan in docs/sdlc/plans/<slug>.md
```

Sources: [Workflows](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/workflows.md), [Risk tiers](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/risk-tiers.md), [Deterministic review gates](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md#risk-tiers).