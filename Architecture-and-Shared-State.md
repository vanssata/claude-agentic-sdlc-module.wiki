[[Home]] · [[Lifecycle]] · [[Updates and Adoption]]

## One provider-neutral core, two thin adapters

`.ai/**`, the state machine, the risk tiers, the workflow contracts and the skill bodies are provider-neutral. The adapter is where files go, what an agent definition looks like, how hooks are registered and which model a tier resolves to.

| | Claude Code | Codex |
| --- | --- | --- |
| install root | `~/.claude/` | `~/.codex/` |
| instruction file | `CLAUDE.md` | `AGENTS.md` |
| settings | `settings.json` (deep-merged) | `config.toml` (six managed keys, comments kept) |
| agents | `agents/*.md`, YAML frontmatter | `agents/*.toml`, rendered from the same prompts |
| hooks | `settings.json` `hooks` block | `hooks.json`, each entry trusted by you |
| edits arrive as | `Edit` / `Write`, one file | `apply_patch`, possibly many files |

A repository can carry both instruction files over **one** `.ai/` tree.

## A project's `.ai/` tree

```
.ai/
├── AGENTS.md          the router: one row per job → the policy that answers it
├── VERSION            the tree's schema (currently 6)
├── project/           what /ai-init learned — every line KNOWN FACT (file:line), INFERENCE, UNKNOWN or RISK
├── policies/          risk-tiers.json · risk-tiers.md · path-guard.json · testing.md · coding.md · safety.md · security.md
├── rules/<slug>.md    rules scoped to the directories they name, rendered into their instruction files
├── state/             current.json · handoff.md · session.json
└── reports/<task-id>/ events.jsonl · questions.md · sensors.json · tests-*.log · review-report.md · …
```

## The shared tree

Policies, agent contracts, workflows and templates that are the same in every project are **not copied** into it. They are installed once under `<home>/claude-agentic/ai/` and read from there; a file at the same path under `.ai/` is an **override** and stops receiving the plugin's changes.

```bash
~/.claude/claude-agentic/ai-path policies/model-routing.md   # prints the copy that applies
```

What a project owns stays in the project: `project/`, `rules/`, `state/`, `reports/`, `VERSION`, `AGENTS.md`, the seven policies above, `docs/sdlc/` and the `CLAUDE.md` block. See [[Updates and Adoption]].

## State is files, written by tools

| File | Written by | Holds |
| --- | --- | --- |
| `.ai/state/current.json` | `state.py`, `update.py` | the task: stage, step, allowed files, tier, approval |
| `.ai/reports/<id>/events.jsonl` | `state.py` | the append-only journal, with the runtime that emitted each event |
| `.ai/reports/<id>/questions.md` | `state.py` | open questions, each with an `[Answer]:` line you fill in |
| `.ai/state/handoff.md` | `state.py`, rendered | thirty lines a session reads first |
| `.ai/reports/<id>/sensors.json` | `state.py review-gate` | what each sensor measured, on which tree |
| `.ai/reports/<id>/tests-<scope>-<n>.log` | `state.py test-run` | full test output, kept out of every context window |
| `.ai/state/session.json` | `context-guard.py` | which runtime is driving, when you last took a turn |

No model writes or reads these files; the path guard refuses an agent's edit to them. `/ai-status` and `/usage-report` read the journal at zero model cost. T0 and T1 keep no state at all: the commit is the record.

## Moving between runtimes

```bash
state.py handoff --to codex          # or --to claude
state.py handoff --to codex --for review   # ask the other vendor for a T5+ review
```

The handoff records the move and prints the command to resume there; it runs nothing. Until the other runtime resumes, a state change from anywhere else exits 7 `RUNTIME_HANDOFF_PENDING`. A cross-vendor review never clears the owner's own `blockers_open` and never grants approval. `init`, `quick` and `risk` may print a `preferred runtime:` line — advice only.

Sources: [Architecture](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/architecture.md), [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md).
