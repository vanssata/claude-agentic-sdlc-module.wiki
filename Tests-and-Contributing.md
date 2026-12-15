# Tests and Contributing

## Tests

```bash
python3 -I tests/run_suite.py --serial test_guard_characterization.TestTimed --serial test_dialog_gate.TestGateFastPath --serial test_statusline_task.TestStatuslineTask.test_cost_with_100_decisions --serial test_rr_store.TestTimed --serial test_ai_path_guard.TestAiPathGuard.test_11_a_padded_line_cannot_outrun_the_hook_timeout --serial test_ai_path_guard.TestAiPathGuard.test_22c_the_store_patterns_are_timed --serial test_note_store.TestTimed
python3 -I -m unittest discover -s tests -p 'test_*.py'      # CI's serial oracle, same test ids
AI_E2E=1 python3 -I -m unittest discover -s tests -p test_end_to_end.py
```

The parallel suite covers the following areas on Python 3.11 and newer.

- Antigravity event mapping, plugin validation and runtime discovery with Google session markers,
- the guards against Claude Code and Codex fixtures and a golden of 1 341 recorded decisions, byte for byte, with timed cases that hold the hot path under its budget;
- the state machine, the weight, the batch loop, the dialog contract and the documents rule;
- the compact record and its pre-push validator;
- the installer for every plan and `--target`, its wizard (a pty run), `--uninstall` and the backup stamps, the Codex agent renderer and the `config.toml` merge against a fixture full of third-party settings;
- `/rr-setup --update` against projects scaffolded from the oldest shipped templates and edited by hand, and the regenerate fixtures; a fixture file ignored by git fails a test;
- an end-to-end run that installs Claude Code and Codex into scratch directories, drives one task through the guards from Claude and then from Codex, and proves both see the same state.

No suite reads or writes the developer's real `~/.claude` or `~/.codex`.

Guard changes in particular:

```bash
python3 -I tests/run_suite.py tests/test_ai_git_guard.py tests/test_ai_path_guard.py tests/test_ai_scope_guard.py
python3 -I -m unittest discover -s tests -p test_guard_characterization.py
python3 -I tools/golden-diff.py            # which golden records moved against HEAD
```

A deliberate rule change re-records with `tools/golden-diff.py --record` and the diff is read record by record ([docs/hook-performance.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hook-performance.md)).

A new or changed name in `skills/ai-task/rr_state/` runs `python3 tools/state-partition.py --write`: it fills `kind`, `signature` and `value_hash` and appends new names (printing `added:` and `PROBLEM:`), and never deletes.

## Releases

A release is a version bump merged to `main`: `python3 tools/sync-version.py X.Y.Z` sets the version keys (since 4.4 also the version in `README.md`, `docs/installation.md` and `docs/getting-started.md`, skipped for a prerelease), the commit carries a `## [X.Y.Z]` section of `CHANGELOG.md` (the release notes), and merging it starts the Release workflow, which tests the tree, tags `vX.Y.Z`, publishes to npm with provenance and opens the GitHub Release. A missing or empty CHANGELOG section fails the release. Pushing a tag by hand still works. After a red verify nothing is tagged or published and nothing retries; merge the fix, then tag it by hand (the header of `.github/workflows/npm-publish.yml` has the steps). **Agents never publish**: `npm publish` from a machine is refused by the git guard on purpose.

## Contributing, security and license

- [CONTRIBUTING.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/CONTRIBUTING.md): setup, tests, how a guard change is proved, how a change gets merged
- [SECURITY.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/SECURITY.md): what counts as a vulnerability and how to report one privately
- [LICENSE](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/LICENSE): MIT
