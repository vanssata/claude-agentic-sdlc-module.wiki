# Known Risks

What 3.0 knowingly does not protect against, each with why it stays and what to do. The full entries are in [docs/known-risks.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/known-risks.md); a project's own open findings are listed by `state.py memory risks`.

| Risk | In one line | What to do |
| --- | --- | --- |
| The guards are a tripwire, not a sandbox | a determined process gets past a regex | keep production secrets off the developer machine, turn on server-side branch protection, review every diff before merge |
| Human approval can be forged by a determined process | a pty, or a written ledger, can approve; every approval is journalled | read the task's `task.md` §Verdict, or `state.py consent audit`, before you merge a full-mode change; an approval you do not remember giving is a finding |
| The deletion gate stops a command, not a script | run `--confirm-delete` in a terminal of your own | a `via: unattended` on a run nobody launched unattended is a finding |
| `AI_UNATTENDED=1` turns the human gates off | export it only in a launcher, never in a shell | check `/rr-status` after an unattended run |
| Three hooks are less protected than the guards | review hook diffs by hand | treat an unexpected diff under `hooks/` like a change to CI configuration; open, `ROADMAP.md` §2 |
| The compaction snapshot runs `git` in the working directory | do not run agents in repositories you do not trust | — |
| Codex runs only hooks you re-approved | open `/hooks` after every upgrade | after every `npx riskrails` that touches Codex, approve the changed entries; the installer ends with that reminder |
| Codex facts are observed, not guaranteed | grep the journals for `missed_reroute` after a Codex upgrade | any line means the reroute stopped matching; `docs/dialog-spike.md` holds the recorded Codex payloads |
| The dialog switch is read in two places | when the dialog and the terminal disagree, use the terminal | `"enabled": false` in `dialog.json` turns the dialog off for the project |
| Budgets and quota are advice, not limits | read the quota with its `stale` field | `runtime-gate.py clear` empties the count after a crash; read `stale` and `resets_at`, not a hard figure |
| `--adopt` edge cases fail safe, not smoothly | adopt on a committed tree, keep `original/` | read the dry run first; keep `original/` until you have checked the result |
| The usage report's parse cache trusts mtime and size | `--no-cache` when a number surprises you | deleting `~/.cache/riskrails/usage-report.json` rebuilds it |

The hooks are defence in depth. Human review and server-side branch protection stay part of the design.
