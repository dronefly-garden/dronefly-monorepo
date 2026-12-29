# Work with upstreams first: improve upstream before building custom

Status: standing planning principle, recorded 2026-12-29. Not scheduled work by
itself - it applies whenever a need turns up. The long-term directions it holds
(Wikidata/Wikimedia as discoverable sources, and where the `taxa.db`
gap-filling would go) are beyond 0.8. Related: `docs/tags-retirement.md`
(source-first third-party resources), the *Miner refresh as a systemd timer*
item in `docs/backlog.md` (`taxa.db` freshness), and
`dronefly-miner/README.md` (what the autocomplete database is built from).

## The principle

**Avoid reinvention, and strive to work with upstreams wherever possible - to
improve them - before building something custom for the Dronefly Project.** When
a need turns up, first ask whether an upstream project (a library we depend on,
the platform itself, the data source) can meet it, and work with that upstream
to get it there. Keep custom Dronefly code for gaps the upstream will not fill,
or as an interim until it does; when the upstream delivers, drop the custom
workaround rather than keeping both.

## Where this has worked

- **pyinaturalist and pyinaturalist-convert** (Jordan Cook). One long-running
  working relationship where the upstream-first approach has worked well:
  numerous ideas for improvements have flowed back as feature requests and been
  implemented upstream in pyinaturalist and pyinaturalist-convert. The same
  habit shows in our own code: `dronefly-miner`'s `taxon_autocomplete` keeps
  signature checks on the upstream autocompleter's parameters, marked as a
  reminder to drop them once the parameters are accepted upstream.
- **iNaturalist itself.** On occasion we have made feature requests and bug
  reports back to iNaturalist and those have been implemented by them, doing
  away with the need for us to build custom solutions.

## Where upstream is not an exact fit: the data-source mismatches

Our upstream data sources are not an exact fit for us, and the concrete case is
the bulk names data that the taxon autocompletion database (`taxa.db`, built by
`dronefly-miner`) relies on:

- **The iNaturalist DWC-A exports do not carry synonymies.** The taxonomy
  Darwin Core Archive (`inaturalist-taxonomy.dwca.zip`, the download
  `DWCA_TAXA_URL` in pyinaturalist-convert) is a list of active taxa without
  synonyms, because iNaturalist deliberately diverges from other sources (GBIF,
  the primary target of those archives). Names the iNaturalist user community
  knows as synonyms are therefore missing from our autocompletion data.
  - The feature request [*Download taxonomy with synonyms*](https://forum.inaturalist.org/t/download-taxonomy-with-synonyms/38699)
    has been on the books for a while (read 2026-12-29). Opened by
    `aspidoscelis` on 2023-01-17 in Feature Requests, it asks for the DWC-A
    taxonomy download - or an additional download leaving the current one
    unchanged - to correspond to an `active=any` rather than `active=true` query
    and include the `synonym_id` field, so the full iNaturalist taxonomy
    including synonymies is available.
  - The thread was still active in 2026: `darekk` (2026-04-28) noted that the
    exports lack scientific-name synonyms and also do not say which vernacular
    name is the main one; `einsum` (2026-05-06) submitted an upstream fix for
    the vernacular-name ordering (inaturalist/inaturalist#4895) and outlined an
    export approach for synonyms: export a junior synonym as a taxon linked to
    its accepted name via `acceptedNameUsageID`, with `taxonomicStatus` set to
    `synonym` (using `is_valid` to find them), rather than as an active name
    only.
  - Related open requests listed with the thread: *Include alternate names, or
    IDs of merged inactive taxa, to taxa data in open data taxa.csv*, and
    *iNaturalist Taxonomy DarwinCore Archive does not contain tribes, subgenera,
    etc*.
- **Open datasets are not a drop-in replacement.** pyinaturalist-convert can
  also use iNaturalist's open datasets, so they could be incorporated into
  `dronefly-miner` and our taxon autocompletion database - but the open
  datasets are deficient in other areas, so they are not a drop-in replacement
  for the DWC-A archives.
- **The ideal is upstream; the interim is ours.** Ideally iNaturalist would
  directly provide what we (and apparently others - see the related topics)
  need for autocompletion of taxa to fully work using the names known to the
  iNaturalist user community. In the interim we may need to build out features
  to fill those gaps ourselves.

### Interim gap-filling for `taxa.db`

Two shapes to consider, from broadest to narrowest:

1. **Automatic bulk backfill.** Backfill `taxa.db` with the missing records
   (synonyms and other inactive names absent from the DWC-A archive)
   automatically, in bulk, using targeted iNaturalist API requests that do not
   exhaust our quota - only what is missing, not a full API re-download.
2. **On-demand discrepancy check.** Even more narrowly, certain commands (for
   example showing an individual full taxon record) could trigger a discrepancy
   check that finds the missing miner data for that taxon and updates the DB
   directly.

Either way this is a workaround for an upstream gap: it should be isolated,
marked with the upstream reference, and removed when iNaturalist ships the
synonymies.

## Wikidata and Wikimedia as long-term sources

Two other projects worth looking at for some of the ideas on our longer-term
plans:

- **Finding third-party sources.** Wikidata and Wikimedia sources could help
  users discover other third-party sources of information about the taxa they
  access through bot commands, as well as find taxa that are not yet in the
  iNaturalist taxonomy. This extends the source-first direction of
  `docs/tags-retirement.md` to a source that is itself an editable hub of
  identifiers and links.
- **We can improve them too.** Because those sources are editable by us, we can
  help improve them when we find they are missing links, or have incorrect
  links, to third-party sources of information about a taxon - an upstream
  contribution in the literal sense.
- **Expect mismatches.** We anticipate needing to deal with mismatches between
  those third-party sources and our needs as we go (the same kind of mismatch as
  the DWC-A synonymy gap), and handle them as they are found.

## How to apply it

- **Check upstream before building.** Look for an existing capability, open
  issue or newer release first; if the capability is missing and looks general,
  file a feature request or bug report (with concrete inputs and the output we
  want) and record the link here or in the relevant issue.
- **Prefer upstream over a workaround.** A fix we contribute upstream is better
  than a local override if it is realistic; where a local patch is unavoidable,
  follow the Red fork's rule of referencing the upstream issue/PR so the patch
  can be dropped when upstream delivers.
- **Do not let an upstream wait block real needs.** Build the gap-filler when
  the need is real, but keep it separable, tested and ready to retire - the
  goal is to stop reinventing, not to stop shipping while waiting.

## Open decisions

- Whether the `taxa.db` synonym gap-filler belongs in `dronefly-miner` (a build
  step on the existing atomic build/`replace()` path) or in the bot as an
  on-demand update; and what counts as a missing record.
- The quota budget and cadence for a bulk backfill, which is adjacent to the
  *Miner refresh as a systemd timer* item in `docs/backlog.md`.
- When to revisit the forum feature request and its related topics; when
  iNaturalist ships synonymies, delete the gap-filler.
- Which Wikidata/Wikimedia properties to use and whether they are a link-only
  source or a local dataset for source-qualified autocomplete (see the open
  decisions in `docs/tags-retirement.md`).
- Where upstream requests are tracked: stateful ones belong in the upstream's
  issue tracker; this doc should only name them.
