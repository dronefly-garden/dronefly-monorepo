# Splitting `ebirdcog` into its own repository

Status: **parked planning note, recorded 2026-12-30.** Not before the 0.7.1 release;
pick up soon after. The operator wants `ebirdcog` out of the `dronefly` repo, out of the
coverage discussion, and `ebird-api` off `dronefly`'s dependency surface. It is small
and mechanical.

## Goal

Move the eBird API 2.0 cog out of `dronefly` into its own cog checkout/repo, loaded from
its path, so `dronefly` is `inatcog`-only.

## Current footprint (2026-12-30)

- 264 lines in four files: `ebirdcog.py` 206, `api.py` 31, `info.json`, `__init__.py`.
- Standalone: imports only Red's `commands` / `checks` / `Config`, `ebird.api`,
  `discord` and Red's `redbot.core.utils.menus.menu` (Red's reaction menu - independent
  of the `inatcog` reaction-menu retirement in `docs/reaction-menus.md`). No
  `dronefly_core` / `dronefly_discord` imports; no tests.
- Own `info.json`: name `eBirdCog`, requirements `ebird-api`, `min_bot_version` 3.4.1
  (old; raise to the fork's series version when it moves).

## Coupling to remove

- `dronefly/pyproject.toml`: `[tool.uv.build-backend] module-name =`
  `["inatcog", "ebirdcog"]`.
- `dronefly/scripts/update_dev_deps.py`: the `BASE_DEPS` eBird entry.
- `inatcog/tests/test_info_json.py`: checks `ebirdcog/info.json` and the repo-root
  `info.json`.
- `dronefly/info.json`: repo-level "iNaturalist and eBird cogs" description.
- `dronefly-bots/README.md`: the ebirdcog repo/commit row and the "loaded from the cog
  path" note; `dronefly-bots/checklists/cogs.toml` mentions ebirdcog from the cog path.
- `setup.sh`: `REPOS` / `SIBLINGS` lists; `.clinerules` repo layout and docs lists.

## Deployment touch

Production loads ebirdcog from the cog path (`/home/redbot/dronefly`). Moving the
directory changes where each instance's cog path resolves ebirdcog; update the cog path
config per instance (Apis, Dronefly, SeedWasp; Polistes/Dumbo best effort) and the
`dronefly-bots` README table. Downloader installs are unsupported this series, so there
is no published-install breakage to manage.

## When picked up

1. New repo: the four files, plus LICENSE, README, `pyproject.toml` declaring
   `ebird-api`, `info.json` with `min_bot_version` at the fork's 3.5.26, pre-commit
   config, CI.
2. Remove it from `dronefly`: `module-name`, `BASE_DEPS`, root `info.json`, the
   `test_info_json.py` loop; relock.
3. Update `setup.sh` lists, `.clinerules`, the `dronefly-bots` README and `cogs.toml`,
   and the per-instance cog path configs.
4. Decide the reaction menu: keep Red's `menu()` for now, or modernize later.

## Also removes

- `ebird-api` from `dronefly`'s lock and its Dependabot surface.
- `ebirdcog` from the coverage denominator once coverage is measured
  (`docs/dev-tooling.md`).
