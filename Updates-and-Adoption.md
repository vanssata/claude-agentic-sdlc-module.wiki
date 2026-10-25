[[Home]] · [[Architecture and Shared State]] · [[Troubleshooting]]

## Install and project update are two steps

`./install.sh` from an updated checkout refreshes `~/.claude` and `~/.codex`, and with them the shared tree every project reads. What a project owns — its policies, router, `docs/sdlc/` templates and the `CLAUDE.md` block — are copies, and need:

```text
/project-update          # dry run: what would change, per file and per policy key
/project-update --apply  # after you confirm the policy changes
/ai-status               # says when a project is still behind
```

Running `/ai-init` or `/project-init` again in an initialised project does the same. Under Codex, re-trust changed entries in `/hooks` after the install.

## Your edits are kept

The plugin ships every version of every project-owned template it has ever installed, so it can tell an untouched file from an edited one.

| The project file is | What happens |
| --- | --- |
| missing | created |
| a version the plugin once shipped | replaced — nobody edited it |
| edited, Markdown | three-way merged against the closest shipped version; every edit kept |
| edited, JSON policy | merged key by key; the project's value wins where both changed |
| edited where the plugin changed the same lines | left alone; the plugin's version goes to `.ai/local/plugin-update/` |
| `.ai/project/**`, `CLAUDE.md` outside the block, `.claude/settings.json` | never touched |
| a shared file the plugin once shipped, unedited | proposed `delete?` — the project reads the shared tree instead, once you confirm |
| a shared file the project edited | kept as an override, with a hint that it no longer receives the plugin's changes |

Changes to `.ai/policies/*.json` are listed per key and need your confirmation.

## Schema 6: the shared files

`.ai/VERSION` is the tree's schema; the current one is **6**. Migration 0006 adds a `## Shared files` section to `.ai/AGENTS.md`, then proposes every unedited copy of a shared file for deletion. It deletes nothing while any installed home lacks the shared file it would fall back to, and holds `VERSION` at 5 until you confirm:

```bash
/project-update --apply --confirm-delete NAME    # in a terminal of your own, not an agent session
```

Every machine of a team upgrades the plugin before a project at schema 6 is committed; an older plugin refuses it.

**Rollback is git first.** Commit `.ai/` before the run, then `git restore --source=<commit before> --staged --worktree -- .ai`. Without a commit, the originals under `.ai/reports/project-update-<date>/original/` bring the deleted files back, and `printf '5\n' > .ai/VERSION` writes the schema back.

## Adopt another AI tool's layout

Spec Kit (`.specify/`, `specs/`), Kiro (`.kiro/`), Cursor (`.cursorrules`, `.cursor/rules/`), Copilot (`.github/copilot-instructions.md`), AI-DLC, or a `CLAUDE.md`/`AGENTS.md` too large to load every turn:

```text
/project-update --adopt                  # dry run, writes nothing
/project-update --adopt --apply          # moves content into docs/sdlc/ and .ai/
/project-update --adopt --mode coexist   # leaves the files where they are, only routes to them
```

`--apply` keeps each original under `.ai/reports/adopt-<date>/original/` and proves two things on disk: no line lost, no reference left pointing at an old path. A file no row maps stops the run until you decide. The foreign files are deleted only by a separate `--adopt --cleanup`, on a committed tree, with `--apply --confirm-delete NAME` typed in a terminal outside Claude Code or Codex.

## Migrating from claude-routing

One `./install.sh` writes the routing settings from the same profiles, replaces the `claude-routing` block in `~/.claude/CLAUDE.md` with one `claude-agentic` block, and retires `agents/reviewer.md` (replaced by `ai-reviewer`) unless you edited it. Every other hook, agent and setting is kept. A legacy Codex-agentic managed block is renamed in place, never duplicated.

Sources: [README](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md), [`skills/project-update/SKILL.md`](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/skills/project-update/SKILL.md).
