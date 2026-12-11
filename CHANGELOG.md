# Changelog

All notable changes to Ultimate Sleep are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.6.1] - 2026-12-11

For the Minecraft 26.4 NeoForge build only. Every other build is unchanged.

- Changed: rebuilt and tested against NeoForge 26.4.0.19-beta (was 26.4.0.0-beta). There is no change in behaviour, and the jar still loads on every NeoForge 26.4 build.

## [1.6.0] - 2026-12-08 (26.4 cells)

### Added
- **Minecraft 26.4 (release) support on Fabric and NeoForge.** The jars accept the whole 26.4 line.
  NeoForge is built against 26.4.0.0-beta.

## [1.5.0] - 2026-11-24 (Fabric 26.4 cell only)

### Added
- **Minecraft 26.4 (pre-release 1) support on Fabric.** New 26.4 cell, pinned to 26.4-pre-1 (pack_format 104). The jar
  accepts 26.4-pre.1 only, like every pre-release build of a new line; the other lines are not rebuilt.

## [1.4.1] - 2026-11-13 (all cells)

### Fixed
- **A lone AFK player in bed never skipped the night.** `SleepEngine` dropped every AFK player from the
  count before it looked at whether they were in a bed, and `AfkManager` deliberately keeps AFK set while
  asleep. So a player who went idle (180 s) and was then put to bed by auto-sleep at dusk was invisible:
  0 eligible, 0 sleeping, 1 required, no skip and no "is sleeping" line -- the night only passed once they
  moved again. An AFK player who is asleep now counts as a sleeper; AFK players who are not in a bed are
  still left out of the requirement. Same change in the Paper/Folia plugin engine.

## [1.4.0] - 2026-09-18 (26.3 cells only)

### Added
- **NeoForge support on MC 26.3.** The 26 NeoForge matrix stopped at 26.2 under a "no NeoForge exists
  for 26.3 yet" note. It does exist (now `26.3.0.6-beta`), and the real obstacle was ModDevGradle:
  on 2.0.141 the NFRT `:createMinecraftArtifacts` recompile dies inside Minecraft's own source --
  NeoForge's access transformer widens `HolderSet.Named.contents()` to public and the widening is not
  propagated to the anonymous subclass `HolderSet.emptyNamed` returns, so javac rejects the recompiled
  game before a line of mod source is compiled. That failure reads exactly like a broken loader, which
  is how it got recorded as a gap. MDG 2.0.147 builds the identical cell clean. This closes the last
  loader gap on the 26.3 line: Fabric and NeoForge both ship.

### Changed
- **26.3 cell moved from MC 26.3-snapshot-7 to MC 26.3 (stable, 2026-09-15).** The snapshot-exclusive
  single-build pin is replaced by the ordinary closed prerelease-inclusive range `>=26.3- <26.4`
  (Fabric) / `[26.3,26.4)` (NeoForge). Resource `pack_format` `95` -> `97`, read from 26.3's own
  `resources/version.json`.
- fabric-api `0.156.2+26.3` -> `0.161.0+26.3`, fabric-loader `0.19.3` -> `0.19.5`,
  NeoForge `26.3.0.6-beta`, ModDevGradle `2.0.147`.

### Notes
- **No source change required.** The sleeping APIs this mod rides were re-checked: the 4-argument
  `startSleepInBed` (26.3-snapshot-4) and `startSleeping` going void -> boolean (26.3-snapshot-6) were
  already handled for the snapshot-7 jar, and nothing in the pre-1 -> release span touches them. The
  only `CommandSourceStack` contact is `ServerPlayer.createCommandSourceStack()`, whose own signature
  is unchanged, so the pre-1 constructor argument drop does not reach this mod.
- The Bukkit plugin cell was NOT rebuilt and keeps 1.3.1: one plugin jar spans many MC versions
  through its `api-version`, so it does not follow the per-26.X model the mod jars do.

## [1.3.1] - 2026-08-15 (full matrix)

