# Workflows

Five kinds of change. The kind is named at `state.py start --workflow <kind>` (`/rr-plan` classifies the request); the **mode** comes from the weight ([[Weight and Modes]]) and decides how deep each part goes. Every kind runs the same path — `/rr-plan`, `/rr-build`, `/rr-review` when the mode or a red fact asks, `/rr-ship`. The kind only adds what follows.

## feature

New behaviour someone asked for; the default.

- The plan states **what stays the same**, not only what changes.
- New code paths get their negative cases tested: not authorised, not found, invalid input, the external system down.
- A new dependency is a decision with its own line in the plan, and raises novelty.

## bugfix

The smallest change that fixes it and nothing else.

- **The failing test comes first, and is shown failing** (C2): `state.py verify --scope step --files <the test> --expect fail`. A test that passes without the fix does not bite — rewrite the test, not the code.
- Find out *why* the bug exists. Behaviour somebody depends on is a requirements conflict, not a bug: it goes back to the human.
- A bug in a payment, tax or identity path is still full mode.
- The same bug in three places: fix the one reported, record the others with `state.py memory risk add`.

## refactoring

The shape changes; what it does does not. The most dangerous kind in a legacy codebase, because success is invisible.

```
characterization test → refactor → identical behaviour verified → (another task) the feature
```

- **Never** combined with a feature change (C3): a plan holding both is two tasks.
- Characterization tests first; the same tests, unchanged, pass at the end. A test that must change means behaviour changed — stop and say so.
- Renaming what appears in a string — a service id, template, queue, route or column name — is a migration, not a rename.

## hotfix

Production is broken now. Each part gets shorter; none disappears.

- The mode is the weight of the code touched, never of the urgency.
- The smallest change that stops the bleeding, with a test that reproduces the incident; the real fix and cleanup become follow-up tasks, written down before the hotfix is approved.
- The rollback line is mandatory. Never disable a test or a check to ship it.

## investigation

A question, not a change. The deliverable is an answer with evidence.

- Nothing is edited; no task is registered. One that concludes something should change becomes a new task.
- Every claim is labelled: KNOWN FACT with `file:line`, INFERENCE with what it rests on, UNKNOWN with what would settle it.
- "What would it take?" → `state.py weight --files … --goal …` says the mode.

## Choosing

"Add", "support", "allow" → feature; "broken", "wrong", "fails" → bugfix; "clean up", "extract", "rename" → refactoring; "production is down" → hotfix; "why", "where", "could we" → investigation. A request that mixes two is two tasks, and `/rr-plan` says so before `start`.

## Where the spec and the programme plan fit

`/rr-spec` and the programme plan from `/rr-plan` come before a task when the work needs a written intent and design first. Each plan row then becomes one task through `/rr-plan` + `/rr-build`, or the whole plan one task through `/rr-build-all`. The workflow kind is still named per row. Since 4.4 `/rr-spec` reads the policies and the last lessons file first and can refine an existing spec, `/rr-plan` revises an existing plan, and `/rr-build-all` keeps a lessons file with a row per step.
