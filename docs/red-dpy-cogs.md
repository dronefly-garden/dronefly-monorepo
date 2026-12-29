# Cogs on Red and on a pure discord.py bot: a parallel track

Status: **parked separate plan, recorded 2026-12-29.** Not planned for 0.7.x or 0.8.x;
it is a parallel development track to revisit later. It is related to, but independent
of, `docs/inatcog-split.md`: neither parked plan is on the immediate horizon for the
0.7.x or 0.8.x releases.

## Goal

Let our own cogs run on **both** a Red bot and a pure `discord.py` bot, from the same
shared implementation rather than forked copies:

- One implementation of command/feature logic, in `dronefly-core` services and
  `dronefly-discord` UI/helpers, with thin runtime entry points.
- A Red entry point keeps the existing Red cog/command/Config/help experience.
- A pure `discord.py` entry point (e.g. the Bombus prototype or a successor) uses
  discord.py commands/app commands, the same workspace DB, and no Red imports.
- Runtime differences are isolated behind adapters, not spread through command bodies.
- This is a parallel capability, not a migration deadline: Red remains the production
  target through 0.7 and 0.8, and the pure d.py host does not need feature parity on day
  one.

## Why consider it

- **Red coupling is the main thing keeping our cogs monolithic.** Command bodies use Red
  `Cog`/`Context`/hybrid commands, cross-invocation via `bot.get_command(...)`,
  `Config`/`data_manager`, `checks`, converters, help and error plumbing. Moving further
  toward Bombus/d.py needs a clean seam, and the existing 0.8 Track A already starts that
  work (`InteractionContext`, shared command services, menu replacement, Bombus
  onboarding).
- **The shared layers already point this way.** `dronefly-core` is framework-agnostic
  (models, clients, queries, workspace, permissions); `dronefly-discord` is a
  discord.py layer (embeds, menus, users/members helpers). A dual-runtime track lets
  both consume the same layers instead of forcing Red-shaped APIs into core.
- **A pure d.py host is a useful test of portability and intent discipline.** It can
  run without Red's `Config`, help formatter, cogs or privileged-intent defaults, which
  keeps the base cog honest about dependencies and optional features.
- **The inatcog split compounds with it.** Smaller base/membership/auto-responder cogs
  are easier to host in two runtimes and make the optional-intent boundaries explicit;
  either plan can inform the other, but neither blocks 0.7.x/0.8.x.

## Current state and what is Red-specific

- `dronefly-core`: domain models, query parsers, iNat client, workspace/controller,
  shared command services (`dronefly/core/commands`), permissions. Already portable.
- `dronefly-discord`: Discord UI layer - embeds, menus, user/member helpers,
  `InteractionContext` (currently minimal), settings formatting. Mostly discord.py
  already; some helpers assume Red's context/menu conventions.
- `dronefly`: Red cogs (`inatcog`, `ebirdcog`) built on Red `commands.Cog`, hybrid
  groups, `commands.Context`, `Config` migration, `data_manager`, checks/converters,
  custom help, `cog_before_invoke`/`cog_unload`, command-to-command calls,
  `bot.dispatch("commandstats_action")`, Red owner IDs/intents and `bot.add_view`
  wrappers. `inatcog` is the main target; `ebirdcog` is frozen/discontinued.
- `bombus`: a small pure `discord.py` prototype with a `Bombus` client and two app
  commands (`taxon show`, `taxon image`) using `dronefly-core`/`dronefly-discord`; it is
  stale, uses a local `sys.path` hack and an old `Config`, and has no workspace or
  shared command services yet. It is the obvious reference host if this track is picked
  up, but no decision has been made to use it rather than a fresh minimal host.

### Red-specific seams to isolate

- **Context/response:** Red `commands.Context`/hybrid `InteractionContext` versus
  discord.py `Interaction`/`commands.Context`: `send`, `defer`, `typing`,
  `clean_prefix`, `author`, `guild`, `channel`, `interaction`, `message`, `cog`.
- **Command execution and bridging:** commands currently invoke other commands
  (`obs search`, `taxon`, `project`, `place`, `life`, `last`, `taxon image`); a pure
  d.py app-command host needs an invocation/callback bridge, not `bot.get_command`.
- **Settings/config:** `WorkspaceConfig` is portable; Red `Config` is legacy/import
  only. The pure d.py host must not depend on Red's `Config`, `data_manager` paths or
  the Red JSON migration.
- **Permissions and checks:** Red's `checks`/`permissions` decorators, `can_manage_*`,
  owner IDs, role/member checks; `dronefly-core.permissions` already exposes portable
  policy pieces.
- **Help, docs and errors:** `INatHelp`/help topics/`test_help_limits` are Red-specific;
  pure d.py needs command descriptions and error surfaces with shared content.
- **Converters/autocomplete:** Red converters (`NaturalQueryConverter`,
  `TaxonReplyConverter`, `MemberConverter`, `ServerScopeConverter`, etc.) and
  autocomplete currently assume Red command context; the parsing/domain parts are
  portable.