Makes the 1.3.0 catch-up observable. No behaviour change to the catch-up itself.

### Added
- **`progression start` / `progression end` log lines** (INFO, once per catch-up, mod and plugin),
  mirroring the `ACCELERATE start` / `ACCELERATE end` pair the engine already logs:
  `progression start: catching up 9847 ticks over ~10s` /
  `progression end: applied 9847 ticks over 197 server ticks (9.9s)`.
  An admin who changes `progression_catchup_seconds` can now see it take effect.

### Why it exists
Building the catch-up smoketest gate proved the window has **no external observable**: the
random-tick boost is applied and restored INSIDE a single tick body, so a console
`gamerule random_tick_speed` query -- which can only run between ticks -- reads the world's own
value every time, mid-catch-up included. Sampling it measures nothing, and a permissive parser
turns that nothing into numbers. Crop growth is no better: it is stochastic, and a single wheat
block needs ~7 successful random ticks, which one night of catch-up does not reliably deliver.
So the only honest way to assert "the night was SPREAD, not applied in one tick" is for the mod to
say so. The gate now measures the window from these two lines, and the same lines are what an
operator reads on a live server.
## [1.3.0] - 2026-08-15 (full matrix)

World progression no longer lands in a single tick, and it no longer scales with the world's
randomTickSpeed gamerule.

### Fixed
- **A night-skip stalled the server thread for seconds.** `ServerLevelProgressionMixin` applied a
  whole night of catch-up inside the one tick that performed the skip: it set
  `randomTickSpeed = randomTickSpeed * ticksSlept` (e.g. 33,000 at the vanilla base of 3) for that
  tick, and `FurnaceProgressionMixin` replayed `AbstractFurnaceBlockEntity.serverTick` once per
  slept tick per loaded furnace. On a live server this produced a 2-3 second freeze on every
  sleep, logged by vanilla as `Can't keep up! Is the server overloaded? Running 2000-3000ms
  behind`. Progression is now spread across real ticks (see below) so no single tick carries more
  than its slice.
- **The stall scaled with a gamerule that has nothing to do with sleep.** The random-tick boost
  multiplied the world's CURRENT `randomTickSpeed`, so a world running `randomTickSpeed 25` paid
  8.3x the cost of a vanilla world for the same night (measured: 2-3s -> ~7s). The boost is now
  computed from the vanilla base of 3 regardless of the gamerule's value, so the cost of a night
  is a constant. The world's own rate is never lowered during catch-up (the applied value is
  `max(savedRate, 3 * slice)`).

### Added
- **`progression_catchup_seconds`** (INT, default 10; 0 = apply everything in one tick, the
  pre-1.3.0 behaviour). How long the world takes to catch up after a skip, in real seconds. The
  night is divided into `seconds * 20` slices and one slice is applied per tick, so the wall-clock
  duration is the same whether the sleeper went to bed at dusk or just before dawn. Settable via
  `/usleep set progression_catchup_seconds <n>` and on the admin GUI's World Progression page.

### Changed
- **`ProgressionState` now carries a per-tick slice, not the whole night.** `ProgressionState.ticks`
  used to mean "ticks slept" and was read by all four progression consumers (crops, furnaces,
  animals, item despawn) on the single skip tick. It now means "sim ticks to apply THIS tick" and
  is drawn from `ProgressionState.remaining` by a pump on `ServerLevel.tick`. Any future consumer
  MUST treat it as a slice: reading it as the whole night while `active` spans multiple ticks would
  apply a full night per tick.
- No new mixin class and no new injection point: the pump is a HEAD inject on
  `tick(Ljava/util/function/BooleanSupplier;)V`, the same method (and descriptor) the existing
  progression injects already target on every supported cell, so no cell gains version-gate risk
  and no `mixins.json` changed.
