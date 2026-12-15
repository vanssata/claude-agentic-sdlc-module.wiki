# Hooks and Safety

An instruction file asks; a hook refuses.

## The guards (README)

| Hook | Where | Does |
| --- | --- | --- |
| `ai-guard.py` — **git** | all three clients, on matched tools | refuses force push, remote branch delete, history rewrite, push or merge to a protected branch, `gh pr merge`, `--no-verify`, staging a secret, production deploy commands, `npm publish`; unapproved commits and pushes. Antigravity requires a human terminal for both |
| `ai-guard.py` — **paths** | where `.ai/` exists | refuses reading or writing `.env`, `secrets/`, keys, dumps, production logs; writing the task state, the journal, `task.md`, the policies' JSON, the compact record, the installed guards; the human-only `state.py` and `update.py` commands from an agent |
| `ai-guard.py` — **scope** | during an implementation step | refuses editing a file the step does not name, with `SCOPE_CHANGE_REQUIRED` |
| `ai-guard.py` — **decision** | Claude Code and Codex | holds every tool until the dialog is answered or settled in the terminal |
| `cap-large-read.py` | Claude Code and Antigravity | refuses an unbounded `Read` over 4 000 lines or 250 KB; a `limit` within the budget passes |
| `context-guard.py` | Claude Code and Codex | warns from 80% of the compaction point, snapshots before a compaction, injects the handoff at session start, checks plan drift |
| `runtime-gate.py` | Claude Code and Codex | sends the top model's launches one tier down during an outage or at 90% of the weekly limit; asks before an EXPERT launch past the budget |
| `dialog-gate.py` | Claude Code and Codex | records your picks from the runtime's dialog; holds the turn while a decision is open |

Antigravity runs `ai-guard.py` before supported commands, reads, writes and edits. For `read_file` and `view_file`, use `StartLine` and `EndLine` to bound the read. The native plugin has no dialog recorder. Run human approvals in a terminal.

Every path of a Codex `apply_patch` is checked on its own. The guards are regex over a command line or a path — a tripwire for the honest mistake, **not a security boundary**; the real backstops are branch protection, secrets off the developer machine and human review.

## All hooks and their events

| Hook | Runtimes | Does |
| --- | --- | --- |
| `ai-guard.py` | both, `PreToolUse` on every tool | four checks in order — **decision**, **git**, **paths**, **scope**; the first refusal wins |
| `cap-large-read.py` | Claude | refuses an unbounded `Read` over 4 000 lines or 250 KB |
| `context-guard.py` | Claude Code and Codex | warns from 80% of the compaction point, snapshots before a compaction, injects the handoff at session start, checks plan drift |
| `runtime-gate.py` | Claude Code and Codex | reroutes the top model during an outage or at 90% of the weekly limit; asks before an EXPERT launch past the budget |
| `dialog-gate.py` | Claude Code and Codex | records your picks from the runtime's own dialog; holds the turn while a decision is open |
| `project-scaffold.sh` | Claude, `Setup:init` | creates `docs/sdlc/` on `/init`; never overwrites |
| `memory-pre-push.py` | git `pre-push` | validates the compact record before it travels; installed only when the record is shared through git (`memory enable --share git`), and exits 0 for a local record |

All hooks run with `python3 -I -S`, print nothing when they allow, and **fail open** on an internal error — except the git consent rule when the consent ledger cannot be read, and `state.py approve` from an agent, which fail closed. Codex's `apply_patch` is checked path by path; one refused path rejects the whole patch.

## Git check — every repository

Refuses: staging a secret (`git add .` / `-A` are expanded first); force push (incl. `--force-with-lease`); remote branch delete; history rewrite (`filter-branch`, `filter-repo`, `push --mirror`); push to a protected branch (`main`, `master`, `production`, `prod`, `stable`, `release/*`, `hotfix/*`); merge or `reset --hard` on a protected branch, `gh pr merge`; `--no-verify`; production deploy commands (argocd, helm/kubectl on prod, terraform apply/destroy, fly, vercel, netlify, deployer, capistrano); `npm publish` and `npm version`.

**Consent.** With the dialog on, a `git commit` or `git push` runs only as the next live pick you made in the dialog, verbatim; anything else is `CONSENT_REQUIRED`. A pick never lifts the other rules.

Configure in `~/.claude/hooks/ai-git-guard.json` (and the Codex copy): `protected_branches`, `deploy_patterns`, `sensitive_staging_patterns`, `allow_force_push_repos`, `allow_protected_push_repos`. Seeded once, never overwritten.

## Path check — where `.ai/` exists

