[[Home]] · [[Lifecycle]] · [[Hooks and Safety]]

Three separate choices shape a task: the **workflow** (what kind of work), the **tier** (what it reaches) and the **profile** (who runs each stage).

## Five workflows

`/ai-task` classifies the request and says which and why; you can correct it.

| Workflow | Main obligation |
| --- | --- |
| Feature | Add the requested behaviour, and name what must stay unaffected |
| Bugfix | Reproduce first: the failing test is written and **shown failing** before the fix |
| Refactoring | Characterization tests first, one mechanical transformation per step, identical behaviour after. Shared code is T4 minimum, and the plan is always reviewed |
| Hotfix | Production is broken now: stages get shorter, none disappears, urgency never lowers the tier |
| Investigation | An evidence-backed answer, no implementation |

A refactoring and a feature change are never mixed: `characterization test → refactor → verify identical behaviour → (a different task) feature change`.

## Seven tiers

The tier is the **scope** of the change, never its size. A one-line payment change is T5; a new resource with five screens that changes no process is T3.

| Tier | Covers | Plan | Review | Security | Human approval |
| --- | --- | --- | --- | --- | --- |
| T0 | documentation, comments | none — name the files | — | — | — |
| T1 | formatting, a label, a template tweak | none — name the files | — | — | — |
| T2 | an isolated screen or form, a new field, a small feature that changes no process | a few lines | the sensors; BALANCED model only on a red sensor | — | — |
| T3 | CRUD and presentation: a new resource with its screens, a non-critical API extension | a few lines | the sensors; BALANCED model only on a red sensor | — | — |
| T4 | shared domain behaviour and processes: orders, workflows, async, integrations, an additive migration, config | plan mode, **you approve** | STRONG, always | when auth or personal data | yes |
| T5 | payments, accounting, tax, fiscal, auth, order state, customer data | STRONG planner + plan review | STRONG | yes | yes |
| T6 | migration strategy, infrastructure, production architecture, destructive or data migrations | EXPERT | STRONG | yes | yes |

Rules of classification:

- When two tiers are arguable, take the higher. A project's own `examples` in `risk-tiers.json` win over the generic rows.
- `path_scopes` set floors by path: a change into `config/`, a dependency manifest or a migration is T4 at least; `**/Payment/**` is T5.
- The real diff is **re-scored** after every step. A re-score only raises; lowering a tier needs a human, in their own terminal, with `--by`.

The machine-readable source is `.ai/policies/risk-tiers.json` in each project; `risk-tiers.md` is its readable mirror, and `/ai-status` says when the mirror is stale.

## Two profiles

`pipeline_profile` in `risk-tiers.json` decides who runs each stage. No stage is ever skipped; the profile only changes who does it.

| Tier | `solo` (default) delegates | `team` delegates |
| --- | --- | --- |
| T0, T1 | nothing — direct mode, no state file | discovery, test |
| T2, T3 | the review, on BALANCED, only on a red sensor | everything except implementation |
| T4 | the review, on STRONG; you approve the plan in plan mode | everything except implementation |
| T5 | plus the plan, its review, the security review, the release report | everything except implementation |
| T6 | plus discovery and impact; the plan goes to `ai-expert` | everything except implementation |

`solo` still delegates on a stated trigger (`delegate_anyway_when`): an unfamiliar area, an `UNKNOWN` the plan depends on, a non-obvious T4+ tier, output too long to read inline. A project can cap direct mode lower with `direct_mode_cap`.

## Verification, the same at every tier

`.ai/policies/testing.md` holds three commands:

1. **Scoped:** the tests a step names, run inside that step.
2. **Verification:** the full suite, once, after the last step, to the end — no fail-fast.
3. **E2E:** once, after a green suite. Skipped only when the change cannot reach a flow it covers, said in one line; never skipped at T5–T6.

Every failure of the two end-of-task runs is classified and fixed as one batch. If the project has no e2e suite, write `e2e_command: none` rather than leaving it undefined: an unknown check is not a passing one.

## Larger ideas

```text
/sdlc-intent <topic>
/sdlc-spec docs/sdlc/intent/<slug>.md
/sdlc-plan docs/sdlc/specs/<slug>.md
/ai-task build the plan in docs/sdlc/plans/<slug>.md
```

Sources: [Workflows](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/workflows.md), [Risk tiers](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/risk-tiers.md).
