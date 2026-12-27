# Backlog: small parked items

Status: living list (started 2026-12-23) for items too small to warrant their own
doc. Bigger efforts get their own file in this directory. Implemented items move to
`## Done` at the end so their reasoning survives.

## Parked

### Point the host checkouts' origins at `dronefly-garden`

**Recorded 2026-12-27.** The monorepo and the Red fork moved to `dronefly-garden` (see
Done). The dev workspace's remotes are updated; production and the standby still say
`synrg/...`, which redirects but is not canonical, and the checkouts are `redbot`-owned on
both hosts (no passwordless sudo from `synrg`). Do both hosts in one go - `check_standby`
compares origin strings between them:

```
sudo -u redbot git -C /home/redbot/dronefly-monorepo remote set-url origin https://github.com/dronefly-garden/dronefly-monorepo.git
sudo -u redbot git -C /home/redbot/Red-DiscordBot remote set-url origin https://github.com/dronefly-garden/Red-DiscordBot.git
```

### Restore `inatcog`'s Red Downloader install (planned for Red 3.6)

**Recorded 2026-12-27.** The README/INSTALL now say the cog cannot be installed with
`[p]cog install` and point at the frozen `legacy-0.6` branch for a working install (see
Done). The plan we publish is "back with Red 3.6". Two things have to be true, and
neither is the pre-release dependencies we used to assume:

1. **The 0.7 libraries are published.** `inatcog/info.json` pins
   `dronefly-discord==0.7.0.dev1` and `dronefly-miner>=0.7.0.dev1`
   (`dronefly-core==0.7.0.dev1` follows from the discord requirement). Publishing the
   matched set is wanted independently of Downloader - the discord.py work needs it
   too - and it is only a `uv publish` per repo once the metadata gaps in the previous
   answer are closed (project URLs, miner LICENSE, `update_dev_deps.py` writing git URLs).
