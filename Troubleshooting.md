# Troubleshooting

Read the refusal first: every one names the rule and the way out. **A guard's refusal is not a hint to reword the command** — if the rule is wrong for your repository, change the rule.

## Something was blocked

| Message / symptom | Meaning | What to do |
| --- | --- | --- |
| `SCOPE_CHANGE_REQUIRED` | the file is not in the task's files | `state.py start --amend --files "+<path>" --why "…"`, or leave it for its own task (`memory risk add`) |
| a secret refused (`.env`, `secrets/`, a key, a dump) | read and write denied under `.ai/` | a test fixture goes into `allow_patterns` of `.ai/policies/path-guard.json` |
| a control file refused (`.ai/state/`, `task.md`, `.ai/policies/*.json`, hooks) | write-protected; policies also while a task is in flight | edit them between tasks, in your own editor |
| a git command refused | force push, protected branch, `--no-verify`, deploy, `npm publish` | exemptions in `~/.claude/hooks/ai-git-guard.json` |
| `CONSENT_REQUIRED` | a `git commit`/`push` that was not your dialog pick | pick it in the dialog, or run it yourself |
| `DECISION_PENDING` | a decision is open | answer the dialog, or settle it with the terminal command the message prints |
| `RUNTIME_HANDOFF_PENDING` (exit 7) | the task was handed to the other runtime | resume it there, or `handoff --to claude` |
| `old surface` | the task was started by a plugin older than 3.0 | finish it with that version, or `state.py close --abandon` |

## The pipeline did something unexpected

- **The mode went up by itself.** `verify` and `close` re-score reversibility and domain from the real diff (a hunk in `**/Payment/**`, a `DROP` in a migration). It never falls; lowering it is yours: `start --mode light --by <name>` from your terminal.
- **There was no review.** Light mode reviews only on a red fact. Want one anyway? `--mode guarded --by <name>` (or `full` for STRONG) raises it for free.
- **`verify` refused to run the suite again** (exit 6 `SUITE_BUDGET`). Two whole-suite runs per task (eight in a batch). Read the log, fix every failure as one batch, and run the printed command yourself or as the dialog's pick.
- **`close` says `verify required` although the suite was green.** The tree changed after the green run (an edit, a formatter). Run `verify --scope all` again, or the scoped `doc_tests` command when only documents changed.
- **`close` exits 4.** A question is pending: `state.py answer Q1=B`, or fill the `[Answer]:` line in `task.md` and `state.py questions --sync`.
- **A subagent asked a question and stopped.** That is the contract: it returned `QUESTIONS_NEEDED`; answer and the work resumes.
- **The agent cannot approve its own plan.** By design; `approve` needs your terminal or your dialog pick. In CI, `AI_UNATTENDED=1` — never in an interactive shell.
- **`/rr-build` spawned no agents.** The session implements; agents are for reading, judging, arguing and design on named triggers.
- **Claude sent a subagent to read one file.** The file is over 4 000 lines / 250 KB; `cap-large-read` refused the unbounded `Read`.

## Setup and updates

- **I reinstalled the plugin; my project still follows the old rules.** A project owns its copies — run `/rr-setup --update`; `/rr-status` says when it is behind.
- **Where does the verification command come from?** `.ai/policies/testing.md` (`verify_command`, `step_test_command`, `e2e_command`). No e2e suite? Write `e2e_command: none`.
- **My `CLAUDE.md` block got much shorter.** The rest loads on demand through `.ai/AGENTS.md` and `<home>/riskrails/routing.md`; everything outside the block is untouched.
- **MCP servers are off in this project.** The scaffolded `.claude/settings.json` sets `enableAllProjectMcpServers: false`; enable what you need in `policies/tooling.md`.
- **The Codex guards do nothing.** Open `/hooks` and trust the entries; a changed entry loses its trust silently.
- **A guarded review on Codex runs on Sol.** The `ai-reviewer` file pins STRONG there.
- **The installer changed my Codex model from Astra to Sol.** By design: Sol is the session, Astra the EXPERT escalation; the old `config.toml` is under `backups/<date>/`.
- **What do `/ai-task` and the other old names do?** Aliases for one version — see [[Commands]].

More: [docs/faq.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/faq.md).
