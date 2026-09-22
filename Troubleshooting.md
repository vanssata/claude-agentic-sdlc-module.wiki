[[Home]] · [[Installation and First Task]]

## Hooks are installed but do nothing in Codex

Open `/hooks` and verify that the registrations have been reviewed and trusted. Updated registrations can require another review. Until trusted, installation alone does not activate enforcement.

## The installer cannot detect a runtime

Use an explicit target such as `./install.sh --target codex --dry-run` to inspect the proposed installation, then install for the intended runtime. Automatic mode stops when it cannot find one.

## My project still has old rules

The runtime installation and repository copies are separate. Run `/project-update` inside that repository, then `/ai-status`. Check reported migration conflicts and policy changes. See [[Updates and Adoption]].

## A change is refused with SCOPE_CHANGE_REQUIRED

The file is outside the current registered step. Review the requested change against the approved plan and use the supported workflow to amend the scope. Rewording the tool call does not resolve the mismatch.

## A question is pending or the task cannot advance

Read the question presented by the manager or recorded for the task. A subagent returns `QUESTIONS_NEEDED` when it lacks a decision; dependent stages wait for the human answer. Follow the task's answer and synchronisation instructions.

## The task was handed to the other runtime

Use the receiving runtime and the resume command printed by the handoff. The transfer reserves ownership until the receiving runtime resumes. Do not repair ownership by manually editing state files.

## There was no full plan for a small change

The default solo profile uses direct work for T0/T1 and a short recorded plan for T2. Full planning and review begin at higher tiers. Check the project's risk policy and [[Workflows and Risk Tiers]] for the exact obligations.

## A check or end-to-end command is missing

Review `.ai/policies/testing.md`. The project should identify scoped tests, the final verification command and the end-to-end command. If no end-to-end suite exists, record `e2e_command: none` explicitly. An unknown or unavailable check is not a passing result.

## Tests failed and retry limits were reached

Read the recorded failure classification and logs. Fix related failures together within the configured limit. Once that limit is reached, a human decides the next action; repeated runs or weakened checks do not establish correctness.

## The risk-tier mirror is stale

The JSON policy changed without updating its Markdown mirror and hash. JSON remains authoritative. Have the maintainer refresh the mirror so the human-readable documentation matches it.

## The cost estimate seems wrong

Token totals come from transcripts; monetary figures depend on pricing configuration. Check whether rates are marked verified. Estimated API-equivalent cost is not a subscription invoice.

## I need to verify the module itself

From the module checkout, its documented test entry point is:

```bash
bash tests/run-all.sh
```

This is the module's test suite. Application tasks use their own repository's verification commands.

Sources: [FAQ](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/faq.md), [Hook reference](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hooks.md), [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md).