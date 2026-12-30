# dronefly-monorepo

Part of the [Dronefly Project](https://github.com/dronefly-garden), developed and
maintained by the Dronefly Project team.

The Dronefly workspace: the root `pyproject.toml` and `uv.lock` that pin the whole suite,
the rules for working across it (`.clinerules`), the dependency-health check, and the notes
that span more than one repository.

Development and production use the same layout - this checkout beside its siblings, with
one virtualenv in `.venv`:

| checkout | what it is |
|---|---|
| `../dronefly` | the Red cogs (`inatcog`, `ebirdcog`) and the bot's `pyproject.toml` |
| `../dronefly-core` | iNaturalist services, workspace storage, query parsers |
| `../dronefly-discord` | Discord helpers for Red and discord.py bots |
| `../dronefly-cli` | command-line frontend |
| `../dronefly-miner` | taxon autocomplete database builder |
| `../dronefly-doc` | documentation site (Read the Docs) |
| `../dronefly-bots` | operations: checklists, backup and standby scripts, systemd units |
| `../Red-DiscordBot` | our fork of Red (`dronefly-garden/Red-DiscordBot`, branch `dronefly/3.5`) |

## Getting the workspace

From a `dronefly` checkout, `./setup.sh` clones this repository and whichever siblings are
missing, syncs `dronefly-monorepo/.venv` with `uv sync --locked`, and installs the git hooks.
It is also the workspace's command runner: `test`, `lint`, `check`, `uplift`, `run`, `cli`,
`miner`, `shell` and the `status`/`update`/`sync` set (`./setup.sh help`).
[CONTRIBUTING.md](https://github.com/dronefly-garden/dronefly/blob/main/CONTRIBUTING.md) has
the workspace layout and the dev loop,
[INSTALL.md](https://github.com/dronefly-garden/dronefly/blob/main/INSTALL.md) has running a
bot from it (`[p]addpath` the `dronefly` checkout - there is no Downloader install for the
0.7 cog yet).

## Running the bots from it

Production runs the bots out of this checkout:

```
uv run --directory /home/redbot/dronefly-monorepo redbot <Instance>
```

and under systemd with `dronefly-bots/systemd/red@.service`. `dronefly-bots/README.md` and
`dronefly-bots/docs/hosts.md` hold the deployment and failover notes.

## What lives here

- `pyproject.toml`, `uv.lock` - the workspace root: path sources for the siblings, the
  shared dependency groups, the security floors (`[tool.uv] constraint-dependencies`) and
  the prerelease setting.
- `.clinerules` - how to work in these repositories: versioning, tests, the Red fork, the
  workspace database invariants.
- `scripts/dep_health.py`, `deps-allowlist.toml` - the dependency checks that run in CI
  (`.github/workflows/deps.yml`).
- `docs/backlog.md` - small parked items across the repos. Bigger efforts get their own
  file here: `docs/reaction-menus.md` (retiring the reaction-based menus, implemented
  for 0.7.1) and the parked-beyond-0.8 plans `docs/inatcog-split.md` (split the
  monolithic `inatcog` into base, membership/events and auto-responder cogs, folding
  the third-party `welcome` cog into membership/events) and
  `docs/red-dpy-cogs.md` (parallel Red + pure discord.py runtime track) and
  `docs/tags-retirement.md` (retiring `tags`/`retrigger` into discoverable source-first
  resources). Parked for after the 0.7.1 release: `docs/dev-tooling.md` (prek, coverage
  with goals, then ruff/nox/dotenv evaluated one at a time) and
  `docs/ebirdcog-split.md` (move `ebirdcog` into its own repo, leaving `dronefly`
  `inatcog`-only). `docs/upstream-first.md` is the standing work-with-upstreams-first
  principle (improve pyinaturalist, iNaturalist and other sources before building
  custom) and the `taxa.db` synonym-gap and Wikidata/Wikimedia directions.
  `docs/issue-notes.md` records context from scans of the `dronefly` issue
  tracker. Design notes live with the code (`dronefly-core/docs/`), and operations
  notes with the runbooks (`dronefly-bots/docs/`).
