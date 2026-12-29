# Dronefly issue tracker notes

Reference notes from a scan of `dronefly-garden/dronefly` issues on 2026-12-29,
recorded so later planning questions do not require rediscovering the same context.
This is not a backlog: the canonical issue state lives in GitHub.

## Scan scope and caveats

- Fetched all issues (open and closed, including comments) with
  `gh issue list -R dronefly-garden/dronefly --state all --limit 1000`; 170 issues,
  45 open at the scan date. Pull requests were not included.
- Many old issues show `updatedAt` around `2026-11-11T08:33-08:35Z`, apparently a
  bulk metadata/state update rather than new discussion. Do not read that timestamp
  as recent activity.
- Issue state/body is historical context, not a statement of current intent. Several
  old requests were superseded by the 0.7 redesign; review before closing or reviving.
- The issue tracker does not mention `retrigger` or `TagScript` at all, and only one
  issue mentions the `tags` cog. The `tags`/`retrigger` situation is instead documented
  from the participant guide and git history in `docs/tags-retirement.md`.
- `customcom-sortout` was a branch, not an issue; its recovered history is in
  `docs/tags-retirement.md`.

## Planning-relevant issues

| issue | state | what we learned / why it matters | where recorded |
|---|---|---|---|
| [#154 - taxon: support custom commands via tags cog](https://github.com/dronefly-garden/dronefly/issues/154) | open (created 2021-07-15; labels enhancement, taxon) | Proposes `tagset block add` Custom Blocks calling into `dronefly-core` (example: a `binomial` block for an xcsp URL). The author's comment clarifies it is a request to document a block command, not code in the Dronefly cog; blockers were core API access and a standalone core package. Both exist now. It is **not** a tags-retirement plan, but if tags retire its use case needs a native answer or an explicit decision to drop it. | `docs/tags-retirement.md` (history and open decisions) |
| [#66 - last: subcommands for external taxon queries (bonap, etc.)](https://github.com/dronefly-garden/dronefly/issues/66) | open (created 2020-01-12; enhancement, taxon) | Describes `customcom` entries for external URLs (`worms`, `potwo`, `bonap`) and proposes making them an `inat last`/taxon-query feature; comments suggest a `TaxonConverter` and subclassing the `customcom` cog. This is the same native-external-resource direction as the tags plan, though it names `customcom`, not tags. | `docs/tags-retirement.md` (history) |
| [#128 - tab: tabulate observations per observer & per identifier](https://github.com/dronefly-garden/dronefly/issues/128) | open (created 2020-08-26; enhancement, obs) | Asks to migrate `,maverick`, `,topobs` and `,topids` customcoms; a comment splits maverick to #129 and proposes `tab ... per user`/`per ider` tables. `topobs`/`topids` commands and aliases now exist in `inatcog/commands/obs.py`, but the issue is still open; check whether the per-observer/per-identifier `tab` form is complete before treating it as delivered. | `docs/tags-retirement.md` (history) |
| [#129 - tab: Incorporate maverick cc into Dronefly](https://github.com/dronefly-garden/dronefly/issues/129) | closed | Migrated `,maverick` into `,tab maverick`; the final comment records delivery in `54c6ef9`. Useful precedent for custom command migration. | `docs/tags-retirement.md` (history) |
| [#82 - inat: mod-only notification of member status changes](https://github.com/dronefly-garden/dronefly/issues/82) | open (created 2020-02-23; enhancement, user) | Proposes a mod work queue/notification on joins, profile links and departures: report messages in a profiles or private channel, with buttons/mod follow-up, because project add/remove is a judgement call. This is member-management scope; the parked membership/events cog is the natural home if implemented, but it is not part of the structural split. | `docs/inatcog-split.md` |
| [#166 - taxon: slash command with autocomplete](https://github.com/dronefly-garden/dronefly/issues/166) | open (created 2022-04-24; enhancement, taxon, dpy2) | An early app-command autocomplete request focused on iNaturalist API rate limits (60/60s, 10k/day; debounce/caching concerns). It predates the local `dronefly-miner` `taxa.db`/`TaxonAutocompleter`, so its API-quota concern is partly superseded. It aligns with 0.8 Track B. | `docs/roadmap.md` (Track B) and `docs/tags-retirement.md` (autocomplete context) |
| [#218 - Support optional and paraphyletic "virtual taxon" concept](https://github.com/dronefly-garden/dronefly/issues/218) | open (created 2026-11-14; taxon, obs) | Proposes virtual `pyinaturalist.Taxon` entries for `any` and `GROUP_MACROS` in `TaxonAutocompleter` and core queries, because optional taxon parameters currently reject empty selection and macros are not discoverable/autocompletable. Adjacent to source-qualified autocomplete; reuse/extend the autocompleter rather than inventing a parallel path. | `docs/tags-retirement.md` (autocomplete context) |
| [#98 - reactions: ensure API calls kept to minimum necessary for counts](https://github.com/dronefly-garden/dronefly/issues/98) | open (created 2020-05-29) | Old reaction-menu API-efficiency issue; comments proposed three calls to refetch all user/observer counts. Reaction menus are retired in 0.7.1, so the reaction mechanism is superseded; the efficiency question may still apply independently to count displays. | `docs/reaction-menus.md` |
| [#157 - tab: top* subcommands page to your entry reaction](https://github.com/dronefly-garden/dronefly/issues/157) | open (created 2021-08-29; enhancement, obs, user) | Wants a reaction to jump to/highlight the user's own leaderboard entry, with other reactions retaining highlights. Superseded by the 0.7.1 reaction-menu retirement and view-based paging; review for closure. | `docs/reaction-menus.md` |
| [#47 - last: Rewrite as interactions stored in config](https://github.com/dronefly-garden/dronefly/issues/47) | open (created 2019-11-17) | Old design to store bot interactions/history instead of grepping channel history; also covers auto-previewing pasted links and default behaviors for bare commands. Some related state now exists (`menu_sessions` persistence), and #214's saved references overlap the history direction, but this is not a current plan. | issue notes; related to #214 |
| [#214 - query: save references for use in other commands](https://github.com/dronefly-garden/dronefly/issues/214) | open (created 2026-08-12; enhancement) | Proposes a **Reference This** context menu plus `ref` query keyword to replace reply/link chains and maybe replace `last`'s message-history search; also parses member messages' iNat URLs without privileged Message Content. Its comment points at `af2292c` and says link parsing should move to `dronefly.core.parsers.url` for reuse by `,link` and this feature. Already cited in `.clinerules` under the privileged-intent policy. | `.clinerules`; issue notes |

## Open issue themes (all 45 at scan date)

- **Tags/resources:** #154.
- **Taxon/query/display:** #24, #32, #42, #78, #150, #159, #170, #211, #212, #214, #216,
  #217, #218.
- **Observation/tabulation:** #68, #77, #91, #104, #107, #128, #130, #132, #135, #141,
  #152, #160, #162, #165, #171.
- **Map/place:** #34, #69, #70, #76, #88.
- **User/membership:** #82, #95, #99, #140, #164.
- **Last/history/reactions:** #47, #66, #98, #108, #157.
- **Autocomplete/app commands:** #166 (plus #218 under taxa).
- **Bugs:** #170, #211, #216 (also listed by area above).

Most of the remaining open issues are 2019-2022 feature ideas with no current plan;
they are not evidence of current roadmap scope. The old `dpy2` label on #166 is a
historical label, not a current planning marker.
