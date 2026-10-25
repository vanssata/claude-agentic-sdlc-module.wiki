[[Home]] · [[Hooks and Safety]] · [[Troubleshooting]]

What version 2.0.2 knowingly does **not** protect against. None is a secret: each was found in a review or a spec, then accepted or deferred with a written reason. The full entries — why each stays, what limits the damage, the source — are in the repository's Known risks section.

| Risk | What can happen | What to do |
| --- | --- | --- |
| **The guards are a tripwire, not a sandbox** | every rule is a regex; a process can read `.env` through an interpreter, build a command from variables, or use a tool off the hook path | keep production secrets off the developer machine, turn on server-side branch protection, review every diff |
| **Human approval can be forged by a determined process** | an obfuscated `approve` that also allocates a pty can pass | read `state.py events` for the approval before merging a T4–T6 change; an approval you do not remember is a finding |
| **The deletion gate stops an agent's command, not an agent's script** | a script file, a variable or `xargs` can carry `--confirm-delete` past the hook; `adopt.py` still needs the agent markers unset | run `--confirm-delete` in a terminal of your own; a `via: unattended` nobody launched is a finding |
| **`AI_UNATTENDED=1` turns the human gates off** | any process passes the human-present check | export it only in a launcher's environment, never in an interactive shell; check `/ai-status` after an unattended run |
| **The routing hooks are less protected than the guards** | `runtime-gate.py` and `context-guard.py` are not yet frozen by the path guard | treat an unexpected diff under `hooks/` like a CI change; review by hand |
| **The compaction snapshot runs `git` in the working directory** | a hostile repository's git config (e.g. `core.fsmonitor`) can run code | do not run agent sessions in repositories you do not trust |
| **Codex runs only hooks you re-approved** | after an upgrade changes an entry, Codex silently skips it | approve the changed entries in `/hooks` after every install |
| **Codex facts are observed, not guaranteed** | a Codex release can make the reroute or fan-out check silently miss | after a Codex upgrade, run `state.py events --type missed_reroute` |
| **Budgets and quota are advice, not limits** | quota can be stale; a crashed agent can leave a running-count entry for 30 minutes | `runtime-gate.py clear` after a crash; read quota with its `stale` and `resets_at` fields |
| **`--adopt` edge cases fail safe, not smoothly** | an interrupted apply or a monorepo subdirectory refuses rather than guesses | adopt on a clean, committed tree; read the dry run; keep `original/` until checked |
| **The usage report's parse cache trusts mtime and size** | a transcript rewritten in place could be counted twice | `--no-cache` settles a surprising number; delete `~/.cache/claude-agentic/usage-report.json` to rebuild |

These are documented limits, not vulnerabilities: bypassing a guard on purpose, and behaviour under `AI_UNATTENDED=1`. Anything else that lets an agent past a gate is — report it privately as [SECURITY.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/SECURITY.md) describes.

Sources: [README — Known risks](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/README.md#known-risks), [Hooks](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hooks.md).
