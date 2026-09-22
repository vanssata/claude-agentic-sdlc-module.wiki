[[Home]] · [[Troubleshooting]]

## 1. Obtain and inspect the module

Run these commands in a directory where you keep development tools:

```bash
git clone https://github.com/vanssata/claude-agentic-sdlc-module.git
cd claude-agentic-sdlc-module
./install.sh --dry-run
```

Review the proposed changes, then install:

```bash
./install.sh
```

Automatic detection installs for Claude Code, Codex, or both when found. If neither is detected, the installer asks you to choose a target.

| Option | Purpose |
| --- | --- |
| `--target claude` | Install for Claude Code |
| `--target codex` | Install for Codex |
| `--target both` | Install for both runtimes |
| `--plan pro`, `team-pro`, `max`, `team-max`, `max20` | Override Claude plan detection |
| `--codex-plan plus` or `--codex-plan pro` | Override Codex plan detection |
| `--dry-run` | Inspect changes without applying them |

The installer manages runtime settings, agent definitions, hooks, skills and an instruction block. Review [[Model Routing and Context]] to understand the defaults it selects.

## 2. Restart and check hooks

Restart the runtime. In Claude Code, use `/skills` to check that the project skills are available, then inspect `/hooks`.

In Codex, **review and trust the installed hooks through `/hooks`**. Installed hooks that have not been trusted do not enforce the documented rules. Recheck changed hook registrations after upgrades.

## 3. Initialise your application repository

Open the repository you want to work on and run:

```text
/ai-init
```

Provide the project's purpose, important legacy behaviour and verification commands. The default survey combines your knowledge with code inspection; `/ai-init --survey full` is available for unfamiliar codebases.

Review the generated assessment, especially `.ai/project/initial-assessment.md`, `known-risks.md` and `legacy.md`. The survey documents existing problems without changing application code.

For a repository used from both runtimes, request both runtime instruction files over the same `.ai/` tree.

## 4. Run one bounded task

```text
/ai-task fix the wording on the admin fee column header
/ai-status
```

The task selects a workflow and risk tier, identifies the files in scope, implements the change and performs the required verification. Small changes use the direct path; higher-risk changes add planning, review and human gates.

Review the result and verification evidence before committing. The project's agent workflow stops before agent-driven commit, push, merge or deployment.

## Next steps

Read [[Workflows and Risk Tiers]] for larger changes and [[Updates and Adoption]] when upgrading the plugin.

Sources: [Getting started](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/getting-started.md), [README installation reference](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md#install).