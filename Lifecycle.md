[[Home]] · [[Commands]] · [[Workflows and Risk Tiers]]

What `/ai-task <request>` does between your one line and your approval. The stages are the same in every runtime and every profile; the **tier** decides which run, the **profile** decides who runs them.

```
REQUEST
  → DISCOVERY            what exists, where, who calls it
  → CONTEXT              the compressed, structured summary
  → IMPACT ANALYSIS      what this change reaches
  → RISK CLASSIFICATION  T0 … T6, from .ai/policies/risk-tiers.json
  → PLAN                 steps, each with the files it may touch
  → PLAN REVIEW          T5 and above (at T4: you, in plan mode)
  → IMPLEMENTATION       one step at a time, scope-guarded
  → TEST                 the step's own tests, then the suite once, then e2e once
  → ADVERSARIAL REVIEW   assumes the implementation is wrong
  → SECURITY REVIEW      mandatory at T5 and T6
  → RELEASE REPORT
  → HUMAN APPROVAL       always yours, in your own terminal
```

## 1. Tier first

The tier is decided before anything else, from the trigger table. It is the **scope** of the change — a process other code runs through, a migration, money, identity, infrastructure — never its size. When two tiers are arguable, the higher wins. Until it is known, the task acts as T2.

## 2. Direct mode: T0–T4 (default `solo` profile)

No ceremony. The session names the files, edits, runs each piece's own tests, then the verification command once and e2e once (T0 runs nothing).

| Tier | Record | Plan | Review |
| --- | --- | --- | --- |
| T0, T1 | none — the commit is the record | "these files", in one line | none |
| T2, T3 | one `state.py quick` call, which arms the scope guard | a few lines in the conversation | the sensors; one BALANCED `ai-reviewer` only when a sensor is red |
| T4 | one `state.py quick` call, after you accept the plan | written in **plan mode**; accepting it is the approval; characterization tests first where legacy behaviour changes | always one STRONG `ai-reviewer`; `ai-security` when the diff touches auth or personal data |

The only subagents below T4 are cheap readers (`Explore`, `log-reader`). Nothing runs on STRONG below T4.

## 3. Full pipeline: T5–T6

Every stage is recorded one at a time in `.ai/state/current.json` and journalled in `events.jsonl`. `ai-risk` assigns the tier on STRONG; `ai-planner` (T5) or `ai-expert` (T6) writes the plan; `ai-reviewer` reviews the plan before any code exists; you are shown both and approve; then implementation, test, adversarial review, security review and `ai-release`.

## 4. Implementation is scope-guarded

`state.py step <id>` arms the guard for one step. An edit to a file the step does not name is refused with `SCOPE_CHANGE_REQUIRED`: the step goes back to PLAN, its scope is amended, the task is not replanned.

`state.py step-done` measures what the step actually changed between the tree it began with and the tree now. Outside the step's files it exits 6 and offers `step-split`; over the tier's diff budget it warns. The tier is then **re-scored from the real diff**: a change that reached `**/Payment/**` is T5 from then on. A re-score only raises; only a human lowers a tier.

## 5. Verify once, fix as one batch

```bash
state.py test-run --scope all          # suite to the end, then e2e if green
```

No fail-fast flag. The output goes to `.ai/reports/<task-id>/tests-*.log`, never into the context. A green exit code needs no agent. A red one goes to `ai-tester` (FAST), which classifies **every** failure — new regression, existing failure, environment — then all new regressions are fixed in **one** `state.py remediate` step and the suite runs once more. Two rounds at most; a third means you decide. A bugfix shows its failing test first.

## 6. Sensors before reviewers

`state.py review-gate` runs the deterministic sensors on the tree as it is now: the recorded suite result, your linter and type checker, the diff against the budget, the re-scored tier, step-to-test traceability, repeated blocks, and whether the named tests **fail without the change**. Up to T3, all green records `skipped_green` and the sensors are the review. A tool nobody wrote down is `unavailable`, not green.

When a model reviews, its verdict is one of:

| Verdict | Means | Next |
| --- | --- | --- |
| `pass` | nothing in scope to fix | close |
| `pass_with_findings` | an in-scope HIGH, no BLOCKER | fix in one `remediate --closes "<labels>"`; the next green run closes them, no re-review |
| `blockers_open` | at least one BLOCKER | fix as one batch, then one scoped re-review |

A task gets two review passes. After that, the next verdict is yours.

## 7. Questions stop the pipeline

A subagent never asks you directly. It returns `QUESTIONS_NEEDED`; the manager writes the question into `.ai/reports/<task-id>/questions.md` through `state.py ask`, and the pipeline halts until you answer — in the session, or by filling `[Answer]:` and running `state.py questions --sync`.

## 8. Approval is yours

At T4–T6 the task ends by printing the exact command for **your own terminal**:

```bash
python3 ~/.claude/skills/ai-task/state.py --root "/path/to/project" approve --by "<your name>"
```

An agent session cannot run it: it needs a terminal on stdin, and the path guard refuses it. Then the task prints the commit command for you to run. No agent commits, pushes, merges or deploys.

## Resume anywhere

`.ai/state/handoff.md` is thirty lines rendered from the state: stage, step, allowed files, last decisions, pending questions. A new session reads it first. `state.py handoff --to codex` (or `--to claude`) moves the task to the other runtime on purpose.

Sources: [`skills/ai-task/SKILL.md`](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/skills/ai-task/SKILL.md), [Risk tiers](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/risk-tiers.md), [Workflows](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/workflows.md).
