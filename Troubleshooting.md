[[Home]] · [[Hooks and Safety]] · [[Known Risks]]

## Hooks are installed but do nothing in Codex

Open `/hooks` and approve the entries. Codex runs no hook you have not trusted, and an upgrade that changes an entry needs approving again.

## The installer cannot detect a runtime

It stops rather than guess. Name one: `./install.sh --target codex --dry-run`, then without `--dry-run`. `--target both` also covers a CLI that is not on this shell's `PATH`.

## My project still has old rules

Install and project update are separate. Run `/project-update` in the project, then `/ai-status`. See [[Updates and Adoption]].

## `/ai-status` says the project is behind, after `/project-update`

A migration is waiting: a conflict from a migration, or a deletion it proposed that nobody confirmed, holds `.ai/VERSION` where it is. Confirm the deletion with `--apply --confirm-delete NAME` in your own terminal, or resolve the conflict under `.ai/local/plugin-update/`.

## An edit is refused with `SCOPE_CHANGE_REQUIRED`

The file is outside the current step. Say which file and why, and have that one step amended. Rewording the call does not resolve it.

## `step-done` exits 6

Either the step touched a file outside its own (`SCOPE_CHANGE_REQUIRED`) or outgrew the tier's diff budget. The step stays in progress; the way out is printed: `state.py step-split <id> --files "<the part that is its own step>"`.

## The tier went up mid-task

The real diff was re-scored and reached a higher `path_scopes` floor, for example `**/Payment/**`. A re-score only raises. Lowering it is a human decision, in your own terminal, with `--by`.

## The task will not advance: exit 4

A question is pending. Nine commands (`stage`, `plan`, `step`, `step-done`, `remediate`, `approve`, `done`, `close`, `triage`) refuse until it is answered. Answer in the session, or fill `[Answer]:` in `questions.md` and run `state.py questions --sync`.

## Exit 7 `RUNTIME_HANDOFF_PENDING`

The task was handed to the other runtime. Resume it there with the printed command, or take it back with `state.py handoff --to <this runtime>`. Never repair ownership by editing state files.

## Exit 6 `REVIEW_BUDGET`

The task has used its two review passes. The next verdict is yours, in your own terminal: `state.py set review_status <value> --by "<name>"`.

## `approve` does not work from the session

By design. Paste the printed command into your own terminal, or answer gate question `G1` in `questions.md` and have the session run `questions --sync`.

## There was no plan for a small change

T0–T3 in `solo` run in direct mode: the plan is the files named in a line or a few. T4 is written in plan mode for you to approve. See [[Workflows and Risk Tiers]].

## The review was skipped

At T2–T3, `review-gate` found every sensor green and recorded `skipped_green`: the sensors were the review. A tool nobody wrote down counts as `unavailable`, which keeps the review.

## A check or e2e command is missing

Fill the three commands in `.ai/policies/testing.md`. With no e2e suite, write `e2e_command: none` explicitly.

## Tests failed twice and the task stopped

Two remediation rounds are the limit; the third is yours to decide. Read the classification `ai-tester` wrote — new regression, existing failure, environment. An existing failure is recorded, not fixed inside the task.

## The risk-tier mirror is stale

`risk-tiers.json` changed without its Markdown mirror. JSON is authoritative; regenerate the mirror so the readable copy matches.

## The cost seems wrong

Tokens come from transcripts; money from the pricing data, which marks each rate as verified or not. Run `/usage-report --no-cache` to rule out the parse cache.

## Verify the module itself

```bash
bash tests/run-all.sh
```

That is the plugin's own suite. Application tasks use their project's `testing.md`.

Sources: [FAQ](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/faq.md), [Hooks](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hooks.md).