- **Lifecycle and views:** `cog_before_invoke`/`cog_unload`, per-cog data paths,
  `bot.add_view`, `menu_sessions` restoration and `cog`/`bot` attributes on
  `DiscordBaseMenu`; discord.py views/menus themselves are shareable.
- **Runtime facts:** owner IDs, intents, member cache, caches, `bot.loop`, dispatch
  events and `commandstats` bridging.

## Candidate approaches

1. **Shared services + thin runtime entry points (preferred).**
   Keep feature logic in `dronefly-core` services and `dronefly-discord` helpers;
   each cog has a Red adapter (current `setup()`, hybrid commands, Red help/checks) and
   a discord.py adapter (app commands or `discord.ext.commands`, context adapter, simple
   command registry). No feature logic in either adapter; no Red imports in shared modules.
2. **A portability package.** Add a small `dronefly`/shared support package for bot-side
   pieces that are not yet in core (API/tables/workspace ownership, menu session
   restoration, context protocol), imported by Red and d.py entry points. This overlaps
   the shared-boundary work in `docs/inatcog-split.md`.
3. **Dual-loadable cog packages.** Red downloader loads a cog folder with `setup()`;
   a pure d.py host loads the same package via a separate `setup_dpy()`/extension
   entry point. Conditional Red imports keep pure d.py installable without Red. This
   must not produce two divergent command implementations.
4. **Separate thin packages** (Red cog wrappers and d.py wrappers around a shared
   library), if conditional packaging gets too fragile. Avoid forking the logic; wrappers
   should only adapt registration/context/help.

The likely shape is (1)+(2), with (3) if a single package can stay cleanly importable
without Red; (4) is a fallback, not the default.

## Suggested sequence (if picked up)

1. **Prove the seam on one feature.** Pick a small, high-value command (e.g. `taxon
   show`/`image`, then a shared user/profile command) and run it on both a Red cog and
   Bombus using the same core service and discord.py menu/embed code. Record the adapter
   surface it actually needs; do not start with a full rewrite.
2. **Define the context/runtime protocol.** Expand `dronefly-discord.commands`
   `InteractionContext`/a `CommandContext` protocol covering send/defer/typing/prefix/
   author/guild/channel/interaction/cog and command bridging; implement Red and d.py
   adapters. Move shared command logic into `dronefly-core` services as it is extracted.
3. **Extract command services from `inatcog`.** Start with the base cog command set from
   `docs/inatcog-split.md` (taxon/obs/search/last/map/link/place/project/user profile);
   keep Red decorators/converters in the Red adapter and share argument parsing/domain
   operations. The membership/events and auto-responder cogs can follow once the seam
   is proven, with their own runtime adapters and optional intents.
4. **Modernize or replace Bombus as the pure d.py reference host.** Use the workspace
   DB (no Red `Config`/`data_manager`), `dronefly-core` commands, `dronefly-discord`
   menus/embeds, native app-command descriptions/autocomplete; wire one or two cogs end
   to end. Keep it optional/dev until parity and hosting decisions are made.
5. **Packaging, lifecycle, docs and tests.** Decide package layout/entry points;
   hook setup paths/lifecycle; test shared services once and run smoke tests per runtime;
   update docs/help and checklists; keep Red-only tests/imports isolated.
6. **Parallel evaluation, not a cutover.** Keep this track behind the Red production
   path; decide later whether to support both runtimes generally or use it to evaluate a
   Bombus successor. Re-evaluate after `inatcog-split.md` or other portability work
   makes progress.

## Open decisions

- Which pure d.py host and command style: Bombus (modernized) vs a new minimal host;
  app commands only vs `discord.ext.commands` hybrid/prefix compatibility.
- Package layout: one repo with dual entry points, shared library + wrappers, or
  separate cog packages; how Red Downloader and pure d.py install them.
- How much of Red's current command surface is guaranteed in pure d.py (slash-only
  parity, hybrid message commands, aliases/prefix commands, help topics).
- The shared layer's home: extend `dronefly-core`/`dronefly-discord` versus a new
  support package; how workspace/cog-data ownership and `menu_sessions` work when both
  runtimes share the same database.
- Red-only compatibility: keep `Config`/legacy migration and `INatHelp` strictly in the
  Red adapter; what happens to `commandstats` bridging and Red-specific checks.
- How this track coordinates with `docs/inatcog-split.md` (shared support package and
  smaller cogs) and with 0.8 Track A (shared command services, `InteractionContext`,
  menu replacement, Bombus onboarding). Neither parked plan is an immediate 0.7.x or
  0.8.x commitment.

## Done when

- One base feature/command runs in both a Red cog and a pure discord.py bot with no
  duplicated feature logic, using the shared service + UI layers and a documented
  context/runtime adapter.
- The pure d.py host installs/runs without importing Red (`redbot`) and without Red
  `Config`/`data_manager`; Red keeps its current cog behavior and help.
- Shared tests cover the service/UI logic; per-runtime smoke tests cover registration,
  context/response, menus and optional-intent behavior.
- Packaging, docs and checklist notes make clear which cogs support which runtime and
  whether this remains a parallel track or becomes a release target.