2. **Red's `filelock` pin agrees with ours.** Upstream Red 3.5.25+ pins
   `filelock==3.16.1` and our floor is `>=4.3.2,<5`, so
   `Red-DiscordBot>=3.5.26,<4` in `info.json` cannot resolve against PyPI even once (1)
   is true (`ResolutionImpossible`, verified 2026-12-27). Red 3.6 carries the uplifted
   pins (aiohttp 3.14.5, filelock 4.5.1 - upstream #6736, already in our fork), which is
   why 3.6 is the plan.

Decisions to make when it is un-parked: whether `Red-DiscordBot` stays in `info.json`
at all (it makes pip install a second, upstream copy of Red into `Downloader/lib` -
inert, because the lib dir is `sys.path.append`-ed - and it is the requirement that
creates the conflict; `min_bot_version` already states the floor), and whether the exact
`==0.7.0.devN` pins between our packages become ranges once third parties install them.

Un-parking also means **reverting the Red-Index entry**: a PR to
`Cog-Creators/Red-Index` taking the `@legacy-0.6` suffix off `repositories.yaml` line 39, so
the Index offers the default branch again (done 2026-12-27 as #204 in the other direction).

### Repo root `info.json`: what the Index shows for Dronefly is stale

**Recorded 2026-12-27, not now** - noted while improving the Cog Index listing (Done).

`dronefly/info.json` at the repo root is the repo-level metadata the Index shows as the
repo's name/short/description; the per-cog entries come from `inatcog/info.json` and
`ebirdcog/info.json`. Both branches still carry:

```json
{"author": ["SyntheticBee"], "install_msg": "Thank you for installing Dronefly by SyntheticBee",
 "name": "Dronefly", "short": "Red V3 Cogs for naturalists by SyntheticBee",
 "description": "Red V3 Cogs for naturalists by SyntheticBee"}
```

It credits a person instead of the project, and "Red V3 Cogs" will read oddly as the cogs
move toward a plain discord.py bot. Reword when we next touch the listing: name the project
and what the two cogs do (iNaturalist, eBird). It is inert for installs - no `requirements`
or version fields - so this is cosmetic.

### Backup cogs: what already shipped, and what a fork patch would still add

**Recorded 2026-12-23.** Verified against upstream GitHub and against our fork.

**The memory checks out, with a twist.** No PR is titled "backup cogs". The capability is
`redbot-setup restore` - **#6709**, merged **2026-05-13** into **3.5.25**, closing #2947
("[Backup/Downloader] Option to auto-reinstall cogs from backup"), which had carried the
**3.6.0** milestone until 2026-03-29. It is already in our fork (base tag 3.5.26) as
`a234fc1e`, alongside #6755 (repo list in the backup) and #6864 (docs on what a backup
contains). So we are not waiting on 3.6 for this: it shipped two minor releases ago, and
production's PyPI 3.5.26 has it today as well.

**What it does** (`create_backup` + `restore_instance`):

- the tarball holds instance data plus `cogs/RepoManager/repos.json` - `{url, name,
  branch}` per repo - and deliberately **excludes** `CogManager/cogs/`,
  `RepoManager/repos/`, `Downloader/lib/`, `Audio/logs/`, `Lavalink.jar` and
  `__pycache__` (the comment in `create_backup` states the reason: those "can be
  reinstalled using the restore command");
- `redbot-setup restore` re-adds the repos and **reinstalls the cogs**
  (`--skip-downloader-restore` opts out; `--no-prompt` makes it scriptable).

**What it does not do** - the real opening for a fork patch:

1. **No pinned revisions.** `repos.json` records the branch, not the installed commit, so
   a restore takes whatever that branch points at now. A restore can therefore silently
   change cog code, or fail when the branch was renamed.
2. **No cog code in the tarball.** A repo that is deleted, or a private repo we lose
   access to, cannot be restored at all - #6864 documents this as a known limitation, and
   it is precisely the scenario a backup exists for.

**Why it matters to us now** (found while auditing the standby; see `dronefly-bots/docs/hosts.md`): our
failover untars the tarball with `bin/restore_redbot`, which restores *data only* - the
cog code is absent by design. The standby happens to have cogs from 2026-05, so a
failover today would come up on that stale code and nothing would say so.

**Investigate, in this order:**

1. Move the failover runbook onto `redbot-setup restore --no-prompt` instead of the
   untar path, and measure it: what it pulls, how per-repo failures surface, and what it
   does when a repo has vanished. This needs no fork patch and unblocks nothing else.
2. If (1) shows revision drift actually hurting, record **pinned revisions** at backup
   time and honour them at restore - small, well-scoped, and carryable ahead of upstream
   precisely because we will be running the fork.
3. Only then weigh embedding the cog code itself in the tarball. Self-contained backups
   that survive a deleted repo, at the cost of size, licensing questions, and staleness.

**Blocker for (2) and (3), not (1):** the production bots do not run the fork yet - the
venv resolves Red 3.5.26 from PyPI and `/home/redbot/Red-DiscordBot` sits on
`3.5.8-fixes` (verified in `dronefly-bots/docs/hosts.md`). A backup format extended only in the fork would be
a trap while production is on stock Red: a restore into stock Red would ignore or reject
the extra data. Item (1) works on stock Red and should be done regardless.

### Standby: automate the decay (nightly refresh, weekly check_standby) and drill it

**Recorded 2026-12-23 with the standby item; the align pass is done (see Done) but the
automation is not.** The standby is aligned at the 0.7 set and `check_standby` passes all 49
checks (`dronefly-bots/docs/hosts.md`), but it is still refreshed by hand, so "ready" decays the moment production
is redeployed.

**What remains.** (1) The nightly refresh on the standby: the tool now exists - `dronefly`'s
`setup.sh sync --from redbot@bgpc` (2026-12-27, see Done) replaces the hand-run `git fetch` +
`git checkout <primary sha>` + `uv sync --locked`; what is left is putting it in cron on the
standby (safe - it runs nothing). (2) `bin/check_standby` on a schedule, weekly and in
the release pass, so a gap is reported before it is needed; the checker exits non-zero, so it
can gate a release. (3) The failover drill (`checklists/failover.toml`): stop one bot on the
primary, start it on the standby, check a command, then reverse - a standby that has never run
a bot is a plan, not a capability. (4) Housekeeping from `dronefly-bots/docs/history/cutover-0.7.md` §8: delete
`~/bin/backup_redbot.old` and `~/bin/dronefly-miner-old.sh`, and `~/bin/backup_redbot.pre-symlink`
after one clean night.

### Dumbo and Polistes third-party cogs: smoke test on the fork

**Recorded 2026-12-27.** Both were restarted on 0.7 last and their cogs updated to the
2026-12-27 repo commits (`dronefly-bots` README), and all their cogs load - but their *own*
cog sets (Dumbo: 29 packages; Polistes: 18) were never exercised by `cogs.toml`, which covers
Dronefly's and SeedWasp's set. They are best-effort for 0.7 and nobody has reported anything;
if one of their cogs misbehaves on the fork (aiohttp 3.14 / Red 3.5.26 fork) the decision tree
in `dronefly-bots/docs/third-party-cogs.md` applies, same as for Dronefly's.

### Alert when Apis loses a privileged intent

**Recorded 2026-12-23.**

**Why.** `inatcog/intents.py` logs one warning per missing optional privileged intent at
startup, but nothing watches it. Apis is the instance the release checklists use for the
*enabled* half (`dronefly-bots/checklists/intents.toml`, section 3), and it keeps `Guild
Members` / `Message Content` only because it stays a small bot. Reaching 10,000 users,
which triggers Discord's privileged-intent review (irreversible once triggered), or being
removed and re-invited to a server, takes them away silently - and today the first signal is a checklist pre-flight,
i.e. during a release instead of before one.

**What.** A daily check that pages on any `privileged intent` line from the Apis journal:

```
journalctl -u red@Apis --since '-1 day' | grep 'privileged intent'
```

Put it where the other instance health checks live, and give any future load-bearing
instance the same treatment.

**Then.** Cite the alert from `intents.toml` pre-flight step 2 instead of leaving the
tester to grep by hand.

### Merge SeedWasp onto Dronefly

**Recorded 2026-12-25 (corrected the same day). Deferred until well after 0.7, and not
urgent.** Not opposed, but it needs a **verified** bot first, in Discord's sense: bot
verification, which requires a team-maintained bot and is what lets a bot be on more than
100 servers. None of our bots is verified. It has nothing to do with privileged-intents
approval, which is a separate gate triggered at 10,000 users (see `.clinerules`); Dronefly
already went through that one.

**Why it is not urgent (operator's policy, 2026-12-25).** When someone asks to add Dronefly
to their server, the default is permission to invite SeedWasp only, and only for a server
that is small (checked against the per-server stats logged to a mods-only channel in the
Dronefly support server). That, plus gradual attrition of servers from Dronefly, keeps both
the individual and the combined server counts low enough that a merge has not been pressing.

My arithmetic, not the operator's reasoning: Dronefly's 71 servers plus SeedWasp's 54 is
125 if none overlap, over 100, and about 13,800 members before any overlap. So absorbing
SeedWasp would push the receiving bot past 100 servers, which is where verification
matters, and past 10,000 users. Check that against Discord's rules before planning on it.

Until then SeedWasp keeps running the same cogs as Dronefly from the same repos, and is in
scope for the 0.7 cutover like Dronefly is. Note that SeedWasp is where new servers land, so
it is the bot whose user count is allowed to move; watching it against 10,000 is the
operator's call, made by hand.

Its old stated purpose, "test instance for the Red 3.5 / discord.py 2.0 migration", is
history: it has end users now.

### Help and user documentation: standards, and how much is "just enough"

**Recorded 2026-12-24. Deferred, low priority - a direction, not a plan.** Nothing here is
scheduled; it records the reasoning so the next person to ask "should we write more help?"
starts from the conclusion instead of rediscovering it.

**What exists today, and what it does not cover.** The truncation guardrail
(`dronefly/scripts/check_help_limits.py`, its `help_limits_baseline.txt`, the pre-commit
hook and `inatcog/tests/test_help_limits.py`) stops help generated from docstrings from
silently exceeding Red's embed limits, so over-long help cannot creep into the code
unnoticed. It says nothing about *how much* help a command should carry or what belongs in
help at all. That larger question is this item.

**Why not the usual answer.** Some cog authors keep a full documentation site (GitHub pages,
readthedocs) with sections that each command's help links to. Their work is admirable, but
it is not the direction here, for three reasons:

1. **Help is losing value as app commands grow.** Command help is message-command shaped
   by history. App (slash) commands are meant to be self-explanatory - parameters,
   descriptions and autocomplete are the documentation - so they need far less reference
   text. Better help can even work against us: a user who reads the help pages is steered
   to the message-based commands and never discovers how much easier the app commands are.
   We are **not** proposing to mention both in the help; the point is that every increment
   of slash-command adoption lowers the return on elaborate help docstrings.
2. **The worthier goal is self-explanatory commands.** Put the effort into names,
   parameter descriptions, defaults, autocomplete and error messages that say what to do
   next, so that discovery happens by using the bot rather than by reading about it.
3. **People do not read.** Even readers in a hurry for one answer will ask someone else if
   the first page they open does not give it. Observed over time: members rarely open
   command help, and almost never a subcommand page; most type `,help` once and never
   again. Help designed for thorough readers serves very few people.

**Standing guidance until this is picked up.**

- Keep help to the barest that a user needs; if a command needs a long explanation, first
  ask whether the command (its name, parameters, output or errors) should change instead.
- Prefer improving the command's own self-description (app command parameter
  descriptions, autocomplete, actionable error text) over adding docstring text.
- Do not build a documentation site, or link command help out to one, on the strength of
  this item. Staying under the limits is the guardrail's job; "just enough" is a design
  judgement.

**When this is revisited.** The project is mature enough to need real user documentation,
and the intent is to fill that gap eventually - just not yet. The open questions then are:
a short standard for what a help docstring must contain (one summary line, the arguments
that are not obvious, at most one example); where task-oriented, "how do I..." material
lives for the users who do want it; and whether the app-command parameter descriptions are
audited for the same "just enough" standard as the docstrings.

### Reaction-button presses do not show up in commandstats (`react …` rows)

**Recorded 2026-12-27**, from `cogs.toml` step `stats.action` (the eighth step) walked on Apis.

**What was seen.** `a.taxon <taxon>` -> press a taxonomy/self/user/home/place reaction button ->
`a.cmd session` shows no `react …` row. Pressing the same button on Dronefly does not move its
counter either, so this is **not a regression of the 0.7 fork/Red rebase** and it did not block
the cutover. Dronefly's `CommandStats` data shows the wiring worked historically (`globaldata`:
`react self` 153,540, `react home` 9,644, `react place` 3,546, `react user` 3,045,
`react taxonomy` 2,605, plus per-guild and `automated` copies), while Apis has none at all -
so something stopped it working after those counts were written.

**Where it lives.**
- `inatcog/listeners.py` `handle_member_reaction()` dispatches `commandstats_action` with a
  `PartialContext` whose `command` is `react taxonomy` / `react self` / `react user` /
  `react home` / `react place`, after the matching `maybe_update_*` call succeeds.
- Flare-Cogs' `commandstats` listens with `on_commandstats_action(self, ctx)` and calls
  `record(str(ctx.command), ctx.guild)`, which also adds to `cache["session"]` and
  `self.session` - what `a.cmd session` prints.
- Before any of that, `maybe_get_reaction()` drops the payload unless the emoji is in
  `KNOWN_REACTION_EMOJIS`, the reactor resolves to a non-bot, non-spammy guild member, and the
  message is still in `bot.cached_messages`; `on_raw_reaction_add` / `on_raw_reaction_remove`
  then call `handle_member_reaction` only `if message`, and that returns early if the message
  has no embeds/reactions or the bot's own reaction is missing.

**Suspects, in order.** (1) the cached-message requirement - a menu evicted from Red's
`max_messages` window is silently ignored; (2) the `reaction.me` / embed guard; (3) an exception
inside `maybe_update_*`, which would log `Exception handling <add|remove> <emoji> reaction …`
(none in Apis's `latest.log` on 12-27); (4) the `PartialContext.command` string reaching
`record()` differently than when the historical counts were made; (5) cheapest to rule out
first - the checklist pressing an emoji that `REACTION_EMOJI` (`inatcog/embeds/inat.py`) does
not map for that embed type, so nothing is dispatched at all.

**Why it matters.** Those rows are the only per-button usage data, and `dronefly-bots/docs/third-party-cogs.md`'s
decision tree leans on `commandstats` to "quantify usage before deciding". `cogs.toml`'s
`stats.action` step also guards the inatcog -> commandstats event bridge, so it fails on both
Apis and Dronefly until this is fixed.

**What to do.** Reproduce with `_log_ignored_reactions = True` (inatcog's debug switch for
dropped reactions) and a menu press; then either fix the drop path in `inatcog` with a test in
`inatcog/tests/`, or narrow the checklist step to what is actually provable.

### Our own stats module instead of relying on commandstats

**Recorded 2026-12-27**, prompted by the `react …` failure above. Direction, not a plan: nothing
here is scheduled for 0.7.

**Why.** `commandstats` (Flare-Cogs) is a thin event bridge: our cog calls
`bot.dispatch("commandstats_action", ctx)` from three listener sites and five reaction branches
(`inatcog/listeners.py`), and the cog's `on_commandstats_action` calls
`record(str(ctx.command), ctx.guild)`. That buys a **name and a count**, per guild and global,
plus a session cache - nothing else. Two consequences:

1. **It is fragile where it is thinnest.** The recording path has several silent drop points
   (emoji mapping, `bot.cached_messages`, `reaction.me`, the embed guard - see the entry above),
   so an event that is dispatched can vanish without a log line. Nothing asserts that a counter
   moved, so the breakage went unnoticed for a long time.
2. **It is coarse where we would want detail.** There is no room for what Dronefly actually
   wants to know: which Dronefly actions are used (commands, reaction-menu actions, lookups,
   autocomplete), how often, how well (cache hits, iNat call outcomes, latency), and whether the
   recorder is alive at all.

**And we do not use it.** The counts are collected constantly and read rarely - only when a
usage question or a release checklist forces it. That is how the `react` rows broke on Dronefly
without anyone noticing. It is worth keeping for what it is good at - counting third-party
command usage - but it should stop being the only place our own numbers live.

**What to build (tentative).** A small stats surface we own:
- **recording** of Dronefly actions from one place in the cog, cheap enough to call on hot
  paths; ideally a helper that also works from a `PartialContext` (which is what the reaction
  and listener paths have);
- **reading**: an owner-only command (and maybe `dronefly-cli`) that answers "what has been
  used since <time>", so the numbers are actually looked at;
- **a liveness self-check**: a line in the status/health output that shows the counters moved,
  so a silent breakage is visible next time - the lesson from this one.

**Decisions to make when it is picked up:**
- **Where it lives / stores.** `dronefly-core` owns it if it is portable (`dronefly-bots` and any
  non-Red port can use it); the store is either a new table in the workspace DB (schema v6, and
  it rides in Red's backup with the rest of the instance data) or a separate `stats.db` per
  instance (no schema coupling, but outside the workspace DB's lifecycle and backup story).
  Schema v5 is deployed by 0.7, so a v6 bump is a real cost and belongs after the cutover.
- **What is counted.** Counters only, no per-user rows (keeps it clear of Red's
  `red_delete_data_for_user` obligations); whether to keep timestamps for time-windowed
  queries, and if so the retention.
- **Cost.** The recorder must not add an await-heavy call to message listeners; a counter
  increment with a batched flush is the shape to aim for.
- **Relationship to `commandstats`.** It stays installed for third-party command usage counts;
  whether the `inatcog` -> `commandstats` bridge stays for its command counts or is dropped in
  favour of our own counters is an open question - the reaction branches that today only feed
  it are the first candidates to move.

**Where it points.** `dronefly-bots/docs/third-party-cogs.md`'s inventory already has `commandstats` as
**inline - collect our own command stats**; this item is that work made concrete. Note also that
`dronefly-bots/docs/third-party-cogs.md` leans on `commandstats` to "quantify usage before deciding" which cogs to
shed - our own stats module would make that argument cheaper and more reliable.

### Non-Discord permission enforcement and the known-in default switch

**Recorded 2026-12-26.** `dronefly/core/permissions.py` maps the three `manage_*` capabilities
to their role settings and grant policy, and provides `membership_role_holder()` /
`membership_known_in()` for ports without Discord. Nothing calls the resolvers yet:
`dronefly-cli` has no place/project alias-write commands, and Bombus is still on the
pre-workspace API.

**When the CLI gains writable aliases:** wire `check_capability()` with the membership resolvers,
and decide how a manager role is granted in a non-Discord workspace (today the only shape is a
`scope_memberships` row with `role = "manager"`; there is no command to grant or revoke membership
roles). Discord admin/mod-gated commands stay port-level; there is no plan for a cross-port model
of those yet.

**Optional: an explicit "trust known_in" setting.** The switch is currently implicit - leaving
`manage_places_role` / `manage_projects_role` unset is how a server trusts users known in the
server. It is deliberate and documented in the `inat set` help; reconsider only if the implicit
form proves confusing in a checklist or support context.

### Natural-language query parsing: the lark sketch and the slash-command direction

**Recorded 2026-12-27**, when closing out the `lark-parser` branch.

**What existed.** The branch (`dronefly-core`, tip `8263f55`, 2023-12-17) had exactly one commit
of its own, `6e01ca6` (2023-02-25) - "Initial version of lark-parser grammar" - adding a 36-line
`dronefly/core/parsers/natural.lark` sketch (reproduced below) and the `lark` dependency. Nothing
imported it; the branch's other two commits were already on `main`. The branch was deleted with
the other superseded ones (SHA in `dronefly-bots/docs/history/cutover-0.7.md`), and the sketch is copied here so it is not
lost to git GC.

**The complaint.** The free-text query grammar is hand-rolled and brittle:
`dronefly-core/dronefly/core/parsers/natural.py` (~224 lines), `unixlike.py` (~176) and
`url.py` (~81) - macros, option keywords, taxon selectors, quoted phrases. The idea was to move
to a real grammar (`lark`) instead of ad-hoc scanning.

**The direction actually taken.** Better slash commands - explicit parameters, autocomplete and
descriptions - so there is less free text to parse in the first place. That is where the effort
went, which is why this stays parked.

**When to revisit.** Only if slash-command coverage stalls while free text is still the main
input surface. Then choose between a `lark` grammar (a dependency, error messages, performance,
learning curve) and a tokenizer rework of `natural.py` + `unixlike.py`. Not a priority.

```lark
%import common.INT
%import common.LETTER
%import unicode.WS

OPTION_KEYWORD: /by|id-by|not-by|except-by|from|in-prj|on|since|until|added-on|added-since|added-until|opt|rank|with|per/i
MACRO: /rg|nid|oldest|newest|reverse|my|home|faves|spp|species|unseen/i
GROUP: /unknown|waspsonly|mothsonly|herps|lichenish|nonflowering|nonvascular|inverts|seaslugs|allfish/i
KEYWORDS: OPTION_KEYWORD | MACRO | GROUP
UNQUOTED_WORD: /\w+/ui
FOUR_LETTER_CODE: LETTER ~ 4

start: macros (WS taxon_selector_list)? (WS options)? | options | taxon_selector_list (WS options)*

macros: MACRO (WS MACRO)*

options: option (WS option)*

option: MACRO | GROUP | (OPTION_KEYWORD WS option_words)

taxon_selector_list: taxon_selector ("," taxon_selector)*

taxon_selector: id | GROUP | (taxon_words (WS in_selector)?)

taxon_words: FOUR_LETTER_CODE | option_words

option_words: phrase_or_word (WS phrase_or_word)*

phrase_or_word: phrase | UNQUOTED_WORD

id: INT

in_selector: "in" WS taxon_words

phrase: "\"" words? "\""

words: UNQUOTED_WORD (WS UNQUOTED_WORD)*
```

## Done

### Docs moved to the repos they describe

**Done 2026-12-27.** The monorepo's `docs/tasks/` was a junk drawer - ops, a deployment
record, an ops policy, design notes, planning, release comms - and the checklists and code
docstrings already cited it from other repos. Now:

- `dronefly-bots/docs/`: `hosts.md`, `third-party-cogs.md`, `history/cutover-0.7.md`,
  `releases/0.7.md` - read with `check_standby` and the checklists that point at them.
- `dronefly-core/docs/`: `core-writable-workspace.md`, `workspace-toml-schema.md` - beside
  `query-notes.md`; the three docstrings that cited the schema note now say
  `docs/workspace-toml-schema.md`, in the same repo.
- `dronefly-monorepo/docs/backlog.md` stays (cross-repo planning has no other owner).
- Unchanged: `.clinerules` (workspace-level), `dronefly`'s README/INSTALL/CONTRIBUTING,
  the checklists, and `dronefly-bots/reports/` (history - quotes left alone).
- Pointers updated in the same round: `checklists/failover.toml` (3),
  `checklists/cogs.toml` (4), `dronefly-bots/README.md`, the three `dronefly-core`
  docstrings, `dronefly/CONTRIBUTING.md`, `.clinerules` and this repo's README. Bare
  `backlog.md` / `hosts.md` / etc. in the moved docs became repo-qualified
  (`dronefly-monorepo/docs/backlog.md`, `dronefly-bots/docs/hosts.md`) rather than staying
  ambiguous, and the stale `synrg/Red-DiscordBot` in `third-party-cogs.md` went with them.
- Still separate: the wiki's Server owner guide into `dronefly-doc` (its `TODO: migrate`
  stub), so the public docs stop being split between the wiki and Read the Docs.

### `dronefly-monorepo` and the Red fork moved to `dronefly-garden`

**Done 2026-12-27.** Both were transferred from `synrg` (`gh api -X POST
repos/synrg/<repo>/transfer -f new_owner=dronefly-garden`): the monorepo is what production
runs from and what `setup.sh` clones, and the fork is part of the bot's dependency chain
(its aiohttp/filelock/Python pins), so neither is a developer-only artefact. The fork kept
its parent (`Cog-Creators/Red-DiscordBot`) and its `dronefly/3.5` default branch, and
Dependabot alerts stayed on. The old `synrg/...` URLs redirect, and those names are retired
so nobody can reclaim them.

Updated in the same round: `dronefly` `993b2bd` (`setup.sh` `MONOREPO_SLUG` / `FORK_SLUG`
defaults and comment, `.github/workflows/tests.yml`, `CONTRIBUTING.md`);
`dronefly-monorepo` (`.clinerules` - the "personal workspace" bullet, the release-rule
clause about moving the material under the project, the fork slug -
`.github/workflows/deps.yml`, the setup.sh Done entry's slug, and a new `README.md`: the
repo had none); `dronefly-doc` `5a4df2e` (`.github/workflows/docs.yml`); `Red-DiscordBot`
`c396ac1b` (`_fork_info.py`: `FORK_REPO`, which `,info` prints, and the docstring;
`tests/core/test_fork_info.py` 11 passed).

**Still to do, and it needs the `redbot` account** (no passwordless sudo from `synrg`; the
host checkouts are `redbot`-owned on both hosts): point the origin URLs at the new
repositories on `bgpc` **and** on the standby. `check_standby` compares origin strings
between the hosts, so do both in one go:

```
sudo -u redbot git -C /home/redbot/dronefly-monorepo remote set-url origin https://github.com/dronefly-garden/dronefly-monorepo.git
sudo -u redbot git -C /home/redbot/Red-DiscordBot remote set-url origin https://github.com/dronefly-garden/Red-DiscordBot.git
```

Until then both hosts still say `synrg/...` (which redirects) and `check_standby` passes
because both are equally outdated. The dev workspace's remotes are updated.

### `dronefly/setup.sh`: init/update/status/sync instead of a one-shot generator

**Done 2026-12-27.** The old script only built a monorepo from nothing, and its generated
root had gone stale (its `pyproject.toml` still pointed `pyinaturalist` at `main`, had a
`starlette` override and no Red-fork source) - so running it in a real workspace would have
written over tracked files. It is now a small subcommand script that treats the
`dronefly-monorepo` checkout as the authority and clones it instead of generating it:

- `init` (default) - clone `dronefly-garden/dronefly-monorepo` and whichever siblings are missing
  (`dronefly-{core,discord,cli,miner,doc,bots}`, `Red-DiscordBot` from the fork branch
  `dronefly/3.5`), then `uv sync --locked`, `pre-commit install` and per-checkout VS Code
  settings (only where none exist, and never a file git tracks - `dronefly-miner` tracks
  its own). `--monorepo DIR` adopts an existing monorepo (the developer's) as is;
  `--no-hooks`, `--no-vscode`, `--dry-run` for the rest.
- `update` - fast-forward every checkout in the workspace (`@{upstream}`, else
  `origin/<branch>`), skipping dirty, detached or upstream-less ones, then re-sync the
  venv; exits 1 if a repo is missing or will not fast-forward.
- `status` - read-only: per-checkout branch/HEAD/dirty, plus venv Python and the
  `Red-DiscordBot`/`aiohttp`/`filelock`/`discord.py`/`dronefly-*` versions - the same six
  packages `bin/check_standby` compares.
- `sync --from USER@HOST [--from-dir /home/redbot]` - read each checkout's branch and HEAD
  on that host over ssh, clone or reset the local one to the same commit, then
  `uv sync --locked`. This is `dronefly-bots/docs/hosts.md`'s "Making the standby ready" steps 1-2, so
  "nightly refresh on the standby" (Parked) now has its tool; it refuses a commit that
  exists only on the source host (the standby can only mirror what is pushed) and leaves
  units, `red.env`, instance data and the miner DB alone.

Five tests in `inatcog/tests/test_setup_sh.py`: help text, unknown option, `sync` without
`--from`, adopting an existing monorepo without rewriting anything (with a stub `uv`), and
refusing a non-monorepo directory. `CONTRIBUTING.md` has a "Getting set up" section and
README links to it; `dronefly-bots/docs/hosts.md` points the standby steps at `setup.sh sync`. Not done: the
cron entry on the standby, and `--from` has no default (the ssh target is not the same
from every host).

Same day (`dronefly 3f929b9`, `dronefly-doc 00f3ea4`): INSTALL.md was Downloader-only - it
said nothing about running from a checkout, which is how the bots run and the only route
that works for 0.7. It now has "Running from a checkout": `git clone` -> `./setup.sh` ->
`uv run redbot-setup` / `uv run redbot <Instance>` from `dronefly-monorepo` -> `[p]addpath
<p>/dronefly` + `[p]load inatcog` (and `ebirdcog`), the optional intents, `dronefly-miner
build` for autocompletion, `./setup.sh update` + `[p]reload`, and the warning that
`[p]addpath` only works in that virtualenv (the `dronefly-*` libs are not on PyPI; the 0.7
code needs the fork's pins). README links to it from the Downloader status section;
`dronefly-doc`'s "see the Installation instructions below" (which pointed at nothing) now
links to INSTALL.md.

Same day again (`dronefly c969d6a`): INSTALL.md's "Updating" gained *load, reload or
restart* - `[p]reload inatcog` picks up changes inside `inatcog/` (Red unloads the
extension and discord.py drops `inatcog.*` from `sys.modules`, verified in candidate
discord.py 2.7.1 `_call_module_finalizers`), while `dronefly-core`/`-discord`/`-miner`,
`Red-DiscordBot` or a venv dependency are editable installs that stay imported and need
`[p]restart` - and *making `[p]restart` work*: code 26 needs a supervisor, so the launcher
(`dronefly-bots/bin/run_dev_bot`, relaunches on 26, runs Red `--mentionable --dev`) or
systemd (`red@.service` has `RestartForceExitStatus=26`), not a bare `uv run redbot`.
CONTRIBUTING.md has the one-paragraph dev loop.

### `inatcog` Downloader install: stated as unavailable, `legacy-0.6` branch to use

**Done 2026-12-27** (`dronefly 7c26e9a`). `[p]cog install Dronefly inatcog` fails for
two independent reasons, both checked with the command Red actually runs
(`pip install -U -t <Downloader lib> <requirements>`, `repo_manager.py:130`):

1. the 0.7 set pins `dronefly-discord==0.7.0.dev1` and `dronefly-miner>=0.7.0.dev1`;
   PyPI's newest are `0.2.4.dev8` and `0.2.1.dev1` (and `dronefly-core` `0.5.4.dev8`
   against the transitive `==0.7.0.dev1`). `[tool.uv.sources]` is invisible to pip.
2. with the wheels supplied locally, resolution still fails: PyPI's only
   `Red-DiscordBot>=3.5.26,<4` is 3.5.26, which pins `filelock==3.16.1` against our
   `filelock>=4.3.2,<5`. The fork hides this (its pins are the lifted ones, and
   `dep_health.py divergence` reads the fork).

Not pre-release handling: pip allows a pre-release when the specifier names one
(`SpecifierSet(">=1.0.0.dev3").prereleases` is True), and `pyinaturalist 1.0.0.dev3` on
PyPI is the same code as the `0336b09` snapshot the root lock tests (wheel diffed
against `../pyinaturalist`).

- `README.md` and `INSTALL.md` (dronefly) state the limitation, the reason, and the
  plan: Downloader installs return with Red 3.6, whose pins (aiohttp 3.14.5, filelock
  4.5.1) are the ones we require, once the 0.7 libraries are published. `ebirdcog` is
  unaffected - its only requirement is `ebird-api`.
- New `legacy-0.6` branch at `0.6.dev3` (`560516f`), the last revision whose
  requirements resolve from PyPI. Not `0.6.dev4` (`7779b72`): it lifts
  `Red-DiscordBot` to `>=3.5.26,<3.6`, which is exactly the conflict. That branch
  resolves by pip backtracking Red to **3.5.24** (3.5.25 added the `filelock==3.16.1`
  pin on 2026-12-11, after our floor went in on 2026-12-01), so the install pulls an
  extra inert copy of Red into `Downloader/lib` - documented as a caveat.
- `.github/workflows/legacy-install.yml` (dronefly) resolves that branch's requirements
  the way the Downloader does, weekly, so the docs' claim stays true if PyPI moves.
- Red-Index entry: PR [Cog-Creators/Red-Index#204](https://github.com/Cog-Creators/Red-Index/pull/204)
  opened 2026-12-27 on `synrg/Red-Index` branch `dronefly-garden-legacy-0.6`, **merged the
  same day by Jackenmen** (merge commit `3f99615`). It changes the one `dronefly` line in
  `repositories.yaml` from `https://github.com/synrg/dronefly` to
  `https://github.com/dronefly-garden/dronefly@legacy-0.6` - the stale pre-org-move URL
  and the branch pin in one edit, as Jack (Red) directed. `@branch` is the form
  `repositories-example.yaml` documents and `parser.py` implements (`get_name` strips it,
  the clone uses `--branch`), so the index name stays `dronefly` and `rx_branch` becomes
  `legacy-0.6`. The regenerated `index/1-min.json` already carries it: key
  `https://github.com/dronefly-garden/dronefly@legacy-0.6`, `rx_category: approved`,
  `rx_branch: legacy-0.6`, cogs `ebirdcog` + `inatcog` with the 0.6 requirement list.
  Side effect: the entry's `ebirdcog` is the 0.6 one (also installable, but not the 0.7
  rewrite). Drop the `@` when 0.7 installs from main.
- Follow-up same day (`legacy-0.6` `95e9ca2`): the branch's `info.json` gained
  `optional_privileged_intents` (`members` for membership status in user lists,
  `message_content` for the `autoobs`/`dot_taxon` listeners) and
  `required_privileged_intents: {}`, and its `end_user_data_statement` now discloses both.
  0.6 predates the keys, so the Index and `[p]cog info` listed no intents at all even
  though the code had always used them optionally. `min_bot_version` stays 3.5.24: 3.5.24's
  `update_mixin` reads only the keys it knows, so these are ignored there. The release
  that added the keys is **3.5.25** (#6829), not 3.5.26 - `git tag --contains 7a0bafd5`
  and the 3.5.25 changelog both say so.

### Standby host aligned with the monorepo layout (0.7 cutover)

**Done 2026-12-27** (`dronefly-bots/docs/history/cutover-0.7.md` §6; `dronefly-bots/docs/hosts.md` *After the cutover*). The standby
`atutuwej.wrweo.ca` had drifted to a legacy single-repo checkout (dronefly 0.5.3, Red 3.5.24
in a pyenv env) with `red@.service` disabled and pointed at that pyenv interpreter. As
`redbot`/root on the standby: `uv` installed; the eight repos cloned at `v0.7.0.dev1` and
later updated to `main` alongside production; `uv sync --locked` on pyenv's `3.11.10`; the
primary's `red@.service` + `red.env` installed; the four `red@<Bot>.service` instance units
enabled (not started - `systemctl enable red@.service` alone enables no instance, so
`check_standby` now checks each one); the legacy user unit, pyenv `red-3.5` and `python3.9`
shims retired; practice data restored. `check_standby` went 11/28 -> 28/21 -> 40/9 -> 46/3 ->
48/1 -> **49 passed, 0 failed**. Two checker gaps were closed on the way: per-instance
enablement, and origins compared without a trailing `.git`. The decay automation, the
failover drill and the script housekeeping remain in the Parked item above.

### `inatcog/info.json` requirements mirrored from the bot pyproject

**Done 2026-12-27**, in the 0.7 merge. Red installs a cog's requirements from
`info.json`, so a pin updated only in the bot's `pyproject.toml` never reaches users; the
file had drifted to `filelock>=3.13.3` against `>=4.3.2,<5` and `Red-DiscordBot<3.6`
against `<4`. `scripts/update_dev_deps.py` now generates the list from
`BASE_DEPS["dronefly"]` (minus `ebird-api`, which is ebirdcog's own
`ebirdcog/info.json`), and `inatcog/tests/test_info_json.py` fails if a requirement is not
one the pyproject declares. Downloader installs remain unsupported this series (nothing is
published to PyPI), so this was about keeping the rule true rather than fixing a user bug.

### `dronefly-cli` CI could not resolve its `dronefly-core` path source

**Done 2026-12-27.** The workflow checked the repo out on its own, so the first time `main`
carried the `dronefly-core==0.7.0.dev1` pin and the `../dronefly-core` path source CI went
red on every Python in the matrix (`Distribution not found`). It now checks
`dronefly-garden/dronefly-core` out as a sibling, as `dronefly-discord` does. The sibling
checkout rule was already in `.clinerules`; the cli workflow had simply never been updated
to follow it.

### `dronefly-doc`: lock refreshed, Python range widened (was: frozen lock)

**Done 2026-12-27** (`dronefly-doc ce5ec8d`, `8ac235c`), when Dependabot alerts were turned on
across the repos. The frozen lock pinned the bot at `git@main` rev `3766bf0` (0.5 era) with
aiohttp 3.9.5, filelock 3.32.7, virtualenv 21.14.1 etc. It now takes the bot from the sibling
checkout (`../dronefly`, path source) - the bot's own `../Red-DiscordBot` /
`../dronefly-discord` / `../dronefly-miner` path sources don't resolve from a git dependency -
and its CI checks the siblings out next to it (`docs.yml`, like `dronefly-cli`). also:
`requires-python >=3.11.5,<3.15` with CI 3.11-3.14; `pip` added to the dev group (redbot
imports it); the standard floors; and a uv `override-dependencies` for docutils (Sphinx 9.0.4
caps it at <0.23; Sphinx 9.2 needs Python 3.13). Docs build green, Dependabot alerts 0.

### Backup path bug: misfiled tarballs and a three-day-stale mirror

**Done 2026-12-23.** `bin/backup_redbot` passed a *relative* destination to `redbot-setup`,
but `uv run --directory` chdirs to the monorepo first, so tarballs from 2026-12-21..23 were
written to `dronefly-monorepo/backups/redbot` while the following rsync (cwd `$HOME`)
republished the frozen 2026-12-20 set to both mirrors - with every step exiting 0.

Repaired on `bgpc` as `redbot`: the 16 misfiled tarballs were adopted, the monorepo
`backups/` directory removed, the fixed script installed (`39e4500…`), and one run published
a coherent set - 3,292 tarballs on the primary and on the standby, newest per bot
`2026-12-23T13-38`. `bin/check_standby` went from 7 to 11 passing checks.

The script now also **refuses to publish a stale mirror** (no tarball newer than an hour =>
skip both rsyncs, exit non-zero), because exit codes alone proved insufficient.

**Follow-up, done 2026-12-23:** `dronefly-bots` pushed, `~/dronefly-bots` on `bgpc`
fast-forwarded to `43e00e7`, and `~/bin/{backup,restore}_redbot` symlinked into the checkout
(the old copy kept as `~/bin/backup_redbot.pre-symlink`). `git pull` is now the only
deployment step for those scripts - details in `dronefly-bots/docs/hosts.md`.

### inatcog end user data statement: disclose the optional privileged intents

**Done 2026-12-23**, via Red 3.5's `optional_privileged_intents` /
`required_privileged_intents` metadata.

**Why it mattered.** Red shows a cog's `end_user_data_statement` via `,mydata` (in the
`,mydata 3rdparty` attachment) and in the cog info - it is the disclosure users actually
see, and it is separate from `PRIVACY-POLICY.md`, which already named both intents
(Message content line 23, Guild Members line 25). The in-cog statement did not, so it
lagged the policy:

- **Guild Members** - membership list maintenance: whether each Discord user recorded in
  Dronefly's config is (still) a member of the guild, and their status in the list.
- **Message Content** - listener features: `autoobs` and `dot_taxon` read message text to
  spot iNaturalist links and taxa.

**What shipped.** The two `info.json` keys plus the extended statement
(`optional_privileged_intents` with an empty `required_privileged_intents`, because Red's
schema makes the second mandatory once the first is present), `inatcog/intents.py` for the
warnings, and the disclosure in the feature help. Tests: `test_info_json.py` runs the
declaration through Red's own `ensure_privileged_intents`; `test_intents.py` covers the
notice wording, the startup logging and the help notes.

**Degradation (as shipped).** They degrade rather than gate: `inatcog/intents.py` logs one
warning per missing intent after startup, appends the same explanation to the setting/status
output of the affected features (autoobs, dot_taxon, `[p]user list`), and the feature help
says so. Settings are never refused.

**`[p]user list` without Guild Members is deliberate, not a gap (decided 2026-12-24).** The
list exists as a member-wide review, and `:wave:` is only useful there because it means "has
left the server": that makes the record actionable (drop a never-active joiner who left; weigh a
long-time member's departure). Without the intent `guild.get_member()` finds nobody, so *every*
line would claim a departure - an arbitrary-state signal, worse than none. So the list omits
what it cannot know: no `:wave:` (`MembershipReporter(members_intent=False)`, passed by the cog
from `bot.intents.members`) and no mention (a convenience only, since the id is printed). The
id and iNat user are still all there, which is everything the review needs except "is a
member". A reviewer can check one person by pasting the id into the Discord client search
box: that lists messages from or mentioning them, and opening one and their profile shows
whether they are in the server. We deliberately do **not** advertise this in bot messages, nor
fall back to `guild.fetch_member()` per user (an API call each, unverified without the intent).
Covered by `dronefly-discord/tests/members_test.py` and the `degraded.user-list` step.

**Live coverage.** `dronefly-bots/checklists/intents.toml`. CuckooBee cannot have those
intents (it historically crossed the 10,000-user line through Red's support server, which
triggered Discord's privileged-intent review, and we deliberately never applied), which makes it the permanent way to exercise a gateway that
never delivers message text and a partial member cache. Apis is the small instance that has
them, and covers the enabled half - see the Parked item above for keeping that true between
releases.

**Still manual.** The `,mydata 3rdparty` rendering and the gateway-level absent-intent
behaviour - `dronefly-bots/checklists/intents.toml`.

**Care (standing instruction).** They are only "optional" while the cog really degrades
gracefully: without Message Content the listeners do not fire, and without Guild Members
membership status is unavailable. Do not add hard checks.

