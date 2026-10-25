[[Home]] · [[Known Risks]] · [[Troubleshooting]]

## What the hooks refuse

| Hook | Runtimes | Where | Refuses |
| --- | --- | --- | --- |
| `ai-git-guard` | both | every repository | force push, remote branch delete, history rewrite, push or merge to a protected branch, `gh pr merge`, `--no-verify`, staging a secret, production deploy commands |
| `ai-path-guard` | both | where `.ai/` exists | reading or writing `.env`, `secrets/`, keys, dumps, production logs; edits to the guards' own config, the task state, the journal, the questions file or the handoff; `state.py approve` from an agent session |
| `ai-scope-guard` | both | during an implementation step | editing a file the approved step does not name — `SCOPE_CHANGE_REQUIRED` |
| `cap-large-read.py` | Claude | every session | an unbounded `Read` over 4 000 lines or 250 KB; an explicit `limit` passes |

And three that refuse nothing:

| Hook | Runtimes | Does |
| --- | --- | --- |
| `context-guard.py` | both | warns from 80% of the compaction point and holds a prompt back once from 120%; before a compaction writes a snapshot of what to keep; on session start writes `session.json` and injects the handoff and pending questions |
| `runtime-gate.py` | both | sends the top model's launches one tier down while it is rate-limited; asks before an EXPERT launch or a fan-out past the plan's budget; journals `model_fallback` and `missed_reroute` |
| `project-scaffold.sh` | Claude | creates the `docs/sdlc/` and runtime layout on `/init` |

## What the path guard reads

The path guard does not only look at file tools. In a Bash command it reads:

- the destinations of `cp`, `mv` and `install`, and the targets of `rm`, including a parent directory of a protected path;
- the segments inside `sh -c`, `bash -c` and `eval`, including padded and quoted spellings, heredocs and multibyte blanks;
- interpreter one-liners that mention `.ai/state/` or `.ai/reports/`.

It does so within the hook timeout: long padded lines are bounded, and paths are resolved in batches. Each Codex `apply_patch` path — every `*** Add/Update/Delete File:` and `*** Move to:` — is checked separately, and one protected or out-of-scope file rejects the whole patch.

## Trust the hooks in Codex

Open `/hooks` and approve the entries after **every** install that touches Codex. Codex keeps each approval as a hash of the entry; a changed entry is skipped until you approve it again.

## Scope is the plan, enforced

An edit outside the current step is refused with `SCOPE_CHANGE_REQUIRED`. Stop, say which file is needed and why, and have the step amended. Rewording the call is not a fix; a guard's refusal is not a hint to rephrase.

## Approval and deletion are a human's

- `state.py approve` needs a terminal on stdin and refuses an agent-session marker; the path guard denies it too. It also refuses when no gate was ever requested.
- `/project-update --confirm-delete` and `--adopt --cleanup` refuse while an agent-session marker (`CLAUDECODE`, Codex's `CODEX_*` variables) is in the environment — including a `!` shell started from the session.
- Every approval and deletion is journalled with who, when and how (`via: terminal` or `via: unattended`).

## Limits

The guards are **regex over a command line or a path**: defence in depth against the honest mistake, **not a sandbox**. A determined process can still read a file through an interpreter, build a command from variables, or use a tool that is not on the hook path. Several hooks fail open on error.

The real backstops: production secrets off the developer machine, server-side branch protection, and a human reading every diff before merge. See [[Known Risks]].

## When a legitimate action is blocked

Read the refusal: scope, a protected path, or an operation. Amend the plan, or ask the maintainer to review the policy. Keep exceptions narrow and written down; never disable a guard to finish a task.

Sources: [Hooks](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hooks.md), [Hook performance](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hook-performance.md).