### Plugin (Paper/Bukkit)
- The plugin never had the one-tick stall -- its crop catch-up already wound a boost down over at
  most 200 ticks -- but it derived that WINDOW from the world's random-tick rate
  (`skippedTicks * base / BOOST`), so a high `randomTickSpeed` stretched the burst and delivered
  proportionally more growth. Same flaw, different shape. It now spreads over
  `progression_catchup_seconds` (new on the plugin's settings registry too, same default of 10)
  and raises the rule to `max(worldRate, 3 * ceil(N / window))`, delivering ~3*N random ticks
  whatever the world's own rate is.
- **The plugin joins the mod-wide version line at 1.3.0** (it had kept its own 1.2.0 line while it
  had no behaviour changes to ship). It is rebuilt for this release.
## [1.2.10] - 2026-08-10 (full matrix)

Same code as 1.2.9. Reissued so the shipped build is the one that cleared the FULL gate rather
than a reduced one: 1.2.9 was published after a CRITICAL-tier boot pass only (10 cells), on the
argument that its jars differed from the COMPLETE-swept 1.2.8 by nothing but a version string.
That argument is true and it is still a shortcut, and the bug this line exists to fix was itself
found in the gap between "it boots" and "it behaves". 1.2.10 carries a COMPLETE server-boot sweep
plus a new in-game storm gate (a real player, a real bed, a live thunderstorm) that reproduces
mod_support #10 end to end -- the first release of this mod verified by something other than a
boot log.

## [1.2.9] - 2026-08-10 (full matrix)

1.2.9 supersedes 1.2.8, which was pulled the same day. The code is identical; 1.2.8's release notes
described the trigger imprecisely (see the exact daylight windows below) and the record was corrected
under a new number rather than rewritten under the old one.

### Fixed
- **ACCELERATE never ended while it was raining or thundering, and left the world clock permanently
  running fast** ([mod_support #10](https://github.com/Kishku7/mod_support/issues/10), follow-up
  report). `SleepEngine` decided the time-lapse was over by asking whether it was bright outside
  (`Level.isBrightOutside()` / `isDay()`). That reads the sky LIGHT, not the clock, and weather feeds
  straight into it -- `skyDarken < 4` is the daylight test, and solving it exactly gives:
  - **thunder: `isDay()` is false at EVERY hour, including high noon.** There is no time of day at
    which a thunderstorm reads as daytime, so the end condition could never become true.
  - **plain rain: false except a narrow band around noon** -- so most of an ordinary rainy day is
    "night" by this test too. Rain alone was enough to trigger this; a storm merely made it certain.
  - clear weather: the normal, expected daytime band.
  Three things followed, all reported:
  - the accelerated clock rate was never restored. `ServerClockManager` extends `SavedData`, so the
    fast rate was written into the save and survived restarts; the only way out was repairing the
    world by hand with `/tick freeze` and `/time add`.
  - `accelerating` never cleared, and the engine skips all trigger evaluation while it is set, so
    every later sleep silently did nothing for the rest of that world's life.
  - with the clock racing, day arrived seconds after entering a bed, so vanilla's ongoing sleep
    gate ejected the player almost immediately -- which looked like the (separately real, and fixed
    in 1.2.6) `sleep_anytime` bug coming back.
  The end condition is now the **day clock** (`Era.clockTime` / `Era.dayPhase`), which is
  weather-independent, plus a hard real-tick failsafe (3x the intended duration + 10s) so no future
  condition can strand the rate again.
- **A stuck clock rate now self-heals.** The overworld clock rate is forced back to `1.0` on every
  server start unless a time-lapse is genuinely in progress. Existing worlds left racing by the bug
  above repair themselves on the next start -- no commands needed.
- **ACCELERATE ignored `preserve_weather` and did no world progression.** It restored the clock and
  woke players itself, bypassing the vanilla skip block entirely, so storms outlived the night
  whatever `preserve_weather` was set to, and crops / furnaces / animals / item despawn never got
  their night. ACCELERATE now hands the final stretch of the night back to the same vanilla skip
  INSTANT uses, so `wakeUpAllPlayers`, the weather reset and `ServerLevelProgressionMixin` fire
  identically in both skip modes.
- **Sleep rewards were never granted during a storm**, for the same sky-light reason:
  `RewardManager` watched for a dark -> bright edge that a storm suppresses. Now clock-based.
- **Failed-vote lockouts outlived dawn during a storm** (`VoteManager` cleared them on the same
  brightness edge). Now clock-based.

### Notes
- `AutoSleepManager` deliberately still uses `Era.bright()`: "is it dark enough to get into a bed"
  is exactly vanilla's `BedRule.WHEN_DARK` / `isDarkOutside` rule, storms included. Only the
  "has morning arrived" questions moved to the clock.
- No new mixin and no new injection point -- this is engine logic only, so the fix carries no
  additional version-gate risk across the matrix.

## [1.2.7] - 2026-08-05

### Fixed
- **`LivingEntity.drop(ItemStack, boolean)` gains a trailing `Prediction` at 26.3-snapshot-7** -- a
  hard compile break at the one place Ultimate Sleep uses it: `RewardManager.grant` throws the
  golden-carrot reward on the ground when the sleeper's inventory is full. Now cog-gated
  (predicate `compat.drop_pred`, `>= 26.3`): 26.3+ emits
  `p.drop(stack, false, Prediction.PREDICTED)`, every earlier cell keeps the 2-arg form. `PREDICTED`
  is what vanilla passes at the equivalent player-action overflow sites (`AbstractContainerMenu`,
  `CraftingMenu`, `ResultSlot`); the argument only selects the swing broadcast, so the item entity
  spawns either way and the reward behaves exactly as before.

### Changed
- **Fabric 26.3 cell moved to MC 26.3-snapshot-7** (from snapshot-6): fabric-api
  `0.156.1+26.3` -> `0.156.2+26.3`, resource `pack_format` `94` -> `95`.
- **The 26.3 jar's MC window is now SNAPSHOT-EXCLUSIVE**, `[26.3-alpha.7, 26.3-alpha.8)`. The upper
  bound was the line-wide `26.4`, which was already wrong in principle -- every 26.3 snapshot bumps
  pack_format -- and is now wrong in practice too, since the `drop` signature above differs across
  snapshots within the line. This brings the cell in line with every other 26.3 mod cell.
- `mod_version` 1.2.6 -> 1.2.7. Only the Fabric 26.3 cell was rebuilt.

### Notes
- The other snapshot-7 surfaces do not touch this mod: the client-side `LocalPlayer.drop(boolean)`
  return-type change (server-side mod), the `InteractionResult.SwingSource` rename, and the 32 new
  concrete slab/stair blocks.
## [1.2.6] - 2026-08-03 (full matrix)

### Fixed
- **`sleep_anytime` let you into the bed and then threw you straight back out**
  ([mod_support #10](https://github.com/Kishku7/mod_support/issues/10)). Vanilla gates sleeping in
  TWO places, and only one was ever bypassed: the ENTRY check inside `ServerPlayer.startSleepInBed`
  (covered by `ServerPlayerSleepMixin` / the loader sleep events), and an ONGOING check inside
  `Player.tick` that runs every tick while asleep and calls `stopSleepInBed(false, true)` the moment
  the day-gate says you may not sleep here. Nothing in the mod touched the second one, so with
  `sleep_anytime` enabled you passed the entry check, entered the bed, and were ejected on the very
  next tick -- and because you never stayed asleep, `areEnoughSleeping` never flipped, the skip never
  triggered, and no progression (crops/animals/smelting/despawn) ran either.
  New `PlayerSleepTickMixin` redirects that `stopSleepInBed` call inside `Player.tick` and skips it
  while `sleep_anytime` is on. Dawn wake-up is unaffected (that runs through
  `ServerLevel.wakeUpAllPlayers`, a different call site).
  **This was never Fabric-only:** NeoForge relies on `CanPlayerSleepEvent`, which likewise fires only
  at entry, so `sleep_anytime` was broken on NeoForge on EVERY version. Forge was already fine (its
  `Player.tick` patch fires `SleepingTimeCheckEvent` there) and so was Fabric below 1.21.11
  (fabric-api hooks the tick site); the new mixin is inert where the gate is already handled.
- **`afk_threshold_seconds = -1` did not actually disable auto-AFK detection.** `AfkManager.tick()`
  ran the raw value through `Math.max(1, ...)`, flooring any zero/negative value to a 1-second
  threshold -- the opposite of "off". Auto-AFK detection is now genuinely skipped when the
  threshold is negative (manual `/usleep afk` still works); if the setting is switched to -1
  mid-session, any player already auto-AFK is immediately cleared.

### Added
- **Admin GUI: "Auto-AFK Detection" ON/OFF button**, on its own row directly above the
  `afk_threshold_seconds` field (Auto-sleep & AFK page). OFF sets the threshold to -1; clicking
  again restores 180s. Landed in both the 26.x (`extractRenderState`) and pre-26 (`render`)
  `UltimateSleepScreen` copies.

### Notes
- Rebuilt across the WHOLE matrix at one version. The AFK fix above had been built for the
  Fabric 1.21.11 cell only (2026-07-31, never released); it ships everywhere here.
- `PlayerSleepTickMixin` needs no era gate: the gate EXPRESSION drifts (`Level.isDay` 1.20-1.21.4,
  `Level.isBrightOutside` 1.21.5-1.21.8, `BedRule.canSleep` via `environmentAttributes`
  1.21.11-26.2, `AbstractBedBlock.getBedRule().canSleep` 26.3+), but the `stopSleepInBed(ZZ)V` call
  it guards is descriptor-identical with a single call site in `tick` on every version from 1.20.1
  to 26.3-snapshot-6. Redirecting the consequence rather than the condition also avoids the
  equal-priority collision with fabric-api's `ALLOW_SLEEP_TIME` redirect (see the 2026-07-05
  smoketest note in `ServerPlayerSleepMixin`).
- The Paper/Folia plugin is unchanged and keeps its own 1.2.0 line (no mixins, different sleep path).
## [1.2.5] - 2026-07-28

### Fixed
- **Issue-tracker URL backfilled across the WHOLE matrix.** 1.2.4 added `contact.issues` to the
  Fabric 26 cell only; every other manifest still shipped none, so Ultimate Sleep was the one
  mod whose jars carried no way to report a bug. All 24 remaining manifests now carry the
  canonical `https://github.com/Kishku7/mod_support/issues`:
  - 7 Fabric cells (1.20.1, 1.20.6, 1.21.1, 1.21.2, 1.21.5, 1.21.9, 1.21.11) -- `contact.issues`
  - 9 Forge cells (1.20.1, 1.20.6, 1.21.1, 1.21.4, 1.21.5, 1.21.7, 1.21.8, 1.21.10, 1.21.11)
    -- top-level `issueTrackerURL`
  - 8 NeoForge cells (1.20.6, 1.21.1, 1.21.2, 1.21.5, 1.21.8, 1.21.9, 1.21.11, 26) -- same
  Every cell was REBUILT so the shipped binaries actually carry it, and all 28 jars were
  verified by reading the manifest back out of the jar (0 without the URL).

### Changed
- Mod-wide version 1.2.4 -> **1.2.5**. Per the versioning rule every rebuilt-and-shipped binary
  gets a bump, and here every cell changed, so this is a full-matrix release rather than the
  usual targeted one.

### Notes
- The Bukkit `plugin.yml` is unchanged: Bukkit has no issue-tracker field, and its `website`
  already points at the mod's repo. The plugin jar therefore keeps its own version line (1.2.0)
  and was not rebuilt for this.

## [1.2.4] - 2026-07-28

### Changed
- **Fabric 26.3 cell moved to MC 26.3-snapshot-6** (from snapshot-5): fabric-api
  `0.155.3+26.3` -> `0.156.1+26.3`, `pack_format` `93` -> `94`, dep floor `26.3-alpha.5` ->
  `26.3-alpha.6` (upper bound stays `26.4`). Only this cell changed; the rest of the matrix
  stays 1.2.0/1.2.1.

### Notes
- **No source change required**, but two snapshot-6 deltas land close to this mod and were
  checked against the decompiled source rather than assumed:
  - `AbstractFurnaceBlockEntity` lost `getLootContext` / `getProvidedInteger` /
    `getProvidedFloat` (moved up to `BaseContainerBlockEntity` + the new `ResolvableNumber`).
    `FurnaceProgressionMixin` targets **`serverTick(ServerLevel, BlockPos, BlockState,
    AbstractFurnaceBlockEntity)`**, whose signature is byte-for-byte unchanged at snapshot-6,
    so the mixin target still resolves.
  - `Player.startSleepInBed(AbstractBedBlock, BlockState, BedRule, BlockPos)` keeps its
    signature; only its BODY changed (it now returns `Either.left(OTHER_PROBLEM)` when the
    new `LivingEntity.startSleeping` returns false). The cog-gated 4-arg call from snapshot-4
    still compiles. **Behavioural watch item:** a bed-entry that previously always succeeded
    can now report a problem, so auto-sleep failure paths deserve an in-game look.
  - Commands use the static `SharedSuggestionProvider.suggest(...)`, which is unchanged --
    the new `Predicate` filter was added to `suggestRegistryElements`/`listSuggestions`.

### Fixed
- **The Fabric 26 manifest was missing `contact.issues`** -- Ultimate Sleep was the only mod
  shipping no issue-tracker link, so the pre-publish metadata gate failed it. Added the
  canonical `https://github.com/Kishku7/mod_support/issues` to the 26 cell (the cell being
  shipped). NOTE: the other 7 Fabric cells and the NeoForge/Forge/plugin manifests still lack
  it -- a mod-wide backfill is owed on the next full-matrix pass, since fixing them now would
  mean rebuilding and republishing otherwise byte-identical jars.

## [1.2.3] - 2026-07-27
### Changed
- NeoForge 26 cells rebuilt against the now-PUBLISHED NeoForge builds: 26.1 -> 26.1.2.87, 26.2 -> 26.2.0.35-beta (previously 26.1.2.77 / 26.2.0.8-beta).
- mavenLocal() removed from the NeoForge/26 cell. No source or behaviour change; server-boot smoketested on both cells.

## [1.2.2] - 2026-07-21
### Changed
- MC 26.3 Fabric build advanced from 26.3-snapshot-4 to 26.3-snapshot-5 (Fabric API 0.155.3+26.3, pack_format 93, dependency floor 26.3-alpha.5). Loads and drives into a world on the snapshot's reworked GPU/shader pipeline with no source changes; verified in-world on the headless client harness.

## [1.2.1]
### Fixed
- Resource pack metadata on Minecraft 1.21.9-1.21.11: Fabric and NeoForge builds no longer ship a
  `pack.mcmeta` (each loader now synthesises the correct per-type metadata), and Forge builds carry the
  correct data-pack format range. This stops the client from dropping the mod's resources on those versions.

### Changed
- 26.3 build updated to the current snapshot (26.3-snapshot-4).
- Internal: consolidated to a single code source of truth across the build matrix (no shipped behaviour
  change; the produced jars are byte-for-byte identical on unaffected versions).

## [1.2.0]
### Added
- Full multi-loader, multi-version line: Fabric, NeoForge, and Forge across 1.20 - 26.x, plus
  Paper/Folia plugin builds for 1.20.x / 1.21.x / 26.x.

## [1.1.0]
### Added
- `notify_wake` "good morning" broadcast when a mod-driven skip reaches dawn.
- Live sleeper/vote tally appended to the action-bar vote prompt (`show_sleepers_on_vote_screen`).

## [1.0.0]
### Added
- Initial release: a single, fully admin-configurable sleep mod folding the useful behaviours of the
  surveyed sleep-mod ecosystem into one mod where everything is a toggle. Server-required,
  client-optional.
