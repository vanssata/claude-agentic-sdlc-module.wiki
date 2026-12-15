# Model Routing and Context

Google Antigravity manages model selection, scheduling, context and dialogs for Gemini. The profiles below apply to Claude Code and Codex.

The tiers are the contract; the models are the implementation. Prompts name tiers — FAST, BALANCED, STRONG, EXPERT — and the installed profile says which model each tier is on your plan and runtime: `state.py profile --tier STRONG`, or `/rr-status` for all four.

| Tier | Claude Code | Codex | Does |
| --- | --- | --- | --- |
| FAST | `haiku`, low | Terra, low (Luna on balanced-max) | reading and running: `Explore`, `log-reader` |
| BALANCED | `sonnet` | Terra, medium | `ai-discovery`, the guarded review, batch implementers |
| STRONG | `opus`, high | Sol, high | the full review, security review, `architect` in `/rr-spec` |
| EXPERT | Fable 5.1 [1m] on `architect` (Max); Opus without Fable | Astra | what STRONG could not settle |

**The session implements, or the workers you chose (4.6)** — Opus 5.5 [1m] at `medium` on Max, `opusplan` on Pro, Sol on Codex. Expensive tiers run one at a time, on a named trigger.

## Check the active profiles

Run `/rr-status --routing` in a RiskRails project. It reads each runtime’s `riskrails/profile.json` and lists the model and effort for FAST, BALANCED, STRONG and EXPERT.

When the strongest model differs from STRONG, `/rr-spec` and `/rr-plan` can ask which one should design the change. The project setting is `architect` in `.ai/policies/workers.json`. Its default is `ask`.

## Claude Code plans

| Plan | Session | STRONG | EXPERT / `architect` | Compaction |
| --- | --- | --- | --- | --- |
| `pro`, `team-pro` | `opusplan` at medium | opus high | opus high, pinned | model window; 300 000 with economy |
| `max`, `team-max` | Opus 5.5 [1m] at medium | opus high | opus xhigh; `architect` on `fable[1m]` xhigh | ~967k; 800 000 with economy |
| `ultra` (alias `max20`) | as max | | EXPERT twice per task without asking | as max |
| `balanced-max` | Opus 5.5 (200k) | opus high | opus high, no Fable | ~167k |

`--fable no` leaves `architect` on the Opus session. Team seats: Standard → `team-pro`, Premium → `team-max`.

## Codex plans

| Plan | Session | Threads | STRONG | EXPERT |
| --- | --- | --- | --- | --- |
| `free`, `go`, `plus` | Sol medium | 3 (`free`: 1) | Sol high | Astra high |
| `pro-100`, `pro-200`, `pro-500`, `business` | Sol high | 6 | Sol high | Astra xhigh, twice per task |
| `balanced-max` | Sol high | 6 | Sol high | Astra high |

The plan is read from `~/.codex/auth.json`; `--codex-plan` overrides. A Codex agent file's model beats the model asked for at spawn, so the `ai-reviewer` file pins STRONG — a guarded review on Codex runs on Sol, where Claude Code runs it on Sonnet.

**Workers (4.6).** How many run at once comes from the project's level, else the plan's: `low` 2, `medium` 4, `xhigh` 6, `max` the runtime's limit. Codex Free has no workers.

## The runtime gate

While the top model is rate-limited or unreachable, a launch that asks for it goes one tier down; from 90% of the weekly limit every Fable launch goes to Opus until the reset; an EXPERT launch beyond `expert.max_per_task` asks on Claude and explains on Codex. Reroutes are journaled as `model_fallback`.

## Context

Over 80% of measured cost was the session re-reading its context, so the session model and the context length are the levers.

- **One short always-loaded file per runtime**: the managed block is ≤ 2 560 B globally, ≤ 2 048 B per project; `.ai/AGENTS.md` routes each job to the one policy it needs.
- **Readers return excerpts**: large files go to `Explore` (`cap-large-read` refuses unbounded reads over 4 000 lines / 250 KB), test output to a log read by `log-reader`.
- **context-guard** warns from 80% of the compaction point; `--context economy` sets the plan's compaction window and lets it block once at 120%.
- Compaction keeps a snapshot that returns as "Session state before compaction"; `.ai/state/handoff.md` is injected at session start.
- `/rr-status --cost` shows the split per task, model and tier at zero model cost.

Full tables: [docs/routing.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/routing.md).
