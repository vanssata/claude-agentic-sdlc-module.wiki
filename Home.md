# claude-agentic

Agentic SDLC infrastructure and model routing for **Claude Code and Codex**, designed for existing production codebases.

The project helps developers make bounded, reviewable changes while preserving the behaviour their users already depend on. It combines shared repository knowledge, risk-based workflows, model routing and hooks that enforce selected rules.

## Start here

| Guide | What you will learn |
| --- | --- |
| [[Installation and First Task]] | Install, trust hooks, initialise a project and run your first task |
| [[Architecture and Shared State]] | Understand the shared .ai/ tree, runtime adapters and task handoffs |
| [[Workflows and Risk Tiers]] | Choose a workflow and understand the T0–T5 gates |
| [[Hooks and Safety]] | Understand scope, path and Git guards, and their limits |
| [[Model Routing and Context]] | Use model tiers, plan profiles and context budgets |
| [[Updates and Adoption]] | Update existing projects and adopt other AI-tool structures |
| [[Troubleshooting]] | Resolve common installation, workflow and verification problems |

## Four parts, one workflow

1. **Routing:** choose model, effort and fallback rules for the runtime and subscription profile.
2. **Repository knowledge:** keep facts, policies and role contracts in one shared `.ai/` tree.
3. **SDLC workflow:** apply the planning, testing and review obligations required by the change's risk.
4. **Hooks:** enforce selected constraints at tool boundaries, including allowed files and protected operations.

The default `solo` profile is intended for a developer who knows the codebase. Small changes use a lightweight path; higher-risk changes require more planning and independent review. A `team` profile delegates more stages.

## Everyday commands

```text
/ai-init
/ai-task <describe one change>
/ai-status
/ai-audit
/usage-report
```

Start with [[Installation and First Task]] before running a task in an uninitialised repository.

## Documentation policy

This Wiki is a practical guide. The [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md), [versioned documentation](https://github.com/vanssata/claude-agentic-sdlc-module/tree/main/docs) and installed project policies contain the detailed contracts. Project policy JSON is authoritative for gates; model mappings come from the installed profiles. Check those sources when upgrading.

The hooks provide defence in depth, not a security sandbox. Human review and server-side branch protection remain essential parts of the design.

*Documentation baseline: repository main, reviewed 22 September 2026.*