| List | On | Examples |
| --- | --- | --- |
| `deny_patterns` — secrets | read **and** write | `.env` variants, `secrets/`, `credentials/`, `.ssh/`, keys, `*.pem`, `kubeconfig`, SQL/CSV dumps, production logs, `auth.json` |
| `allow_patterns` | lifts a deny | `.env.example`, `.env.dist`, `.env.sample`, `migrations/*.sql`, `tests/*.sql`, `fixtures/*.sql`, `fixtures/*.csv` |
| `protected_config_patterns` | write refused always | `.ai/state/`, `task.md`, `events.jsonl`, `.ai/policies/*.json`, `.ai/memory/`, the installed guards, `state.py` |
| `task_protected_patterns` | write refused while a task is in flight | `.claude/settings*.json`, `.codex/config.toml`, `.ai/policies/`, the shared tree |

Symlinks are resolved; `sh -c` / `eval` segments and interpreter one-liners are scanned; overlong commands that name a guarded path are refused. A project adds `allow_patterns` in `.ai/policies/path-guard.json`; it cannot remove a shipped deny.

**Human-only commands** (refused from an agent; pass as the dialog's pick or under `AI_UNATTENDED=1`): `state.py approve` while a task is in flight, `state.py profile set`, any `--by <name>` verdict with the dialog on, `update.py --apply --confirm-delete`.

## Scope check — during an implementation step

A write to a file the current step does not name is refused with `SCOPE_CHANGE_REQUIRED`. Never reword the write: widen the task with `state.py start --amend --files "+<path>" --why "…"` (journaled), or leave the file for its own task.

## Decision check and the dialog

`state.py` opens a decision — the approval at close, a budget refusal, a guarded git command — in `.ai/state/decision.json`; the runtime's question tool (`AskUserQuestion` / `request_user_input`) shows it; `dialog-gate.py` records the pick in `consent.jsonl`. While a decision is open every other tool is refused with `DECISION_PENDING`. Switch: `.ai/policies/dialog.json` (`"enabled": false` turns it off; then the same decisions are commands in your own terminal). The dialog is inert under `AI_UNATTENDED=1` (set when non-empty and not `0`, `false` or `no`), inside a subagent, and when `CLAUDE_CODE_SESSION_ATTENDED=0` (a background job, `claude -p`, the SDK) unless `dialog.json` has `"background_sessions": true`; it never covers an SDK entrypoint. A second open decision with the same question text is refused (`DECISION_DUPLICATE`, exit 6). `/rr-setup` opens its own option decisions through the same dialog.

**Dialog first (4.3).** With the dialog on, a refusal names the dialog before the terminal: the Stop hook's fallback ("Reply in this chat …"), `CONSENT_REQUIRED`, the `approve` refusals of the guard and of `state.py`, the mode, batch, suite-budget and review-budget refusals, the gate and its questions. With the dialog off, and under `AI_UNATTENDED`, every text is the one of 4.2.0. Every command a dialog offers carries a description in plain words (what an approval, a commit, a push, a run past the budget or an install does), stored in the decision. `batch on --by` and an update (`decision open --kind install`) are offered the same way. An `npx riskrails@… --yes` pick is spent when it runs, as a git pick is; before 4.3 it stayed pending and held every tool. `npx` is not a guarded command and the pending gate does not hold a subagent ([[Known Risks]]).

**What waits on you (4.3).** The statusline shows the task, its mode and stage and `waiting on you: D3 Q2 G1`; `/rr-status` and `state.py status` open with `waiting on you: …` or `waiting on the agent: …`. With no task and no open decision both are as before.

## context-guard and runtime-gate

- **context-guard**: warns once per 10k tokens from 80% of the compaction point; with `--context economy` it also holds a prompt once from 120%. `PreCompact` writes a snapshot that returns as "Session state before compaction"; `SessionStart` injects `handoff.md` and pending questions. `AI_CONTEXT_WARN_TOKENS` / `AI_CONTEXT_BLOCK_TOKENS` tune it.
- **runtime-gate**: Fable → Opus (or EXPERT → STRONG on Codex) during an outage, held for a TTL; from 90% weekly usage every Fable launch goes to Opus. `runtime-gate.py status | clear | quota --json`. Every reroute is journaled as `model_fallback`. Only the `AI_RUNTIME_GATE*` variables are read; the 3.x Fable and Codex gate variables are ignored. The statusline wrapper is `runtime-gate.py statusline --context --line` by default (or `--then '<your command>'` after `--statusline own`).

## What these guards are, and are not

A guard is a regex over a command line or a path — a **tripwire for the honest mistake, not a security boundary**. The real backstops are server-side branch protection, secrets off the developer machine and human review of every diff. See [[Known Risks]].

## Turning a rule off for one repository

- git: `allow_force_push_repos` / `allow_protected_push_repos` in `ai-git-guard.json`;
- paths: `allow_patterns` in `.ai/policies/path-guard.json`;
- dialog: `"enabled": false` in `.ai/policies/dialog.json`;
- scope: it is the plan — widen the task with `start --amend`.

Every rule in full: [docs/hooks.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hooks.md).
