# Retiring the reaction-based menus

Status: **implemented for the 0.7.1 dev series** (recorded 2026-12-29; code changed
the same day and awaiting the Apis `menus.toml` walk). Not part of 0.7.0; the
operator chose 0.7.1 over 0.7.2. Related open issues #98 and #157 still describe
the retired reaction menus and are superseded; review them for closure once the Apis
walk confirms the replacement.

## Goal

No lettered or emoji reaction buttons left anywhere in `inatcog`:

- every remaining reaction button is replaced by a `discord.ui.Select` (or a button in
  a view, where that is the closer match);
- a select that "does the same thing" is allowed to open a **whole new display**, as
  the reactions do today - it does not have to update the message in place;
- the old reaction machinery goes with it (`add_reactions_with_cancel`, the
  `on_raw_reaction_add`/`remove` handlers, `REACTION_EMOJI` and the `maybe_update_*`
  mutators), leaving no reaction listener in the cog.

## The bridging strategy

The 0.7 redesign left the reaction code where it was on purpose: the new embed menus
(`TaxonMenu`, `CountMenu`, `TaxonListMenu`, `ObservationSearchMenu`) are
`discord.ui.View`s built in `dronefly-discord` over `dronefly-core` menu sources, and
where a control needs to produce a display that already exists as a command, the
control **bridges** to that command instead of the display being moved down through
the layers. That is the pattern this cleanup reuses - no new display design and no
porting of `embeds/inat.py` formatting into core.

The shape, as it already exists in `dronefly/discord/menus.py`:

```python
async def callback(self, interaction: discord.Interaction):
    view = self.view
    taxon = view.select_taxon.taxon()
    if taxon:
        ctx = copy(self.view.ctx)
        ctx.interaction = interaction
        taxon_command = view.ctx.bot.get_command("taxon")
        await taxon_command(ctx, taxon=str(taxon.id))
```

- `ShowTaxonButton` (`menus.py:312`) does exactly this in its callback;
  `ShowObservationButton` (`menus.py:292`) calls the cog-supplied
  `obs_command(ctx, query=str(observation.uri))`. Both live on `TaxonListMenu` /
  `ObservationSearchMenu`: the new menus already "select a result, then open that
  result's display". The button does not defer: the bridged command defers itself
  with the copied context. The taxon id goes in the `taxon` argument because the
  copied context carries the interaction, and the `taxon` command then parses the
  taxon and query arguments separately: an id passed as `query` leaves `taxon` empty
  and raises `EmptyArgument`.
- The social controls on `TaxonMenu` / `CountMenu` (`UserButton`, `QueryUserButton`,
  `HomePlaceButton`, `QueryPlaceButton`, `TaxonomyButton`; `menus.py:639-850`) are the
  button descendants of the old `self`/`user`/`home`/`place`/`taxonomy` reactions.
- For a **select** the same bridge works from the select's `callback`: the option's
  `value` is the taxon id / observation uri / result index, and the callback calls the
  existing command with it.

## What is left (inventory, 2026-12-29)

### 1. The social reaction buttons on taxon and obs embeds

`inatcog/embeds/inat.py`:

- `REACTION_EMOJI` (:91) and the derived sets `TAXON_REACTION_EMOJIS`,
  `NO_PARENT_TAXON_REACTION_EMOJIS`, `TAXON_PLACE_REACTION_EMOJIS`,
  `NO_PARENT_TAXON_PLACE_REACTION_EMOJIS`, `OBS_REACTION_EMOJIS`,
  `OBS_PLACE_REACTION_EMOJIS` (:98-105), gated by `_add_place_emojis` /
  `_add_user_emojis` (:469-483).
