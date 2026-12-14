# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

The rules above (commands, layout, rules) are the shared agent rules and apply in full. The notes below add only
what `AGENTS.md` leaves out.

## More commands

```bash
uv run pyflakes src tests .github/scripts          # the lint CI runs
uv run pytest -q --suite=core                      # everything except real-browser tests; no Chrome needed
uv run pytest -q --suite=browser --require-browser # Chrome journeys; fail instead of skip without Chrome
uv run pytest -q --suite=browser --shard=2/3       # one deterministic shard, as CI runs it
uv run --no-project --python 3.9 python -I -c "import sys; sys.path.insert(0, 'src/freehand/runtime'); \
  import agent, providers, auth, shellenv, wsclient, calltrace"   # the runtime-on-3.9 check from CI
for f in desktop/*.js src/freehand/web/*.js; do node --check "$f"; done   # JS syntax check from CI
```

The default `pytest -q` runs the union of `core` and `browser`. A test becomes a browser test when it requests the
`chrome_binary` fixture (directly or through a page fixture), so a new browser-driving test must go through it.
See `docs/ci.md` for CI partitions and failure artifacts.

Desktop (`desktop/`, Electron, no agent code): `npm start`, `npm run smoke`, `npm run dist`; see `desktop/README.md`.

## Big picture

- One agent loop serves every front end. `src/freehand/runtime/agent.py` runs the loop with a single `bash` tool
  (`tool_specs`) and hands turns to `providers.py`, which speaks each model API (streaming via `iter_sse`/`wsclient`).
  `auth.py` holds credentials; `compaction.py` is opt-in rolling summaries, off by default (`docs/config.md`).
- The runtime is a self-contained, stdlib-only directory: it is copied as-is into benchmark containers
  (`integrations/harbor.py`, `runtime/run.sh`). Anything it imports must live inside `runtime/`.
- Front ends sit on top: `cli.py` (entry point) → `ui.py` + `tui.py` for the terminal session; `control.py`
  (`Controller`) drives a session for a program, and `server.py` + `web/` (plain JS) build the browser UI on it;
  `desktop/` wraps `freehand web`.
- `session.py` owns session storage and the first-message context block (which includes `AGENTS.md`); `export.py`
  renders a session to HTML.
- Tests never touch a real API: `tests/fakes.py` and `tests/fake_providers.py` script provider responses, and
  `tests/repl_driver.py` drives the terminal UI in a pseudo-terminal. `nightly-live.yml` is the only live-model job.
- Releases: `docs/releasing.md`. Benchmarks: `docs/benchmarks.md`.
