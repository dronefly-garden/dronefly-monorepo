# Backlog: small parked items

Status: living list (started 2026-12-23) for items too small to warrant their own
doc. Bigger efforts get their own file in this directory. Only work still to do lives
here: finished items are deleted, and the git history (with the commit message that
removed them) is the record.

## Parked

### Restore `inatcog`'s Red Downloader install (planned for Red 3.6)

**Recorded 2026-12-27.** The README/INSTALL now say the cog cannot be installed with
`[p]cog install` and point at the frozen `legacy-0.6` branch for a working install. The
plan we publish is "back with Red 3.6". Two things have to be true, and
neither is the pre-release dependencies we used to assume:

1. ~~**The 0.7 libraries are published.**~~ **Done 2026-12-28:** `0.7.0.dev2` is on
   PyPI for `dronefly-core`, `dronefly-discord`, `dronefly-cli` and `dronefly-miner`
   (the metadata gaps were closed first - see `docs/roadmap.md`, *The publish pass*).
   `inatcog/info.json`'s pins now resolve.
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

### Backup cogs: what already shipped, and what a fork patch would still add

**Recorded 2026-12-23.** Verified against upstream GitHub and against our fork.

**The memory checks out, with a twist.** No PR is titled "backup cogs". The capability is
`redbot-setup restore` - **#6709**, merged **2026-05-13** into **3.5.25**, closing #2947
("[Backup/Downloader] Option to auto-reinstall cogs from backup"), which had carried the
**3.6.0** milestone until 2026-03-29. It is already in our fork (base tag 3.5.26) as
`a234fc1e`, alongside #6755 (repo list in the backup) and #6864 (docs on what a backup
contains). So we are not waiting on 3.6 for this: it shipped two minor releases ago, and
upstream 3.5.26 has it too.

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

**The fork is no longer a blocker for (2) and (3).** When this was recorded the production
bots did not run the fork yet (Red 3.5.26 from PyPI, `/home/redbot/Red-DiscordBot` on
`3.5.8-fixes`), so a backup format extended only in the fork would have been a trap. The
0.7 cutover (2026-12-27) moved production and the standby onto the fork itself
(`dronefly/3.5`, both hosts - `dronefly-bots/docs/hosts.md`, *After the cutover*), so the
format is native across our fleet. A restore into stock Red would still ignore or reject
the extra data, but nothing else runs 0.7 (Downloader installs are unsupported this
series). Item (1) needs no fork patch and comes first either way.

### Standby: automate the decay (nightly refresh, weekly check_standby) and drill it

**Recorded 2026-12-23 with the standby item; the align pass is done, but the automation
is not.** The standby is aligned at the 0.7 set and `check_standby` passes all 49
checks (`dronefly-bots/docs/hosts.md`), but it is still refreshed by hand, so "ready" decays the moment production
is redeployed.

**What remains.** (1) The nightly refresh on the standby: the tool exists - `dronefly`'s
`setup.sh sync --from redbot@bgpc` (2026-12-27) replaces the hand-run `git fetch` +
`git checkout <primary sha>` + `uv sync --locked`; what is left is putting it in cron on the
standby (safe - it runs nothing). (2) `bin/check_standby` on a schedule, weekly and in
the release pass, so a gap is reported before it is needed; the checker exits non-zero, so it
can gate a release. (3) The failover drill (`checklists/failover.toml`): stop one bot on the
primary, start it on the standby, check a command, then reverse - a standby that has never run
a bot is a plan, not a capability. (4) Housekeeping from `dronefly-bots/docs/history/cutover-0.7.md` §8: delete
`~/bin/backup_redbot.old` and `~/bin/dronefly-miner-old.sh`, and `~/bin/backup_redbot.pre-symlink`
after one clean night.

### Dumbo and Polistes third-party cogs: smoke test on the fork

