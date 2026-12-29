# Retiring `tags`: discoverable third-party biodiversity resources

Status: **parked planning note, recorded 2026-12-29.** Not planned for 0.7.x or 0.8.x;
revisit later. This is the detailed plan behind the `tags` and `retrigger` rows in
`dronefly-bots/docs/third-party-cogs.md`. See `docs/issue-notes.md` for the 2026-12-29
issue scan that gathered the related issue context.

## Goal

Retire the third-party `tags` cog and its `retrigger` helper by replacing the useful
custom commands with **first-party, discoverable ways to reach third-party biodiversity
and biology resources**. The aim is not to port the tag list as-is: it is to make
resources findable from where users already are (taxon and observation displays,
native commands and autocomplete), and to search third-party taxon catalogues directly
when a taxon is not in iNaturalist's taxonomy.

## The `tags` problem

- **The list is too long to discover.** Participants are expected to remember names
  like `,adw`, `,aesterm`, `,algae`, `,bonapkey`, `,bugguide`, `,fishbaseglossary` and
  many more. Names vary without a consistent scheme, and the same site may need
  different commands for search versus glossary lookups.
- **It is poorly documented and unevenly documented.** Parts of the participant guide
  are website-first and have examples; much of the rest is still a flat command list
  with a URL and one-line description. It is not a browsable catalogue.
- **It is not regularly checked.** The links rot, sites change URL formats, and the
  only maintenance signal has been informal Discord reports (often from Michael
  Pirrello, who asked for or helped author many of the original tags), not issues or
  automated checks. Several tags have only been kept working because of those reports.
- **Usage is concentrated.** Apart from a handful of people who asked for them, the
  tags are not used much. The perceived value is therefore much lower than the
  maintenance and documentation burden suggests.
- **It is a third-party dependency with a privileged-intent cost.** `tags` is an
  external cog, and its associated `retrigger` cog strictly requires Guild Members
  and Message Content to load. Command chains and some tags depend on `retrigger`.
  Neither is first-party, tested on our schedule, or available to every bot operator.
- **It competes with native discoverability.** Native menus, buttons, app commands
  and autocomplete can show a small number of relevant resources in context; a tag
  namespace does not.

## What the replacement should be

### Design principles

1. **Source-first, not name-first.** Organise resources by the third-party source
   (WoRMS, BONAP, FishBase, BugGuide, AlgaeBase, etc.) and its scope, not by an
   ever-growing set of tag names.
2. **Show resources in context.** When a taxon or observation display is already on
   screen, expose the few relevant links for it - a "see also" control, buttons or a
   compact resource section - rather than expecting the user to know a command name.
   Keep this visual and discoverable; do not overwhelm any one display.
3. **Scope by taxon where appropriate.** A fish or other marine organism should make
   WoRMS (and similarly relevant marine/fish sources) discoverable; a plant should
   expose plant sources such as BONAP; a general biology glossary should not be
   attached to every taxon. The number of links visible in any one scope should stay
   small.
4. **Do not gate third-party taxa on iNaturalist taxonomy.** Many marine species (for
   example) are absent from the iNaturalist taxonomy but exist in WoRMS. A resource
   must be reachable without first finding an iNaturalist taxon.
   - One possible route is a source-qualified taxon query/autocomplete, e.g.
     `/taxon show taxon:@worms` switching to a local WoRMS name table or a dedicated
     table in our existing database. We already have taxon autocomplete, and special
     initial keywords already change its scope, so a source qualifier is a natural
     fit. The exact syntax and whether this is a nicknamed `taxon` parameter or a
     source-specific command are open decisions.
   - Other sources may be live-search APIs or a simple list of links to explore on
     the web rather than a local autocomplete dataset.
5. **Choose the interaction per source.** Decide source by source whether we build an
   interface that searches and pulls results directly back into the channel (as we
   did for BONAP) or simply provide a link (or a few links) for exploring the site.
   Both are acceptable; the choice should follow the source's data and value, not a
   requirement to reproduce every tag.
6. **First-party and portable.** The registry, link builders and displays belong in
   our own code (`dronefly-core` / `dronefly-discord`, with Red wrappers or app
   commands), not in TagScript. No TagScript or `tags` dependency should remain.
