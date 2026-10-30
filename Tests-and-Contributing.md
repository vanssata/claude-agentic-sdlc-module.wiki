# Tests and Contributing

## Tests

```bash
python3 -I tests/run_suite.py --serial test_guard_characterization.TestTimed --serial test_dialog_gate.TestGateFastPath
python3 -I -m unittest discover -s tests -p 'test_*.py'      # CI's serial oracle, same test ids
AI_E2E=1 python3 -I -m unittest discover -s tests -p test_end_to_end.py
```

Fifty-six suites, 979 tests, about 75 seconds in parallel:

- the guards against JSON fixtures for both runtimes and a golden of 1 341 recorded decisions, byte for byte, with timed cases that hold the hot path under its budget;
- the state machine, the weight, the batch loop, the dialog contract and the documents rule;
- the compact record and its pre-push validator;
- the installer for every plan and `--target`, the Codex agent renderer and the `config.toml` merge against a fixture full of third-party settings;
- `/rr-setup --update` against projects scaffolded from the oldest shipped templates and edited by hand; `--adopt` against Spec Kit, Kiro and Cursor fixtures;
- an end-to-end run that installs both runtimes into scratch directories, drives one task through the guards from Claude and then from Codex, and proves both see the same state.

No suite reads or writes the developer's real `~/.claude` or `~/.codex`.

Guard changes in particular:

```bash
python3 -I tests/run_suite.py tests/test_ai_git_guard.py tests/test_ai_path_guard.py tests/test_ai_scope_guard.py
python3 -I -m unittest discover -s tests -p test_guard_characterization.py
python3 -I tools/golden-diff.py            # which golden records moved against HEAD
```

A deliberate rule change re-records with `tools/golden-diff.py --record` and the diff is read record by record ([docs/hook-performance.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/docs/hook-performance.md)).

## Contributing, security and license

- [CONTRIBUTING.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/CONTRIBUTING.md): setup, tests, how a guard change is proved, how a change gets merged
- [SECURITY.md](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/SECURITY.md): what counts as a vulnerability and how to report one privately
- [LICENSE](https://github.com/vanssata/claude-agentic-sdlc-module/blob/main/LICENSE): MIT
