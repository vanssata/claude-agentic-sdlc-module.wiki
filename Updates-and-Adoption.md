[[Home]] · [[Troubleshooting]]

## Installation and project updates are separate

Re-running `./install.sh` from an updated module checkout refreshes the runtime installation. Existing application repositories carry their own copies of policies and templates, so they need a project update as well.

In each initialised project, run:

```text
/project-update
/ai-status
```

Review the dry run, proposed policy changes and any conflicts. In Codex, also inspect `/hooks` for changed registrations that need renewed trust.

## How existing edits are preserved

| Existing content | Update behaviour |
| --- | --- |
| Missing managed file | Create it |
| Unedited shipped template | Replace with the current version |
| Edited Markdown | Merge against the known template history |
| Edited JSON policy | Merge by key, preserving project values where both changed |
| Conflicting edits | Leave a conflict for review rather than overwrite it |
| Repository knowledge under `.ai/project/` | Preserve it |

Unresolved plugin versions are staged under `.ai/local/plugin-update/`. Policy changes are shown for human review. Migrations run in order; unresolved migration requirements can keep the schema version from advancing.

`.ai/VERSION` describes the tree schema. It is different from a policy file's own content version.

## Adopt an existing AI-tool layout

For repositories already using structures such as Spec Kit, Kiro, Cursor, Copilot or AI-DLC, begin with:

```text
/project-update --adopt
```

The dry run maps recognised files to the shared project structure. Review that mapping before applying it. Unmapped files require a human decision.

An applied adoption preserves originals under `.ai/reports/adopt-<date>/original/` and checks for lost content and references pointing to old paths. The `--mode coexist` option keeps the foreign files in place and routes to them.

Cleanup is a separate operation with explicit human confirmation and a committed-tree requirement. Successful adoption is not automatic permission to delete originals.

## Migrating from claude-routing

The installer incorporates the former routing module into claude-agentic, migrates its managed instruction block and handles the superseded reviewer role. Review any reported conflict involving local edits.

## After an update

Check the project status, resolve migration conflicts, review policy changes and confirm that the expected runtime hooks are trusted. Resume any task from its recorded state and handoff.

Sources: [Updating and adoption reference](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md#updating-a-project-after-the-plugin-changes), [Migration reference](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md#migrating-from-claude-routing).