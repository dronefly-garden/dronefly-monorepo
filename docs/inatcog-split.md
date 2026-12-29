# Splitting `inatcog` into focused cogs

Status: **parked separate plan, recorded 2026-12-29.** Not planned for 0.7.x or 0.8.x;
revisit later. The operator wants this parked as a whole plan so it is not lost and the
boundaries are written down once. Related parallel track: `docs/red-dpy-cogs.md` (making
our cogs work on both Red and a pure discord.py bot).

## Goal

Replace the one monolithic `INatCog` with a small set of Red cogs with clear
responsibility boundaries, so a bot owner can run the iNaturalist commands they need
without requesting privileged intents they do not need:

1. **Base iNat cog** (the continuing `inatcog`, or a renamed base): the general
   iNaturalist command set and displays - taxon, observation, search, last, map, link,
   image/related, place/project aliases, and the shared user/profile model. It requests
   **no privileged intents**.
2. **Membership & events cog** (working name `inatevent` / `inatmembers`): the command
   set for server membership and events that needs **Guild Members** - event commands
   (`event join/list/leave`), event settings/roles, membership lists/reports, the
   membership/status views that depend on a complete member cache, and member
   arrival/departure welcome/goodbye messages (the role currently provided by the
   third-party `welcome` cog, folded in here). It can be installed only where that
   feature is wanted; other bot owners need not grant the Members intent.
3. **Auto-responders cog** (working name `inatauto`): the optional `dot_taxon` and
   `autoobs` features and their listener/settings, using **Message Content** as an
   optional intent. It is a separate install for owners who want automatic responses;
   the base cog has no message listener and requests no message-content intent.

This is a structural/ownership plan, not a new feature release. It should be picked up
only if the cost is justified by the ability to run leaner instances and by the path
away from Red-specific monolithic plumbing.

## Why

- **Privileged intents should be opt-in by feature.** Today `inatcog/info.json` requests
  both optional intents for every install, even when a server only uses ordinary
  iNaturalist commands. Splitting the membership/events feature out lets a bot owner
  avoid Guild Members entirely; splitting auto-responders out lets them avoid Message
  Content entirely. Our own code keeps the optional-only, graceful-degradation contract
  (settings save, feature does not run, notice is shown) for whatever remains in a cog
  that asks for an optional intent.
- **The membership/events feature is concentrated.** It is heavily used by the
  iNaturalist Discord, but the operator has not heard of other servers using it (apart
  from personal/dev servers tried for testing). Other servers primarily use the
  ordinary taxon/observation tools and should not have to carry the membership/events
  command surface or its intent requirement.
- **Member arrival/departure signaling belongs with member management.** Today that
  signal comes from a third-party `welcome` cog (Trusty-cogs) that not every bot operator
  has and that strictly requires Guild Members; that is a loose dependency for a member
  policy we care about. Folding its arrival/departure messages into the membership/events
  cog keeps the welcome/goodbye signal our members see under our own member model,
  permissions and policies, using the same Guild Members intent the cog already needs.
- **Auto-responders are already optional and listener-shaped.** `dot_taxon`/`autoobs`
  are the only message-content consumers in our code (other than the non-privileged
  menu-session cleanup listener). They naturally form a separate cog that a server can
  install when it wants automatic displays.
- **Red-dependency path.** Smaller cogs with a shared library boundary make it easier to
  move shared iNaturalist services down into `dronefly-core`/`dronefly-discord` and
  eventually off Red, while leaving the Red-specific command wrappers thin.
- **Third-party context.** The split folds the third-party `welcome` cog into the
  membership/events cog (arrival/departure messages) rather than leaving it as a separate
  strict-intent dependency. `retrigger` remains a separate third-party item documented in
  `dronefly-bots/docs/third-party-cogs.md`; a no-privileged-intent instance still needs
  it and the other strict-intent cogs retired or inlined. The split removes our own cog's
  intents as a blocker and makes that goal concrete.

## Current inventory (what has to be divided)

`inatcog` today is a composite `INatCog` mixing:

- **General commands:** `commands/taxon.py`, `obs.py`, `search.py`, `last.py`,
  `map.py`, `place.py`, `project.py`, plus legacy aliases in `commands/user.py`
  (`iuser`, `me`, `my`, `rank`) and the context-menu `Show taxon`.
