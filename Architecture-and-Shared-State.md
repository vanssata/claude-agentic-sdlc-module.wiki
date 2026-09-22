[[Home]] · [[Workflows and Risk Tiers]]

## One shared core, two runtime adapters

Claude Code and Codex share the pipeline, risk tiers, workflow contracts, skills and repository knowledge. Runtime adapters determine where configuration lives, how agents are defined and how hooks are registered.

| Concern | Claude Code | Codex |
| --- | --- | --- |
| Install root | `~/.claude/` | `~/.codex/` |
| Project entry point | `CLAUDE.md` | `AGENTS.md` |
| Settings | `settings.json` | `config.toml` |
| Agent definitions | Markdown with YAML frontmatter | TOML |
| Hook registration | Settings hooks block | `hooks.json`, with user trust |

Both instruction files can point to **one** repository `.ai/` tree.

## Repository layout

| Path | Responsibility |
| --- | --- |
| `.ai/AGENTS.md` | Routes agents to the relevant repository policies |
| `.ai/project/` | System knowledge, legacy behaviour and known risks |
| `.ai/policies/` | Risk, testing, tooling and other constraints |
| `.ai/agents/` | Project-specific role contracts |
| `.ai/workflows/` | Feature, bugfix, refactoring, hotfix and investigation rules |
| `.ai/templates/` | Task artifact templates |
| `.ai/state/` | Current task and session state |
| `.ai/reports/<task-id>/` | Task evidence and audit artifacts |
| `docs/sdlc/` | Intent, specification, plans and project principles |

The main session manages the task and normally implements it. Separate agents are used when a stage needs another context or specialist reasoning.

## Durable state and evidence

For stateful tasks, `.ai/state/current.json` records the stage, risk tier, current step, allowed scope and gate statuses. It is managed through the state tooling rather than edited directly.

Supporting records have distinct purposes:

- `handoff.md`: a compact summary for resuming work.
- `session.json`: active runtime and human-turn information.
- `events.jsonl`: the task event journal.
- `questions.md`: decisions that need a human answer.
- `sensors.json` and test logs: deterministic checks and verification evidence.

The default direct path for T0/T1 does not require the full state and report machinery. See [[Workflows and Risk Tiers]].

## Moving between runtimes

The state tool supports `handoff --to codex` and `handoff --to claude`. It records the transfer and prints the receiving runtime's resume command; it does not launch that runtime itself. Until the receiving runtime resumes, other state changes are restricted.

Use the generated handoff and resume instructions. A pending question must be answered before dependent stages continue. A handoff or another vendor's review does not grant human approval or erase the owning task's blockers.

Sources: [Architecture](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/architecture.md), [Shared runtime and handoff reference](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md#one-module-two-runtimes).