**Recorded 2026-12-27; automated and outbound-API pass done 2026-12-29.** Both were
restarted on 0.7 last and their cogs updated to the repo heads (`dronefly-bots` README),
and all their cogs load - but their *own* cog sets were never exercised by `cogs.toml`,
which covers Dronefly's and SeedWasp's set. On 2026-12-29 `check_cogs --resolve 3.12 3.13
3.14` is all ok on both (Dumbo 23 installed with `wdict` idle, Polistes 11) and every
outbound API their extra cogs call was probed with the fork's aiohttp; the results and
dispositions are in `dronefly-bots/docs/third-party-cogs.md` (auxiliary-bot runtime pass).
Nothing fork-related broke: the findings are pre-existing upstream breakage (`dictionary`'s
intermittent HTML, `aiart`'s dead backends, two `randimals` commands).

**What remains.** The manual half (`checklists/cogs.toml`) has still not been walked on
Dumbo or Polistes - a command per cog, plus listeners and loops across a restart and a soak
day. They are best-effort for 0.7, so it stays parked until one of their cogs is needed.

### Posted inatcog menus fail with a closed database after a reload

**Recorded 2026-12-29.** Dronefly's log has six `TaxonMenu` button interactions failing in
`interaction_check` -> `workspace.user_id` with `sqlite3.ProgrammingError: Cannot operate
on a closed database` (2026-12-28 22:29:54 to 23:58:10), on a bot that did not restart. The
only code that closes the shared store is `inatcog.cog_unload()`, so these are menus posted
before an `inatcog` reload: the view keeps the `LayeredContextWorkspace` captured from the
old context, whose controller is closed, while the reloaded cog has a fresh one. The bot
kept serving afterwards (a `,taxon` autocomplete reached iNat at 00:02), so only the stale
views fail - and they fail forever, user-visibly (the interaction errors out).

**Options.** Make the menu resolve the workspace from the live cog at interaction time
instead of the captured context, or stop the cog's posted views in `cog_unload`.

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

Until then SeedWasp keeps running the same cogs as Dronefly from the same repos; it went
through the 0.7 cutover with Dronefly on 2026-12-27. Note that SeedWasp is where new servers land, so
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

### Miner refresh as a systemd timer, and other outside-of-dev lifecycle jobs

**Recorded 2026-12-28. Parked.** The bot hosts start services with systemd
(`dronefly-bots/systemd/red@.service` + `red.env`, one `red@<Bot>.service` per instance) but
every *scheduled* job is still a hand-maintained user crontab:

- **Miner rebuild** - `redbot`'s crontab runs `~/bin/dronefly-miner.sh` at 01:00 daily, which
  runs `nice -n 19 ... uv run dronefly-miner build` with output to
  `~/.local/share/dronefly-miner/build.log` (the recipe is `dronefly-miner/README.md`
  *Example scheduled build*, which still names a stale `/home/synrg/.local/bin/uv`). The
  developer's own `synrg` account keeps the same sort of entry for the dev instances. Nothing
  compares those crontabs between hosts or records them in the repo.
- **Nightly backup** - `~/bin/backup_redbot` at 04:00, also a crontab entry
  (`dronefly-bots/README.md`, `checklists/failover.toml` `publish.cron`).
- **Standby** - nothing schedules the miner build there: `hosts.md` step 6 rebuilds `taxa.db`
  by hand and `failover.toml` `publish.cron` tells the operator to copy the primary's crontab
  entries (including the miner rebuild). `bin/check_standby` checks only that `taxa.db` exists
  and is non-empty (~line 246), not how old it is.

**Why it matters.** A stale `taxa.db` degrades autocomplete silently - no log line, no alert -
and a failover onto a standby whose DB was never refreshed inherits the staleness. Scheduled
jobs that live only in `crontab -l` are invisible to `check_standby`, the release checklists
and git; the 2026-12-21 frozen-mirror bug (cron exited 0 for days) is the same class of
failure - nothing asserted freshness.

**When picked up** (the miner timer; the backup job is the obvious second candidate - decide
whether to fold it in or keep the scope explicit):

1. Add `dronefly-bots/systemd/dronefly-miner.service` + `dronefly-miner.timer` next to
   `red@.service`: `User=redbot`, `Nice=19`, `After=`/`Wants=network-online.target`,
   `Persistent=true`, daily 01:00 local, logs to the journal instead of `build.log`.
   ExecStart goes through the monorepo venv because production runs the unreleased set:
   `uv run --directory /home/redbot/dronefly-monorepo dronefly-miner build`. The
   standalone-user form (`uvx dronefly-miner build`) is not the fleet's.
2. Install and `systemctl enable --now` it on both primary and standby; update `hosts.md`
   (*Keeping it ready*, step 6) and change `failover.toml` `publish.cron` to enable the timer
   instead of copying crontab lines. Delete `~/bin/dronefly-miner.sh` (and the
   `~/bin/dronefly-miner-old.sh` housekeeping item) once the timer is live.
3. Replace the crontab recipe in `dronefly-miner/README.md` with the unit install (or point
   at `dronefly-bots/systemd/`) and fix its stale `uv` path.
4. Extend `bin/check_standby` with a `taxa.db` age check and/or the timer's enabled state on
   both hosts, so freshness is measured like the rest of the standby.
5. Open decisions: how the dev host's `synrg` DB is scheduled (user unit with lingering, a
   `miner@.service` template on `User=%i`, or leave `synrg`'s cron alone); and whether
   `setup.sh` grows a task for this - it deliberately touches no systemd units (`cmd_sync`
   says so), and `setup.sh` is a workspace tool assuming sibling checkouts, so a `setup.sh`
   task would be a check/report, not the lifecycle mechanism for standalone users.

Note the build is safe to schedule while the bot serves reads: `load_fts_data()` builds
`taxa.db.building` and `replace()`s `taxa.db` atomically; keep that invariant if the build code
is touched. Downloads only happen when the upstream DWC-A archives are newer (7-day
observation / 28-day taxonomy cadence), so a daily timer mostly exits without work; a build
takes under half an hour and needs ~30 GiB of disk while downloading.

### Standalone Dronefly (no Discord bot): fuller CLI, lifecycle, and a web GUI direction

**Recorded 2026-12-28. Parked - a direction, not a plan.** This becomes pressing only when
Dronefly is useful all on its own, apart from running a Discord bot - which very few users
will want to do today. Nothing here is scheduled.

**What exists.** `dronefly-cli` is an interactive TUI built on `dronefly-core` alone
(`taxon`, `user`, `init`/`import`/`export`, no config storage - `INAT_PLACE_ID`/`INAT_USER_ID`
env vars, standalone DB at `~/.local/share/dronefly-core/workspace.db`). `dronefly-miner` has
one command, `build` (no `status`/`verify`; the up-to-date check is inside `build`). `setup.sh`
is a workspace tool that assumes a monorepo and its sibling checkouts. Scheduled refresh,
data-freshness checks and configuration all live outside these, in shell recipes and crontabs
(see the entry above).

**At that stage** the concern is a self-contained operator experience:

- **CLI:** a more complete command set - configuration, workspace management, alias/permission
  writes (the `dronefly.core.permissions` resolvers are unwired outside Discord; see
  *Non-Discord permission enforcement and the known-in default switch* above), and a way to
  drive the miner or check its DB.
- **Lifecycle:** supported scheduling that does not assume a `redbot` account on a monorepo
  host (systemd timers or generated unit files, plus docs for other schedulers).
- **GUI:** possibly, if built probably static web pages rendering the rich outputs, maybe
  driven by a JS harness over the CLI, rather than a server.
- **Packaging is a prerequisite either way:** standalone users install published packages
  (`dronefly-core`, `dronefly-cli`, `dronefly-miner` on PyPI), not a sibling-checkout venv -
  the publishing step is already wanted by the *Restore `inatcog`'s Red Downloader install*
  item.

**Until then** keep `setup.sh` a workspace tool and do not grow scheduling/CLI/web surface on
the strength of this item.