- **Membership/events:** `commands/event.py` (`event join/list/leave`),
  `commands/user.py` `user_list`/membership report, `commands/inat.py` event settings
  (`inat set event`, `inat clear event`, `inat show events`, `set event role`), and
  `dronefly-discord`'s `MembershipReporter` / `events` helpers. `MembershipReporter`
  takes `members_intent=bot.intents.members` and produces the member badge/status and
  discrepancy report. Existing open issue #82 (mod-only notifications/work queue for
  member status changes) is a related member-management feature idea; this cog is its
  natural home if implemented, but it is not a commitment of this structural split.
- **Member arrival/departure signaling:** the third-party `welcome` cog (Trusty-cogs) is
  loaded on Dronefly and SeedWasp for its arrival/departure messages, but it is not
  present on every bot operator's instance and strictly requires `members`. Fold that
  role into the membership/events cog; inventory its configured messages/channels before
  deciding what to migrate or replace. Command/setting names and the exact parity of
  welcome/goodbye features are open decisions.
- **Auto-responders:** `listeners.py` `_handle_auto_response` and the
  `on_message_without_command` autoobs/dot_taxon branches, `commands/inat.py` settings
  and help for `autoobs`, `dot_taxon`, `listen`, `bot_prefixes` and the `auto`
  preference, plus `maybe_match_obs` and the menu/embed construction they invoke.
- **Shared services:** workspace DB/controller/migration (`workspace.py`, `store.py`,
  `workspace_migrate.py`, `menu_sessions.py`), API/client/queries (`api.py`,
  `client.py`, `query.py`, `*_query.py`, `search.py`), user/place/project tables,
  formatters/menus/embeds, `checks.py`, `intents.py`, `help.py`, and context handling.
- **Privileged-intent disclosure:** `info.json` `optional_privileged_intents`,
  `intents.py`, `tests/test_intents.py`, `tests/test_info_json.py`, and
  `dronefly-bots/checklists/intents.toml` all currently describe one cog exposing both
  optional features.

### Shared boundary problem

The split needs a **shared support layer** so the cogs do not become three copies of
the same monolith:

- **One workspace DB.** Today the bot DB is
  `data/<instance>/cogs/INatCog/workspace.db`, resolved with
  `cog_workspace_db_path(cog)`. A split must keep one database for scopes, aliases,
  user profiles, event projects and `menu_sessions`, with one schema initialization
  and one `red_import_done` cookie. Options: designate the base cog as the DB owner and
  have the other cogs read/write through a shared support package, or move the path to
  a stable shared location and migrate existing DBs in the same release. Multiple
  independent SQLite connections are possible with WAL, but one shared controller/
  connection owner is simpler to reason about and matches the current invariant
  (`LayeredWorkspace` opened once per cog).
- **One API/client and query layer.** The new cogs need the same `iNatClient`,
  workspace tables, user profiles and embed/menu helpers. Moving this shared bot-side
  support into a library package (or a dedicated `inatcommon` package imported by all
  three cogs) is part of the work; `dronefly-core` and `dronefly-discord` remain the
  domain/UI layers.
- **Menu sessions.** `menu_sessions` currently belongs to the one cog's owner. If the
  auto-responder cog posts `TaxonMenu`/`CountMenu` views, either its session hooks use
  the shared `MenuSessions`/DB or the auto cog has its own restored session handling;
  the session table and message key must avoid collisions between cogs.
- **Settings command surface.** `,inat set`/`,inat show` currently contains settings
  for all three concerns (`home`, `server`, `event`, `autoobs`, `dot_taxon`, `listen`,
  `bot_prefixes`). Splitting command groups across cogs is not free in Red: decide
  whether the base cog keeps a shared configuration group (settings save even without
  the feature cog) or each cog exposes its own group; keep help/`INatHelp` coherent
  (only one cog can install the help formatter).
- **User registration vs membership.** `,user add/remove/set/known/home/lang` are needed
  by social buttons and known-user checks in the base cog, while `,user list` and the
  member badge depend on the member cache. Decide whether registration/settings stay in
  the base and only membership reports/events move, or whether the membership cog owns
  the whole user command group and base social features read the shared profiles.
- **Command names and help.** `event`, `user`, `auto`, `inat set/show` and `describe`
  are public command surfaces with docs and checklists. Splitting must preserve
  aliases/help or deliberately change them with a note; Red cannot extend one group
  from another cog without care.
