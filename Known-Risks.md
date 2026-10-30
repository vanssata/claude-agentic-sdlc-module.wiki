# Known Risks

What version 3.0 knowingly does **not** protect against. Each was found in a review or a spec and accepted or deferred with a written reason. The full entries — risk, why it stays, limits, what to do, source — are in [docs/known-risks.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/known-risks.md); a project's own open findings are listed by `state.py memory risks`.

| Risk | What to do |
| --- | --- |
| **The guards are a tripwire, not a sandbox** — a determined process gets past a regex (variables, base64, a tool not on the hook path) | keep production secrets off the developer machine, turn on server-side branch protection, review every diff |
| **Human approval can be forged by a determined process** — a pty, or a written consent ledger, can approve | read `task.md` §Verdict or `state.py consent audit` before merging a full-mode change; every approval is journalled with `via: terminal / dialog / unattended` |
| **The deletion gate stops an agent's command, not an agent's script** | run `--confirm-delete` only in a terminal of your own |
| **`AI_UNATTENDED=1` turns the human gates off** | export it only in a CI job or launcher, never in an interactive shell; `/rr-status` names every unattended approval |
| **Three hooks are less protected than the guards** | review hook diffs by hand |
| **The compaction snapshot runs `git` in the working directory** | do not run agents in repositories you do not trust |
| **Codex runs only hooks you re-approved** — a changed entry is silently skipped | open `/hooks` after every upgrade and trust the entries |
| **Codex facts are observed, not guaranteed** | grep the journals for `missed_reroute` after a Codex upgrade |
| **The dialog switch is read in two places** | when the dialog and the terminal disagree, use the terminal |
| **Budgets and quota are advice, not limits** | read the quota with its `stale` field (`runtime-gate.py quota --json`) |
| **`--adopt` edge cases fail safe, not smoothly** | adopt on a committed tree, keep `original/` |
| **The usage report's parse cache trusts mtime and size** | `--no-cache` when a number surprises you |

The hooks are defence in depth. Human review and server-side branch protection stay part of the design.
