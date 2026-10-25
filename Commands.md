[[Home]] · [[Lifecycle]] · [[Agents]]

Ten commands, identical in Claude Code and Codex, grouped by when you reach for them. Each links to its `SKILL.md`, the contract the runtime follows.

## Set up — make the repository legible to an agent

### `/ai-init`

**Does:** surveys an existing production codebase and builds `.ai/` around it — knowledge base, policies, risk tiers, workflows, agent contracts — then writes `.ai/project/initial-assessment.md`. Writes the three test commands into `.ai/policies/testing.md`.
**Use when:** before the first `/ai-task` in a repository.
**Options:** `--survey light` (default: asks you, confirms with `grep`, two readers) · `--survey full` (six readers, for an unfamiliar codebase).
**Never:** touches application code. Problems go to `known-risks.md`, not into a fix.
[SKILL.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/skills/ai-init/SKILL.md)

### `/ai-audit`

**Does:** inventories your current AI configuration and scores it 0–3, with citations, against the twelve plays of the AI-native SDLC playbook; writes `docs/ai-sdlc-adoption-plan.md` with three phased adoption steps in dependency order, guardrail fixes and open questions.
**Use when:** "audit our AI setup", "how mature is our agent workflow".
**Writes:** that one file and nothing else.
[SKILL.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/skills/ai-audit/SKILL.md)

### `/project-init`

**Does:** scaffolds `docs/sdlc/` (intent, specs, plans, adr with templates), the runtime directory, `.gitignore` entries and an instruction-file skeleton, then fills it from the codebase.
**Use when:** you want the SDLC layout without the agentic pipeline.
**Options:** `--runtime auto|claude|codex|gemini|junie|both` or a comma list. Gemini and Junie get the rendered project stub only.
[SKILL.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/skills/project-init/SKILL.md)

### `/project-update`

**Does:** brings a project's claude-agentic files up to date with the installed plugin. Untouched files are replaced, edited Markdown is three-way merged, JSON policies are merged key by key, real conflicts are never overwritten. Runs schema migrations in order.
**Use when:** after reinstalling the plugin, or when `/ai-status` says the project is behind.
**Options:** dry run by default · `--apply` · `--adopt [--mode coexist]` to move Spec Kit, Kiro, Cursor, Copilot, AI-DLC or an oversized `CLAUDE.md`/`AGENTS.md` into this layout with no line lost.
See [[Updates and Adoption]]. [SKILL.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/skills/project-update/SKILL.md)

## Define — agree what to build before any code

### `/sdlc-intent <topic>`

**Does:** a short, one-question-at-a-time brainstorm into `docs/sdlc/intent/<slug>.md`: problem, outcome, affected users and systems, constraints, open questions.
**Use when:** starting a feature whose problem is not yet agreed.

### `/sdlc-spec docs/sdlc/intent/<slug>.md`

**Does:** a requirements and design spec in `docs/sdlc/specs/<slug>.md` that applies the project's conventions and principles (`C<n>` from `docs/sdlc/constitution.md`) as policy, ending with explicitly flagged concerns.
**Use when:** the intent is agreed and the design is not.

### `/sdlc-plan docs/sdlc/specs/<slug>.md`

**Does:** an ordered plan in `docs/sdlc/plans/<slug>.md`: files that change, order of work, risks, proof and rollback.
**Use when:** the spec is agreed. Then: `/ai-task build the plan in docs/sdlc/plans/<slug>.md`.

## Build — one change, with the gates its tier requires

### `/ai-task <request>`

**Does:** classifies the change into one of five workflows and one of seven tiers, runs it in direct mode (T0–T4) or through the full pipeline (T5–T6), verifies once to the end, reviews, and stops at your approval.
**Use when:** every change in a repository that has `.ai/`.
**Options:** `--resume` (from `.ai/state/current.json`) · `--abandon`.
See [[Lifecycle]]. [SKILL.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/skills/ai-task/SKILL.md)

## Observe — where it stands and what it cost

### `/ai-status`

**Does:** which `.ai/` root governs this directory; the task's id, stage, next action, tier, step and allowed files; test, e2e, review and security status; open risks; what the always-loaded block costs; what each tier resolves to on this plan; the runtime gate and quota; whether the risk-tier mirror is stale or the project is behind.
**Use when:** "where are we", "why did a guard fire here". Read-only.

### `/usage-report`

**Does:** tokens and cost per session, day, project, model and task, from local transcripts, for both runtimes, at zero model cost. `--task <id>` compares a task with its plan's token figure.
**Use when:** "what did this cost", "which model spent the most", "how do the runtimes compare".
**Options:** `--no-cache` to report without the incremental parse cache.

## Which one?

| You want to… | Run |
| --- | --- |
| start on an existing codebase | `/ai-init` |
| know what your current AI setup is missing | `/ai-audit` |
| change code | `/ai-task <request>` |
| design something big first | `/sdlc-intent` → `/sdlc-spec` → `/sdlc-plan` → `/ai-task` |
| pick up the plugin's new rules | `/project-update` |
| bring a Cursor or Spec Kit setup in | `/project-update --adopt` |
| know why a guard fired | `/ai-status` |
| know what it cost | `/usage-report` |
