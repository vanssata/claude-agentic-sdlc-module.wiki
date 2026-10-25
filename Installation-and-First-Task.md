[[Home]] · [[Lifecycle]] · [[Troubleshooting]]

## 1. Get the module and look before you install

```bash
git clone https://github.com/vanssata/claude-agentic-sdlc-module.git
cd claude-agentic-sdlc-module
./install.sh --dry-run        # prints what would be written, writes nothing
./install.sh                  # detects Claude Code, Codex, or both
```

`--target auto` (the default) installs for each runtime whose CLI is on `PATH` and asks for that runtime's plan only. If it finds neither CLI it stops and asks you to name a target; it never guesses.

| Option | Purpose |
| --- | --- |
| `--target claude \| codex \| both` | Choose the runtime. `both` also installs into a home whose CLI is not on this shell's `PATH` (an IDE's bundled binary) |
| `--plan pro \| team-pro \| team-max \| max \| max20 \| balanced-max` | Override the Claude plan read from `~/.claude.json` |
| `--fable no` | Keep Fable off `architect`; it inherits the Opus session |
| `--codex-plan plus \| pro \| balanced-max` | Override the ChatGPT plan read from `~/.codex/auth.json` |
| `--dry-run` | Inspect, change nothing |

Re-running updates in place: it backs up what it replaces, never duplicates a hook entry and never overwrites your edits to `ai-git-guard.json`. It ends by printing what the managed instruction block costs, e.g. `managed block 1 903 B (budget 2 560)`.

## 2. Restart and check the hooks

- **Claude Code:** `/skills` lists `ai-init`, `ai-audit`, `ai-task` and `ai-status`; `/hooks` lists the three guards.
- **Codex:** open `/hooks` and **review and trust** the entries. Codex runs no hook you have not approved, and an upgrade that changes an entry needs approving again. Until then nothing is enforced and nothing on screen says so.

## 3. Initialise the repository you work on

```text
/ai-init
```

It runs the scaffold, detects the stack, asks what you already know and confirms it with `grep`, and sends two discovery readers to where memory is least reliable: legacy and risks, tests and data. For a codebase new to you, `/ai-init --survey full` fans out six readers on the cheapest model.

It ends by writing three commands into `.ai/policies/testing.md`: the scoped test a step runs, the full verification command, and the e2e suite. Every later task closes on them.

It never touches application code. Read, in this order:

1. `.ai/project/initial-assessment.md`: what it found, with recommendations it deliberately did **not** implement.
2. `.ai/project/known-risks.md` and `.ai/project/legacy.md`: the two files that save you later.

Commit `.ai/`, `.gitignore` and the instruction files it created. For a repository worked on from both runtimes, scaffold both instruction files over the one `.ai/` tree (`--runtime both`).

## 4. A small task

```text
/ai-task fix the wording on the admin fee column header
```

**T1**, an isolated presentation change. It says which two files it will touch, edits them, runs the verification command once and shows its last lines. No state file, no subagent, no review: the commit is the record.

## 5. A dangerous task

```text
/ai-task add a 2% handling fee to card payments
```

**T5**, payments. It leaves direct mode for the full pipeline: `ai-risk` and `ai-planner` on STRONG, characterization tests that pin today's fee behaviour first, a plan review, and **your approval of the plan** before any edit. Each step is scope-guarded; the suite and e2e run once at the end; `ai-reviewer` and `ai-security` review; `ai-release` writes the report. Then it prints the approval command for **your own terminal** and stops. See [[Lifecycle]].

## 6. Keep an eye on it

```text
/ai-status          # stage, step, allowed files, test/review status, models per tier
/usage-report       # what it cost, per session, day, project, model and task
```

## Next

[[Workflows and Risk Tiers]] for how a tier is chosen, [[Updates and Adoption]] after the plugin changes.

Sources: [Getting started](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/getting-started.md), [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md).