7. **Maintainable by design.** A source catalogue with tests and some automated
   link/status checking should replace the informal breakage reports. At minimum,
   adding a source should be a data change with a smoke test, not a new undocumented
   tag.


### Provisional axes for categorising resources

- **Scope:** global/cross-disciplinary; taxon-group-limited (Animalia, Chromista,
  Fungi, Plants, etc.); exact taxon/record; glossary or terminology (which may be
  taxon-specific or general).
- **Interaction:** rich native display/search; parameterised link/search;
  plain link-only resource.
- **Data:** URL template only; local autocomplete dataset/table; live source API.
- **Discovery point:** taxon/observation display; a source browser/command; a
  source-qualified taxon autocomplete; general glossary or help surface.

## History and precedent

### The `customcom` to `tags` lineage

What are now tags began as Red core `customcom` entries and were gradually migrated
into Dronefly commands where they made sense, then carried as `tags` custom commands
for the long tail. Relevant issues on `dronefly-garden/dronefly`:

- [#128 - `tab: tabulate observations per observer & per identifier`](https://github.com/dronefly-garden/dronefly/issues/128)
  (open): asks to migrate the `,topobs`/`,topids` customcoms into `tab` commands. Those
  commands/aliases now exist in `inatcog/commands/obs.py`, but the issue remained open
  after its 2026-11-11 metadata update; review whether the per-observer/per-identifier
  `tab` form is complete before treating it as delivered.
- [#129 - `tab: Incorporate maverick cc into Dronefly`](https://github.com/dronefly-garden/dronefly/issues/129)
  (closed): migrated `,maverick` into `,tab maverick`; delivered in `54c6ef9`.
- [#66 - `last: subcommands for external taxon queries (bonap, etc.)`](https://github.com/dronefly-garden/dronefly/issues/66)
  (open): describes using core `customcom` for external taxon search URLs and proposes
  native `last`/taxon-query integration; comments consider a `TaxonConverter` and
  subclassing `customcom`. This is not tags/retrigger, but is the same
  "make the external lookup a native command" direction.
- [#154 - `taxon: support custom commands via tags cog`](https://github.com/dronefly-garden/dronefly/issues/154)
  (open, 2021-07-15; labels `enhancement`, `taxon`): proposes documenting a tags
  Custom Block (`[p]tagset block add`) such as `binomial` so a tag can call into
  `dronefly-core`/pyinaturalist, e.g.
  `[p]tag global add xcsp https://www.xeno-canto.org/species/{binomial:{args}}`.
  The author's comment clarifies this is a request to document a block command, not
  code in the Dronefly cog; blockers were core API access and a standalone core
  package. Both now exist, but the issue has not been implemented. If tags are
  retired, its use case needs a native answer (or an explicit decision to drop it).

No issue mentions `retrigger` or `TagScript`, and no issue records a retirement plan
for `tags` itself.

### `customcom-sortout` (2021, deleted 2026)

A deleted branch `dronefly` `customcom-sortout` was an early attempt to categorise
the custom commands in the participant guide (tip `5df0714`, 2022-10-21, deleted in
the 0.7 cutover with its SHA recorded in `dronefly-bots/docs/history/cutover-0.7.md`).
Its commits on 2021-03-28 were:

- `fe886f3` - Start sort out of Dronefly custom commands
- `c2a2d22` - Continue customcom categorize & convert to table
- `e00ae58` - Fix customcom parameter accuracy & clarity
- `23ff80f` - Fix cites/cms argument descriptions

It converted part of the flat list into CSV tables grouped as:

- Commands overview (`cchelp`)
- iNat custom commands (`faves`)
- iNat forum custom commands (`cvcleanup`, `forumtags`)
- General or Cross-disciplinary (`bhl`, `bio`, `biorxiv`, `birdcast`, `bold3`,
  `bold4`, `doaja`, `doajj`)
- Animalia (`adw`, `aesglossary`, `antwiki`, `bug`, `bugguide`, `cicada`, `cites`,
  `cms`, `crustacea`, `diptera`, `faunaeu`, `feather`, `fishbase`,
  `fishbaseglossary`)
- Chromista (`algae`)
- Fungi (`lichen`)
- Plants (`bonapkey`, `botanary`, `botdict`, `daves`)

It stopped there; the remaining tags stayed as flat per-command sections. The idea
of a table was later carried forward by `87b21b3` ("implement table idea from
customcom-sortout branch", 2026-02-08), then `6cc8c86` and `634244d` started a
website-first layout in the guide. That is useful precedent for source-first
presentation, but the current guide is still an incomplete mixture of rich website
sections and flat command dumps. Recover the branch state with
`git show 5df0714:docs/guide_for_participants.rst`.

The old classification is also a warning: broad taxonomic buckets (Animalia,
Chromista, Fungi, Plants) leave many cross-cutting sources hard to place, and some
resources are glossaries rather than taxon pages. Source identity and interaction
type should be the primary axes, with taxon group as a scope filter.

## Example source decisions (illustrative, not final)

| source | scope / use | likely interaction | notes |
|---|---|---|---|
| **WoRMS** | marine taxa, including taxa absent from iNaturalist taxonomy | rich or parameterised search plus links, with local autocomplete candidate | the example that forces source-first lookup. Try source-qualified autocomplete (e.g. `taxon:@worms`) or a source-specific command; decide what result opens in-channel vs on the web |
| **BONAP** | plants, especially North American county maps | rich native display | precedent for pulling results into the channel: `taxon bonap` and the map key image; also relates to the third-party `embedutils` stored embeds |
| **FishBase** | fish taxonomy and glossary | parameterised search or link | taxon-scoped; glossary variant should follow the glossary decision |
| **AlgaeBase** | algae names and glossary | search/link plus glossary | taxon-scoped; current guide already has species and glossary examples |
| **BugGuide** | insects and other arthropods | parameterised search or link | taxon-scoped, broad group |
| **CITES/CMS (Species+)**, conservation sources | taxon conservation status | link/search | taxon-scoped; may be useful on taxon displays for covered groups |
| **BHL, bioRxiv, DOAJ, general biology dictionaries** | cross-disciplinary literature / glossaries | simple link or search link | generally not taxon-scoped unless a taxon is used as the query; avoid cluttering every taxon |

The real inventory must be built from the production tag list; this table only shows
the kinds of decisions to record per source.

## Likely building blocks

- **Source catalogue/registry.** Data for each source: display name, base URL, scope
  rules (taxon groups or exact-taxon support), URL/search builders, interaction kind
  (rich/link), discovery points, and whether it has a local dataset or live API.
  Keep it in portable code/data so Red and future runtimes share it.
- **Contextual resource display.** A compact "resources for this taxon" surface on
  taxon/observation displays, menus or buttons, filtered to the source scopes above.
  Keep it small per display and avoid duplicating the whole catalogue on every taxon.
- **Discoverable source browse/search.** A way to see the sources and what they
  cover without memorising command names. For source-qualified autocomplete, reuse
  the taxon autocomplete pattern and special initial keywords; source-specific
  commands may be simpler for sources with richer interactions.
- **Third-party taxon data.** For sources that need autocomplete/search over names
  not in iNat, decide between a local source database/table (built and refreshed like
  `taxa.db`) and a live API. Record licensing, update cadence, size, build time and
  failure mode. A source that cannot supply this can still be a link-only resource.
  Existing autocomplete context: issue #166 (taxon slash command with autocomplete)
  predates the local `taxa.db` an autocompleter now provides, and issue #218 (virtual
  taxa for autocomplete) is adjacent work; source-qualified lookup should reuse that
  infrastructure where possible.
- **Rich interfaces where justified.** For sources like BONAP, build native formatted
  results (and possibly menus/buttons) from the source data; for others, a well-formed
  link to a search or record page is enough.
- **Freshness and link checks.** Unit tests for URL builders and scope selection,
  plus a scheduled or checklist-based smoke check that notices changed/dead links.
  At minimum, make source breakage visible in a report rather than only when someone
  mentions it in Discord.
- **Documentation generated from the catalogue.** The participant guide should list
  sources and capabilities by source, with examples, instead of maintaining a second
  hand-written tag list.


## Retirement mechanics for `tags` and `retrigger`

1. **Inventory before deleting.** Export the production tags (names, URL templates,
   descriptions, any `retrigger` chains), include the participant guide and #154's
   block idea, and classify each as: useful native replacement, link-only resource,
   obsolete/broken, or internal/iNat link.
2. **Quantify what is worth keeping.** Command stats and owner reports can help, but
   usage is known to be concentrated; absence of use is not proof a source is useless,
   and a handful of expert users may still rely on specific ones. Ask the known users
   (especially Michael) once, not through ad hoc future reports.
3. **Build replacements in coherent batches.** Start with taxon-scoped sources and
   contextual displays, then general/glossary sources; keep old tags working until
   each useful path has a replacement or an explicit decision to drop it.
4. **Remove `retrigger` with the tag chains.** Native command features/menus replace
   the command chains; verify no privileged-intent dependency remains from this
   path. If `embedutils`' remaining stored embeds (`bonapkey`/`mapkey`) move to
   first-party assets, that cog can be dropped in the same pass.
5. **Retire the cogs and docs.** Remove `tags`/`retrigger` from loaded cog lists,
   checklists and backup notes; remove `,tags`/`,cchelp` documentation; update the
   third-party cog inventory and the release notes/checklists. Keep a redirect or
   short note for users who remember old commands if practical.
6. **Verify without tags.** Test the source-qualified lookup for a taxon absent from
   iNat, contextual links for representative taxon groups, a general glossary, and a
   no-intent instance to prove no leftover `retrigger` requirement.

## Open decisions

- Which sources are rich native interfaces, which are parameterised searches, and
  which are link-only; start with a small pilot and decide as we go.
- Whether source-qualified lookup is a `taxon` query modifier (`taxon:@worms`),
  a separate `taxon` source parameter, or per-source commands; how it composes with
  existing special initial keywords and command aliases.
- Which sources need local datasets/tables (WoRMS and similar) and how they are
  imported, stored, refreshed and licensed; which can use live APIs; how to handle
  source outages or stale local data.
- How taxon scopes are defined (taxon groups, parent clades, source-specific rules,
  region?) and how they behave for ambiguous taxa, hybrids and higher ranks.
- How glossaries are surfaced: attached to a taxon, a general glossary command, a
  source page, or several of these.
- How the source catalogue is represented (Python constants, TOML/JSON, database
  table) and how Red/pure d.py exposes it without duplicating definitions.
- What happens to #154's `binomial` custom-block use case, old tag names/aliases,
  participant-authored tags (if any), and the long tail of one-off links.
- Whether automated link checks run in tests, a scheduled job, or a release
  checklist, and where broken-source reports are recorded.

## Relationship to other plans

- `dronefly-bots/docs/third-party-cogs.md` is the parent shedding plan: `tags` is
  inline/last, and `retrigger` retires with it. This note fills in the detailed
  replacement design.
- `docs/inatcog-split.md` and `docs/red-dpy-cogs.md` should keep third-party resource
  handling in shared layers, not inside Red-only cog plumbing or TagScript.
- `docs/upstream-first.md` is the standing work-with-upstreams-first principle; its
  Wikidata/Wikimedia direction extends this note's source-first catalogue to an editable
  hub of third-party links, and its `taxa.db` synonym gap-filling covers the
  third-party-taxon data question above.
- The 0.8 Track B direction (app commands with explicit parameters, autocomplete and
  actionable errors) is aligned with this design; this plan is not scheduled as part
  of 0.7.x or 0.8.x.
- The participant guide (`dronefly-doc`) and the `cogs.toml`/`intents.toml` checklists
  need updating when the cogs are retired.

## Done when

- Useful resources from the tag inventory are available through native, discoverable
  surfaces: contextual links/controls on taxon/observation displays, source browse or
  source-qualified search, and a documented source catalogue.
- Third-party taxa absent from iNaturalist's taxonomy can be reached through at least
  one source-qualified path (with a documented fallback where a source has no local
  search data).
- Each source's interaction is documented and tested; link/URL tests and some
  freshness check exist; the participant guide is source-oriented rather than a flat
  tag list.
- `tags` and `retrigger` are removed from the loaded cogs, their docs/checklists and
  the third-party inventory; no TagScript/privileged-intent dependency remains from
  this path.