- `add_obs_reaction_emojis` (:1055), `add_taxon_reaction_emojis` (:1064),
  `send_embed_for_taxon_image` (:1099, carries the `taxonomy=False` workaround for
  #139), `send_embed_for_taxon` (:1116), `send_obs_embed` (:1136).
- **Live caller: only `inatcog/commands/last.py`** - `last obs <rank>` (:192) and
  `last taxon <rank>` (:303) call `send_embed_for_taxon`. Everything else has moved to
  `TaxonMenu` / `CountMenu`.
- **Already dead:** `send_obs_embed` and `add_obs_reaction_emojis` have no callers, and
  neither does `send_embed_for_taxon_image`.

`inatcog/listeners.py`:

- `handle_member_reaction` (:301) - branches `taxonomy` / `self` / `user` / `home` /
  `place`, builds a `PartialContext` whose `command` is
  `react taxonomy|self|user|home|place` and dispatches `commandstats_action`.
- `maybe_get_reaction` (:422) - emoji whitelist, non-bot / non-spammy member, message
  in `bot.cached_messages`, and `reaction.me`.
- `on_raw_reaction_add` (:460) / `on_raw_reaction_remove` (:475).
- `KNOWN_REACTION_EMOJIS` / `UNKNOWN_REACTION_MSG` (:40-41).

`inatcog/embeds/inat.py` (mutators the reaction handler drives):

- `maybe_update_user` (:1163), `maybe_update_place` (:1192), `maybe_update_user_by_name`
  (:1282), `maybe_update_place_by_name` (:1308), `maybe_update_taxonomy` (:1336),
  `edit_totals_locked` (:1437), `edit_place_totals_locked` (:1533), and `query_locked`
  (:1227) - the "type another user/place name" prompt the user/place reactions open.
- The shadow `INatEmbed` cache they edit: `self.interactions` (`inatcog/inatcog.py:118`;
  `_load_interactions` at :242 is a no-op), `reaction_locks` (:149), `predicate_locks`
  (:150), `member_as` / `spam_intervals` (:81, :151), `_log_ignored_reactions` (:194);
  mixin declarations at `inatcog/interfaces.py:34-53`.

### 2. Cancel / keep reactions

- `inatcog/embeds/common.py:39` `add_reactions_with_cancel`: adds ✕ and optionally ✅,
  waits 45 s for `reaction_add`, then deletes the message or clears the reactions.
- Used by `add_taxon_reaction_emojis` (`with_keep`), `send_obs_embed`, and cancel-only
  `add_reactions_with_cancel(ctx, msg, [])` at `commands/obs.py:616` (`life`),
  `commands/taxon.py:292` (`taxon list`), `:355` and `:362` (`bonap`).

### 3. The lettered reaction menu (`,search` family)

`inatcog/commands/search.py` `_search`:

- A-J regional-indicator "lettered buttons" (:141-149), `DEFAULT_CONTROLS.copy()` with
  one callback per letter (:155-159), arrow reactions for paging, and
  `menu(ctx, embeds, controls, timeout=60)` (:244). 10 results per embed page.
- `display_selected_reaction` (:72) and `update_and_display_selected_reaction` (:82) -
  the callback that opens the result via `_display_selected` (the taxon/project/place
  command, or a user URL).
- Help text: "Use the arrow reaction buttons to navigate through pages. Press a
  lettered reaction button to display the result in more detail." (:255-256).
- The worked example of the replacement already exists: `obs search`
  (`commands/obs.py:337-383`) posts `ObservationSearchMenu`, a select plus a "show
  observation" / "show taxon" button.

### 4. Other Red-`menu()` paginated displays

`from redbot.core.utils.menus import menu, DEFAULT_CONTROLS`:

- `commands/obs.py:764` - `top` leaderboards (community-visible; only when >1 page).
- `commands/user.py:800` - known-members listing (community-visible).
- `commands/inat.py:1062` - `inat show` inspect, which also dumps the inspected
  message's reactions (:1034-1061); the dump goes with the rest.

### 5. Vestiges around the new menus and help

- `clear_reactions_after=` and `delete_message_after=` kwargs still passed to the
  `DiscordBaseMenu` constructors (`commands/obs.py:73-74`, `:380-381`, `:605-606`;
  `commands/taxon.py:120-121`, `:281-282`; `listeners.py:222-223`, `:261-262`). They are
  swallowed by `DiscordBaseMenu.__init__(..., **kwargs)` (`dronefly/discord/menus.py:515`)
  and do nothing.
- "Just extends the default reaction_check to use owner_ids" docstrings:
  `inatcog/menus/generic.py:143`, `dronefly/discord/menus.py:972` and `:1113`.
- `inat test` (`commands/inat.py:545-556`) adds a 🖱️ reaction ("Reactions test.").
- Help: `describe buttons` ("*Social* menu buttons", `commands/inat.py:512-526`) and its
  hidden `buttons` alias; the `taxon` docstring's `[p]reactions` cross-reference
  (`commands/taxon.py:171`) already points at a topic that does not exist.

### Not ours (leave alone)

- `dronefly/discord/members.py:242` `collect_menu_reactions` reads reactions off
  *another cog's* role-menu message (the event membership report).
- `inat show`'s reaction dump reads reactions on arbitrary messages; the dump goes, the
  reading of a message's `reactions` attribute is unrelated.

## Replacement shape, surface by surface

1. **`,search` (site/places/projects/taxa/inactive)** -> a `SearchMenu` view: one
   `discord.ui.Select` of the page's up to 10 results plus Back/Forward/Stop. The select
   callback reuses `_display_selected`, i.e. the same bridge to the `taxon` / `project`
   / `place` command or the user URL. Owner-only as today (the menu belongs to the
   invoker); not persisted.
2. **`,last obs <rank>` / `,last taxon <rank>`** -> bridge to `_start_taxon_menu` (the
   `TaxonMenu` already carries the social controls) instead of a reaction-emoji embed;
   or keep the plain embed with no controls. Delete `send_embed_for_taxon` and the
   emoji family either way.
3. **Cancel/keep-only displays** (`taxon list`, `life`, `bonap`): either open an
   `EmbedMenu` (Stop button, owner-only) or drop the affordance. These messages are
   short-lived notices; decide when doing it.
4. **Paginated community lists** (`,top`, known-members, `inat show`) -> an
   `EmbedListMenu`-like view. Today `EmbedListMenu.interaction_check`
   (`inatcog/menus/generic.py:142`) is owner-only, so community paging needs an explicit
   non-owner variant - or leave these on Red's `menu()` until the general "pagination /
   menu replacement for Red menus" (`docs/roadmap.md`, 0.8 Track A).
5. **`,inat test`** -> drop it, or retarget it at a view.

## Deletions once the surfaces are migrated

- `inatcog/embeds/common.py`: `add_reactions_with_cancel`.
- `inatcog/embeds/inat.py`: `REACTION_EMOJI` and the six emoji lists,
  `_add_place_emojis` / `_add_user_emojis`, `add_obs_reaction_emojis`,
  `add_taxon_reaction_emojis`, `send_embed_for_taxon_image`, `send_embed_for_taxon`,
  `send_obs_embed`, `maybe_update_user`, `maybe_update_place`,
  `maybe_update_user_by_name`, `maybe_update_place_by_name`, `maybe_update_taxonomy`,
  `edit_totals_locked`, `edit_place_totals_locked`, `query_locked`.
- `inatcog/listeners.py`: `handle_member_reaction`, `maybe_get_reaction`,
  `on_raw_reaction_add`, `on_raw_reaction_remove`, `KNOWN_REACTION_EMOJIS`,
  `UNKNOWN_REACTION_MSG`. What remains: `on_message_without_command`,
  `on_raw_message_delete`, `on_raw_bulk_message_delete` and the autoobs / dot-taxon paths.
- `inatcog/inatcog.py`: `interactions`, `_load_interactions`, `reaction_locks`,
  `predicate_locks` (if nothing else uses them), `member_as`, `spam_intervals`,
  `_log_ignored_reactions`; the `interfaces.py` declarations for them. Check that
  `AntiSpam` is not guarding anything else first.
- The kwargs, docstrings, `inat test` reaction and `describe buttons` text above.
- **Done when** `grep -rn 'reaction' inatcog dronefly/discord dronefly/core` returns only
  `collect_menu_reactions`, message-`reactions` reads and comments about Discord's own
  entities.

## Same-round consequences

- **`commandstats` `react …` rows disappear.** They did not count today either
  (`docs/backlog.md`, *Reaction-button presses do not show up in commandstats
  (`react …` rows)*), which is now closed as obsolete; `dronefly-bots/checklists/cogs.toml`
  `stats.action` has been retired.
- **Menu invariants** (`.clinerules`): a posted community menu needs explicit stable
  `custom_id`s and `session_hooks` (persisted in `menu_sessions`, restored by
  `inatcog.menu_sessions`); owner-only paginated menus are not persisted. Decide per
  surface which it is when it is built.
- **User docs**: `dronefly-doc/docs/guide_for_participants.rst` (lines 330, 434) and
  `development_plan.rst` (lines 145, 158) describe reactions; update in the same change.
- **Tests**: `inatcog/tests/test_client.py`'s docstring names the reaction handlers; add
  tests for the new menus/bridges and a regression check that no `add_reaction` call
  remains in `inatcog`.
- **Checklists**: `cogs.toml` `stats.action`, and any other step that instructs the
  tester to press a reaction button.

## Decisions taken for 0.7.1 (2026-12-29)

1. `,search` is an owner-only `SearchMenu` (result select, white check-mark action
   button, Back/Forward/Stop, 15-minute timeout) and is not persisted. Selecting a
   result records it; the check-mark button bridges it to `_display_selected`.
2. `,last obs <rank>` / `,last taxon <rank>` bridge to the `taxon` command, opening
   the normal `TaxonMenu` (and its persisted session) instead of a reaction-emoji
   embed.
3. Cancel/keep-only displays lose the reaction affordance: `EmbedMenu`'s Stop button
   covers a dismissible notice, and plain notices need no control. `add_reactions_with_cancel`
   is deleted.
4. Community paginated lists (`,top`, known-members, `inat show`) use an owner-or-anyone
   `EmbedListMenu` variant (`allow_any_user=True`, 15-minute transient menu); Red's
   `menu()` is removed from `inatcog`.
5. A select records the chosen result; a separate white check-mark action button opens
   it in a new display through the existing bridge pattern (matching `TaxonListMenu`
   and `ObservationSearchMenu`).
6. Select option labels and descriptions are plain text: Discord does not render Markdown
   in a select, so escapes and italics would show literally there. It also renders a masked
   link's text literally in an *embed* (`a.say` link text renders markup and escapes;
   `a.embed test` shows them as typed), so the search embed's link label is the same plain
   text as the select option. `inatcog.search` returns a `SearchResult` carrying both the
   embed `text` line and the plain `label` / URL `description` for the option;
   `make_search_option` reads those fields instead of parsing the Markdown line back out of
   it. `format_taxon_name` keeps its rank prefix and trinomial abbreviation without italics,
   so same-named taxa at different ranks (e.g. Genus vs. Section *Taraxacum*) stay distinct
   in selects and autocomplete choices.