- **Backups, failover and tests.** Existing DB path, backups, `check_standby`, and the
  config-layer checklist assume `cogs/INatCog/workspace.db`; a shared path or ownership
  change is a data-migration step with tests and a checklist update. The intents
  checklist also has to test each new cog's own `info.json`/notices separately.


## Suggested sequence (if picked up)

1. **Design the shared layer first.** Settle the workspace DB path/ownership and a
   shared support package; extract API/client/query/workspace/menu helpers without
   changing commands or intents. Confirm tests and both existing bots still pass.
2. **Split the auto-responders.** Move `dot_taxon`/`autoobs` listener logic, settings,
   help and `intents.py` message-content notices into the new cog; it declares
   `message_content` as an optional intent and preserves the graceful-inert contract.
   Base `inatcog` loses the listener and the Message Content request.
3. **Split membership & events.** Move `event` commands, event settings/roles,
   `user list`/membership reports and member-status/member-badge helpers as agreed;
   the new cog handles `members` (decide required vs optional). Include the folded
   welcome behavior: move member arrival/departure messages from the third-party
   `welcome` cog into this cog, replacing its strict dependency; migrate or reconfigure
   the existing messages and add tests/checklist coverage. Base social/known-user
   features keep working through shared profiles and degrade gracefully if a member
   lookup is unavailable.
4. **Clean up base `inatcog`.** Remove dead feature modules/imports, update `info.json`
   and end-user statement, and decide the plugin packaging/naming and settings command
   layout. Keep `Show taxon`/help ownership explicit.
5. **Migrate live data.** Preserve the existing workspace DB (path migration or shared
   owner), one schema init and one import cookie; test upgrade from a current
   `cogs/INatCog/workspace.db`; update backups/failover/checklists and docs.
6. **Release as its own dev series**, with the split cogs installed together on
   Dronefly/SeedWasp, then individually on a no-privileged-intent test instance to prove
   the base works without intents and the feature cogs are truly optional.

## Open decisions

- Cog/repo layout and names: one repository with multiple top-level cogs, or separate
  packages; whether the base keeps the name `inatcog` and where the shared support
  package lives (`dronefly`, `dronefly-core`, or a new library).
- Whether `user` registration/settings (`user add/remove/set`, profiles) stay in base
  or move with the membership/events cog; where the member badge/`is_member()` lives
  and what base shows without the membership cog.
- `members` in the membership/events cog: required (owners opt in by installing it) or
  optional with the existing notice/degradation; `message_content` in the
  auto-responder cog should remain optional.
- Shared workspace DB path/ownership and migration strategy; how the `menu_sessions`
  table and `bot.add_view` restoration are shared across cogs; how `red_import_done`
  is owned exactly once.
- Whether event configuration (`inat set event`, role settings) stays in the base
  settings surface (it can save without Members) or moves wholesale to the membership
  cog; how to expose settings/help without duplicate `,inat` groups.
- Which commands/settings keep their names and aliases for compatibility; what a
  server loses by installing only the base cog; how to document installations.
- Welcome/goodbye scope and settings: whether to preserve Trusty-cogs `welcome` command
  names/messages and import existing settings, or expose them under our own settings;
  which arrival/departure features (channel messages, DMs, role mentions) are needed.
- Relationship to third-party strict-intent cogs: this plan folds `welcome` into the
  membership/events cog; `retrigger` remains a separate third-party item (retiring with
  `tags` inlining), tracked in `dronefly-bots/docs/third-party-cogs.md`.

## Done when

- Base `inatcog` runs with no privileged intents enabled and its `info.json` requests
  none; ordinary iNat commands and menus work unchanged.
- The membership/events cog is independently installable, owns the event/membership
  commands, member arrival/departure welcome/goodbye messages and the `members` intent
  dependency, and can be omitted without breaking base commands; the third-party
  `welcome` cog is no longer needed.
- The auto-responder cog is independently installable, owns the message listener and
  `dot_taxon`/`autoobs` features, and degrades to inert with the missing-intent notice
  when Message Content is off; base has no message listener.
- Existing instances migrate their workspace/settings with no data loss (one DB, one
  import cookie), and tests/checklists cover the new `info.json` declarations and
  shared-DB path.
- Docs explain which cog provides which commands/intents and which are optional.

