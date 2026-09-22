[[Home]] · [[Architecture and Shared State]]

## Route by the work required

The project uses tiers so shared prompts do not depend on a particular model name.

| Tier | Typical work |
| --- | --- |
| FAST | File inventories, bounded reading, logs and test-result classification |
| BALANCED | Routine reasoning, scoped planning and mechanical work |
| STRONG | Complex planning, adversarial review, security review and difficult diagnosis |
| EXPERT | Irreversible decisions, T5 planning and questions the stronger tier could not settle |

The main session normally implements the approved plan. A subagent is justified when an independent context or specialist stage helps the task.

## Profiles are the source of model mappings

The installer selects a runtime and subscription profile. The profile supplies model names, reasoning effort, thread limits and escalation budgets. Claude plan options and Codex Plus/Pro options are documented in [[Installation and First Task]].

Consult the repository's [profiles directory](https://github.com/vanssata/claude-agentic-sdlc-module/tree/main/profiles) and `/ai-status` for the actual mapping. This Wiki deliberately describes roles rather than pinning model versions that can change with an upgrade.

The resolved profile lives under the runtime's `claude-agentic/profile.json`. Runtime-specific agent definitions are rendered from shared prompts.

## Fallbacks and runtime differences

The runtime gate can redirect an unavailable EXPERT launch to the next tier and record the fallback. Runtime support differs: some budget conditions can prompt in Claude Code, while Codex reports them and relies on its own concurrency limit.

Codex agent files pin model and effort values. The project therefore provides dedicated STRONG variants for certain escalations and an EXPERT fallback role, rather than relying on a spawn-time override of the model.

## Keep context focused

Always-loaded instructions are deliberately short. Detailed policies, model routing and project principles are loaded when relevant. Large source files and logs should contribute focused evidence and file references rather than their complete contents.

Task artifacts and handoffs preserve decisions across sessions. Scope and approval still come from the task state; compaction is not permission to restart or widen the work.

## Inspect usage

```text
/ai-status
/usage-report
```

Use the status report to inspect task and routing state. The usage report parses local transcripts to show token usage and estimated cost. Treat token measurements and monetary estimates separately, and check the pricing data's verification status before treating estimates as billing figures.

Sources: [Model tiers and profiles](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md#model-tiers), [Architecture](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/architecture.md), [FAQ](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/faq.md).