7. Unpersisted menus do not die silently after a restart. Their leftover components have no
   view to dispatch to (the client says "Apis didn't respond in time"), so `initialize()`
   registers persistent fallback views once per bot (`dronefly.discord.menus.
   add_inactive_menu_views`) for every dispatchable menu `custom_id`. discord.py looks a
   per-message view up first, so live and restored menus are unaffected; an orphaned press
   gets the ephemeral `INACTIVE_MENU_NOTICE` ("This menu is no longer active. Please run the
   command again.") and the message's components are cleared. Checked on Apis by
   `menus.toml` `persistence.inactive`.

## Not in scope

- Red's own help/menus and other cogs' reaction listeners (serverstats, role menus).
- `dronefly-discord`'s `collect_menu_reactions` reader of another cog's message.
- Replacing Red's `menu()` for third-party cogs.
- The `commandstats` replacement (`docs/backlog.md`, *Our own stats module instead of
  relying on commandstats*); only the note there that the reaction branches are "the
  first candidates to move" is overtaken by this work.

## Cross-references

- `docs/backlog.md`: *Our own stats module instead of relying on commandstats* (the
  reaction-button `react …` entry closed as obsolete with this cutover).
- `docs/roadmap.md`: 0.8 Track A - "a pagination/menu replacement for Red menus";
  0.7.1 dev series - this cutover and the menu persistence hardening.
- `.clinerules`: the menu invariants (stable `custom_id`s, `session_hooks`, owner-only
  vs community menus).

