# Weight and Modes

A task's mode — **light**, **guarded**, **full** — comes from its **weight**: six axes, 0 to 2 each, summed into W. The table is the plugin's `weight.json` with the project's `.ai/policies/weight.project.json` laid over it (objects merge, any other value replaces); beside it sits `weight.md`, a generated mirror that `/rr-setup --update` renders from both. Never edit the mirror: edit `weight.project.json` and run `state.py weight --mirror`.

```
state.py weight --files "a,b" [--goal "…"] [--declare axis=n:"evidence"]… [--json|--long]
```

```
scope          2  hooks/guard/paths.py matches hot_paths hooks/**
behaviour      1  changes an existing path, limited (declared)
reversibility  0  git revert returns everything
domain         0  no money, identity or personal data (declared)
novelty        0  the pattern family exists (declared)
coverage       0  1 of 1 code files have a test
W 3 → guarded   hints none · unknown none · light ≤2 · guarded 3–7 · full ≥8 or reversibility/domain=2
```

## The six axes

| Axis | 0 | 1 | 2 | Measured by |
| --- | --- | --- | --- | --- |
| scope | no references, leaf template | referenced from 1–5 files | > 5 files, or a `hot_paths` match | reference count of each declared file |
| behaviour | adds or presents | changes the output of an existing path, limited | changes a process: state machine, async, ordering, transaction | the session; keyword and new-file floors |
| reversibility | `git revert` returns everything | a step is needed (cache, config, deploy, sync) | data, schema, infra or an external write | `needs_step` / `irreversible` globs |
| domain | none | customer-visible, no money | money, tax, fiscal, identity/auth, personal data | `modules` / `customer_visible` globs, else the session |
| novelty | the pattern exists in the repo | adaptation | new mechanism, dependency or framework feature | the session; a manifest among the files → ≥ 1 |
| coverage | tests cover and bite | partial | none → characterization first (C2) | a test file named after each declared code file |

## The three modes

| Mode | When | Plan | Review | Human stops |
| --- | --- | --- | --- | --- |
| **light** | W ≤ 2 | inline: files, test, rollback | only when a fact at close is red | none |
| **guarded** | W 3–7 | plan mode, which you accept | one pass on BALANCED; e2e runs | the plan |
| **full** | W ≥ 8, or reversibility = 2, or domain = 2 | written; `architect` on STRONG when the design is open | one pass on STRONG, security focus when domain = 2 | the plan, and the tree at close |
| **full_irreversible** | reversibility and domain both 2, or `DROP` / `TRUNCATE` / `DELETE FROM` in the diff | as full | as full | approval is `approve --confirm <operation>` in your own terminal |

## Measured vs declared

- **A measurement is a floor.** The session may raise any axis with `--declare axis=n:"evidence"`; a declaration below a measurement is replaced by it. Scope is never declared down.
- **UNKNOWN scores 1** and is listed on the verdict line, so declaring is cheaper than not declaring.
- **Floors:** a `behaviour.keywords` word in the goal or a declared file → behaviour ≥ 1; a dependency manifest → novelty ≥ 1.
- **Free zeros:** all files new → behaviour 0; all files tests → behaviour, domain, novelty 0; with a `documents` table, a documents-only change scores those three 0.
- **Hints raise by one, once per axis**, so an auth-shaped path cannot be declared down to 0.

**Scope** counts, for each declared file, the files that reference its identifier (`git grep -lwI`); bands 0 / 1–5 / > 5. Measured on the first ten files within five seconds; past that, or for a word common to more than a quarter of the tree, the file is UNKNOWN (1).

## The mode only rises

`verify` and `close` re-score **reversibility and domain** from the real diff (`irreversible_content` adds content patterns). The mode can rise during a task, never fall. Lowering it for one task is a human's act: `start --mode light --by <name>`, journaled and refused from an agent. Raising it the same way is anyone's — the cheap way to get a STRONG review on a guarded task.

## Batch section

`/rr-build-all` reads:

```json
"batch": {"default": false, "review_rounds_max": 3, "max_suite_runs": 8, "parallel": 3, "tier": "BALANCED"}
```

`start --batch --by` turns it on for one task, `--no-batch` off; `state.py batch off --by … --why …` returns a task to the standard budgets.

## Tuning

Edit `.ai/policies/weight.project.json` between tasks (it is write-protected while a task is in flight; `/rr-setup --update` never rewrites it): `domain.modules`, `customer_visible`, `hot_paths`, `needs_step`, `irreversible`, `irreversible_content`, `coverage.test_globs`. Then `state.py weight --mirror` and commit both. Full prose: [docs/weight.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/weight.md).
