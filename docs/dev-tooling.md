# Development tooling: prek, coverage, and later evaluations

Status: **parked planning note, recorded 2026-12-30.** No work before the 0.7.1
release. Revisit after that release, taking the items **one at a time** in the order
below; each is a standalone change with its own docs and commit. pyinaturalist's dev
setup (`prek`, `nox`, `dotenv`, `ruff`, `pytest-cov`, `pytest-xdist`) is the reference
that prompted this.

## Goal

Close the tooling gaps between us and pyinaturalist without disturbing the pre-release
workspace: add the quality signals we lack (lint in CI, test coverage with goals) and
evaluate, one at a time, the runner tooling that might replace parts of `setup.sh` or
the hook stack.

## Order

1. **prek** - drop-in replacement for pre-commit with the same
   `.pre-commit-config.yaml`.
2. **Coverage** - measure first, then set goals and ratchet them.
3. **Later, one at a time** - ruff, then nox, then dotenv; each is its own decision.

## 1. prek (first)

The config file does not change: prek reads `.pre-commit-config.yaml` and provides the
same `run` / `install` verbs, as pyinaturalist uses it (its nox `lint` session is
`prek run --all-files`, and CI runs `j178/prek-action`). What we gain is a static binary
and the lint gate we do not have: **no workflow in any repo runs lint today** -
`.github/workflows/tests.yml` runs pytest only.

Steps when picked up:

- Add `prek` to the monorepo dev group (or `uv tool install prek`), floor per what
  resolves; relock the root.
- Prefer `uvx prek` in `setup.sh`: `install_hooks` and `cmd_lint` (the two runner
  spots).
- Re-prove the hook path before relying on it: `.git/hooks/pre-commit` currently execs
  the uv-cached interpreter directly (`INSTALL_PYTHON`) so hooks work from VS Code, git
  GUIs and non-interactive ssh, where `~/.local/bin` is not on PATH. Install prek's hook
  in one repo and commit from such a shell; do not delete the shim until that passes.
- Add a lint job per repo's `tests.yml` (prek-action or `prek run --all-files`).
- Docs: `.clinerules` pre-commit section, `CONTRIBUTING.md`, `setup.sh` usage.

## 2. Coverage: measure, then goals

Current state (checked 2026-12-30): no `pytest-cov` / `coverage` in any pyproject or in
the shared venv, no `[tool.coverage.*]` section, no coverage step in CI, no codecov
config.

pyinaturalist reference: `pytest-cov>=5.0` + `pytest-xdist` dev deps;
`[tool.coverage.run]` with `branch = true`, `source`, `omit` for generated files, and
`[tool.coverage.report]` `exclude_lines`; coverage is **opt-in**, not in pytest
`addopts`; CI runs it on the matrix and uploads XML (codecov on the latest Python only).

Rollout constraints (five suites, five lock-owning repos, one shared venv):

- Declare `pytest-cov` in the monorepo root dev group **and** in each of the five test
  repos' `dev` group (`dronefly`, `dronefly-core`, `dronefly-discord`, `dronefly-cli`,
  `dronefly-miner`; `dronefly-doc` has no suite); relock each repo lock and the root;
  `setup.sh check`.
- Never `source = ["dronefly"]`: `dronefly` is one namespace package stitched from three
  editable checkouts in the shared venv. Use the exact paths, relative to the repo root:
  `dronefly/core` (core), `dronefly/discord` (discord), `dronefly/miner` (miner),
  `inatcog` + `ebirdcog` (dronefly), `dronefly_cli` (cli).
- Omit test modules that live inside a measured package: `inatcog/tests/*` (dronefly)
  and `dronefly_cli/tests/*` (cli; its tests are excluded from the wheel).
- Keep coverage out of `addopts`. Add `setup.sh cov [REPO...]` beside `test`, running
  `pytest --cov --cov-report=term-missing` through the shared venv (html into the
  monorepo's untracked `tmp/`); update `setup.sh` usage, `CONTRIBUTING.md`,
  `.clinerules`.
- CI: one coverage step on a single matrix entry per repo (3.11 or latest), XML as a
  workflow artifact. Codecov (diff coverage, history, but a token per repo and a status
  check) is deferred until there is PR traffic.

Goals, after the baseline:

- Record the measured baseline per repo (line + branch) below before setting any
  number; then gate with `--cov-fail-under` in the CI step (CLI, not config, so partial
  local runs never fail spuriously) and **ratchet** it up as gaps close.
- Shape: high floors on the safety-critical, fake-friendly lower layers -
  `dronefly/core` (store, workspace, permissions, schema/migration) and inatcog's
  store/config/intents/api/menu_sessions; `dronefly/discord` helpers similar; lower for
  `dronefly_cli` (REPL); `dronefly-miner` measure only until its single test grows.
- Coverage is a hint for where to write tests, not a target: inatcog's command and
  gateway layers are hard to cover and the answer is to push logic down into core.

| repo | source | baseline (line/branch) | gate |
|---|---|---|---|
| dronefly-core | `dronefly/core` | _to measure_ | _after baseline_ |
| dronefly-discord | `dronefly/discord` | _to measure_ | _after baseline_ |
| dronefly | `inatcog`, `ebirdcog` | _to measure_ | _after baseline_ |
| dronefly-cli | `dronefly_cli` | _to measure_ | _after baseline_ |
| dronefly-miner | `dronefly/miner` | _to measure_ | measure only |

## 3. Later evaluations, one at a time

- **ruff** - the most substantive change: pyinaturalist runs ruff (lint + format +
  import order) + mypy + xenon + typos; ours is flake8 + black + bandit with no type
  check. Decide separately from prek.
- **nox** - a Python task runner fits a Python project, but `setup.sh`'s
  git/ssh/workspace half stays shell, nox has no `--dry-run`, and its
  per-Python-version sessions conflict with the one-venv invariant and the root
  `requires-python` cap (`>=3.11.5,<3.12`). Only fit: `python=False` sessions over the
  shared venv, which leaves two entry points.
- **dotenv** - pyinaturalist declares it with no import anywhere; adopt only when a
  repeated per-developer value exists (e.g. `DRONEFLY_*` overrides in
  `dronefly-bots/bin`), load it in the Python bin scripts, never in library code or
  tests, and never shadowing systemd's `red.env` in production.

## When to revisit

After the 0.7.1 release: prek first, then coverage measure/set goals, then the
remaining evaluations one at a time.
