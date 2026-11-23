# Final Project: Code Complete

Fork: [jaywilliams9999-sudo/Mindustry](https://github.com/jaywilliams9999-sudo/Mindustry) · Branch: [`wizard-mode`](https://github.com/jaywilliams9999-sudo/Mindustry/tree/wizard-mode)

| Deliverable | Link |
|---|---|
| Design note | [`docs/DESIGN.md`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/wizard-mode/docs/DESIGN.md) |
| Pull request description | [`docs/PR.md`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/wizard-mode/docs/PR.md) |
| Full diff against `master` | [compare `master...wizard-mode`](https://github.com/jaywilliams9999-sudo/Mindustry/compare/master...wizard-mode) |

**The feature:** a new **Wizard** game mode. Your team can't build unit factories. Instead you cast three spells at the cursor (Fireball, Chain Lightning, Snowstorm) from a mana pool that refills over time. Resources go into five **altars** that permanently upgrade spell damage, area, debuff strength, max mana and mana regen for the rest of the match. Turrets still defend the base; spells are the player's offense.

---

## Acceptance Criteria

From [`docs/DESIGN.md`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/wizard-mode/docs/DESIGN.md#acceptance-criteria), with the evidence for each.

| # | Criterion | Automated evidence | Manual evidence |
|---|---|---|---|
| 1 | Wizard mode can be selected for a map with spawns, and the game reports its mode as `wizard`. | `wizardModeApplies`, `modeReportsWizard`, `wizardRuleSurvivesNetwork` | Screenshot: mode picker |
| 2 | The player team can't place unit-producing blocks, and pre-placed ones don't produce. The wave team's factories still work. | `factoryBannedInWizard`, `playerCannotPlaceFactory`, `preplacedFactoryDoesNotProduce`, `waveTeamFactoriesStillWork`, `waveTeamCanPlaceFactories` | Screenshot: Units tab |
| 3 | Each spell is cast at the cursor with a keybind, costs mana, has a cooldown, and affects enemy units only. | `fireballDamages`, `lightningStuns`, `lightningChainsAcrossClump`, `snowstormFreezes`, `snowstormDamages`, `spellsDontHitOwnTeam`, `castSpendsMana` | Screenshot: spells mid-cast |
| 4 | Mana refills up to a maximum. A cast with too little mana or during cooldown does nothing. | `manaRegensWhilePlaying`, `castNeedsMana`, `castRespectsCooldown`, `WizardTests` (mana pool) | Screenshot: HUD after casting |
| 5 | Feeding an altar its next cost raises the level by one and consumes the items. Spells get measurably stronger. A destroyed altar doesn't lose levels. | `feedingLevelsUp`, `conveyorFeedsAltar`, `costScales`, `levelSurvivesDestroy`, `upgradeThenCast` (end to end) | Screenshot: altar before and after |
| 6 | Levels survive save → load. Loading a non-wizard save leaves no wizard state behind. | `saveLoadKeepsLevels`, `nonWizardLoadClearsLevels`, `chunkRoundTrip`, `chunkRejectsGarbage`, `chunkClampsLevels` | Screenshot: after reload |
| 7 | In multiplayer the server decides every cast. A client can't cast without mana, during cooldown, while dead, or with invalid input. | `castRequiresLiveUnit`, `castRejectsUnknownSpell`, `nonFiniteTargetRejected`, `targetClampedToRange`, `hostPlayerDoesNotCrashServer`, `clientSeesOwnCooldown` | Screenshot: host and client |
| 8 | Existing modes and saves behave as before, and the existing test suite passes. | `wizardOffUnchanged`, `nonWizardSaveHasNoChunk`, `wizardAppendedAfterExistingModes`, full suite below | Screenshot: normal Survival |

<!-- TODO: add each screenshot under its criterion, or in a "Demo" section at the end -->

**Deliberately out of scope:** summoning or raising dead units, defensive spells, more than three spells, attack/PvP maps, new art, mobile casting controls, and blocking units from logic `spawn` or payloads.

---

## Project Rules I Had to Follow

### What constrained me

**[CONTRIBUTING.md](https://github.com/Anuken/Mindustry/blob/master/CONTRIBUTING.md), style guidelines:**

> No spaces around parentheses: `if(condition){` ... Same-line braces. 4 spaces indentation.

> `camelCase`, **even for constants or enums**.

This one I'd have chosen differently. The constants in `WizardLevels` are `maxLevel` and `damagePerLevel`, not `MAX_LEVEL`, and the enum values in `WizardStat` and `CastResult` are lowercase (`damage`, `noMana`).

> Use wildcard imports - `import some.package.*` - for everything.

> Do not use incompatible Java features (java.util.function, java.awt, java.lang.Objects).

I used `arc.func` lambdas and no streams. For example, `ChainLightning` uses a plain `while` loop and a reused `Seq` to collect targets, where I'd normally reach for a stream.

> Use `arc` collections and classes when possible. ... Avoid boxed types ... Use ... `IntSeq` and `IntMap`.

Mana pools are stored in an `IntMap<ManaPool>` keyed by player id, not a `HashMap<Integer, ManaPool>`.

> Never allocate `new` objects in the main loop. ... use the `Tmp` variables ... or create `static` variables for re-use.

The cast target uses a reused `Vec2` field in `WizardControl`, and chain lightning reuses one `Seq<Unit>` of already-hit enemies instead of creating a list per cast.

> Avoid bloated code and unnecessary getters/setters. ... Public or protected fields should suffice.

Spell stats (`damage`, `radius`, `manaCost`, `cooldown`) are public fields, the same way the game's own `BulletType` and `Block` classes work. I didn't add getters.

> If you are submitting a new block, make sure it has a name and description, and that it works correctly in-game.

Each of the five altars has a name and description in `core/assets/bundles/bundle.properties`.

**[Pull request template](https://github.com/Anuken/Mindustry/blob/master/.github/pull_request_template.md):**

> I have ensured that any new features in this PR function correctly in-game, if applicable.

This is why `docs/PR.md` has a manual in-game checklist as well as the automated tests.

### Where I deliberately did not follow the rules

> **Do not make AI "contributions".** If I see a PR with significant amounts of code that's obviously written by AI, I will reject your PR ...

> **Do not make large changes before discussing them first.**

This course is about directing an AI coding agent on an open source project, so this branch was written with one, under my direction and review. Because that breaks both rules, I'm **not opening this pull request upstream** and not claiming the extra credit. `docs/PR.md` ends with a process note that says so.

### Conventions I matched

| Convention | What the project does | What I did |
|---|---|---|
| **Commit messages** | No prefix format. Short past-tense summaries such as "Fixed …" and "Added …". | Matched, e.g. `Added wizard game mode`, `Fixed fireball not exploding on despawn`. |
| **DCO / CLA** | Neither is required. CONTRIBUTING.md and the PR template mention neither. | No sign-off line. |
| **Branch** | Upstream work happens on `master`, and contributors use feature branches in their fork. | Feature branch `wizard-mode`. `master` is untouched. |
| **Formatter / linter** | No formatter or linter runs in the build. The project ships an IntelliJ style file ([`.github/Mindustry-CodeStyle-IJ.xml`](https://github.com/Anuken/Mindustry/blob/master/.github/Mindustry-CodeStyle-IJ.xml)) and relies on CONTRIBUTING.md. | I followed the CONTRIBUTING.md rules by hand and matched nearby code. `./gradlew tests:test` compiles everything with the project's own settings. |
| **Line endings** | CRLF. | New and changed files kept CRLF. |
| **Documentation** | No changelog or docs folder for features. Player-facing text lives in `bundle.properties`. | Added bundle strings for the mode, mode help, altars, spells, bars and keybinds. Design and PR notes are in `docs/`, as the course requires. |
| **Generated assets** | Block sprites are packed into `icons.properties` by `./gradlew tools:pack`. | Ran `tools:pack` and committed the five new icon ids. I did **not** commit the regenerated `annotations/.../classids.properties`, which is a build artifact. |

---

## Tests

**New tests (63):**
- [`WizardTests`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/wizard-mode/tests/src/test/java/WizardTests.java): unit tests for `WizardLevels` and `ManaPool`, with no game loaded.
- [`WizardModeTests`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/wizard-mode/tests/src/test/java/WizardModeTests.java): system tests that load a real map in a headless game. They cover:
  - the mode and the factory bans
  - every spell and every rejected cast
  - the save chunk, including malformed data
  - altars fed by hand and by conveyor
  - multiplayer host and client behaviour
- **End-to-end:** `upgradeThenCast` drives the feature the way a player does. It feeds a Damage Altar its items, which levels up the team, and then checks that the player's fireball does more damage.
- [`WizardBalanceSim`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/wizard-mode/tests/src/test/java/WizardBalanceSim.java): not pass/fail. It casts each spell at groups of enemies and writes a damage report (see "Design changes" below).

**Full suite:**

```
./gradlew tests:test

ModTestAllure > begin() FAILED
    at app//ModTestAllure.begin(ModTestAllure.java:20)

327 tests completed, 1 failed
> Task :tests:test FAILED
```

The one failure, `ModTestAllure.begin()`, downloads a mod from GitHub over HTTP and **failed on `master` before this branch too**. It's a network test unrelated to this feature. Every other test passes, including the 264 that existed before.

<!-- TODO: paste a screenshot of your own terminal showing this output -->

**TDD:** each piece was written test first, and I watched each test fail before writing the code. Two failures taught me something:
- **The first fireball test passed for the wrong reason.** The damage came from the test unit's own gun, not the fireball. Once I stopped the unit from shooting, the fireball did 0 damage, which exposed a real bug: I had overridden the wrong `hit()` method.
- **Testing the pieces was easy; testing the system was hard.** Placing units on the test map put some of them inside walls, where they died instantly. The new lightning tests also failed until I learned that the game only rebuilds its "which enemies are near this point" lookup once per tick.

---

## Changes to Existing Code

| File | Change | Why | Effect on the design |
|---|---|---|---|
| `game/Gamemode.java` | Added `wizard`, **appended after `editor`** | Mode ordinals are sent in server pings, so inserting earlier would shift existing modes | Neutral. It uses the existing preset mechanism. |
| `game/Rules.java` | Added the `wizard` flag, `mode()` branch and `wizardBans()` | Rules is how every mode is expressed and synced | Neutral. One field, the same pattern as `pvp` and `attackMode`. |
| `game/Team.java` | `activateUnitFactories()` returns false for non-wave teams in wizard mode | This one hook gates all three factory types | **Slightly worse.** A shared hook now knows about one mode, and it had a side effect on the HUD I didn't search for (see the self review). |
| `world/Build.java` | Wave-team placement exemption also covers wizard bans | Without it, `hideBannedBlocks` would stop enemy AI from building factories | Neutral. |
| `Vars.java`, `ContentLoader.java` | Create `WizardControl` and load `Spells` | Same place as `fogControl` and `Bullets` | Neutral. It follows existing wiring. |
| `content/Blocks.java` | Five altar blocks | All blocks are defined here | Neutral. |
| `input/Binding.java`, `input/DesktopInput.java` | Three keybinds and the cast call | Input is handled here for every action | Neutral. |
| `ui/fragments/HudFragment.java` | Mana panel, and the factory countdown hidden in wizard mode | The HUD is one large class | Slightly worse. That file was already very large. |

Having to touch Rules, Team, Build, Vars, input and the HUD for one mode shows that Mindustry's game modes aren't plug-ins. They're flags read throughout the code. See DESIGN.md, "Existing code I have to change".

---

## Design Changes Made While Building

[DESIGN.md](https://github.com/jaywilliams9999-sudo/Mindustry/blob/wizard-mode/docs/DESIGN.md#decisions-changed-during-implementation) records each of these:

1. **Gamemode position.** I planned to put `wizard` before `editor`, then moved it to the end so existing ordinals don't shift.
2. **Spells needed a second network call.** I assumed bullets would reach clients by themselves. They don't, so the server now broadcasts `spellCast` after it validates a cast.
3. **Spell ids come from the registry**, not the constructor.
4. **A test that passed for the wrong reason** (see Tests above).
5. **What the final review caught:** a crash for desktop hosts, missing cooldowns on clients, a misleading HUD message, and altars showing the wrong cost.
6. **Balance, measured with a simulation.** I didn't have time to judge spell strength by playing a full run, so I wrote `WizardBalanceSim`. Its first report showed that **Chain Lightning did 0 damage** to ground units: it used random-walk lightning from the caster and almost never reached the cursor. It also showed that one fireball couldn't kill a single dagger. I rewrote lightning to jump between the nearest enemies and raised the numbers. With no upgrades, the opening combo now clears five daggers.

---

## Self Review

```
git diff master...wizard-mode
```

33 files changed, 2,255 insertions, 5 deletions. Only five existing lines changed, one each in `Gamemode.java`, `Rules.java`, `Binding.java`, `HudFragment.java` and `Build.java`. Every other change to existing files only adds lines.

### Three things I changed as a result of reading the diff

Two reviews fed this: a fresh AI review agent that read the whole branch, and my own read of the diff afterwards. I've said which one found each issue.

1. **Desktop hosts crashed about half a second into a hosted game.** *(Found by the review agent; I confirmed it in `WizardControl.updateMana`.)* Mana sync called `Call.wizardMana(player.con, …)` for every player, but a desktop host's own player has no connection (`con == null`). Every one of my tests ran offline, so none of them caught it. I now skip players with no connection, and the regression test `hostPlayerDoesNotCrashServer` covers it.
2. **The HUD said "Unit Factories Activating: 0:00" for the whole match.** *(Found by the review agent.)* I changed `Team.activateUnitFactories()` without searching for its other callers, and `HudFragment` uses it to drive that countdown. I now hide the countdown in wizard mode. *Lesson:* when you change a shared hook, read every caller, not just the ones you meant to change.
3. **Chain Lightning didn't work.** *(Found because I said the spells felt underpowered and asked for a simulation.)* The balance simulation reported 0 damage to ground units. Reading `ChainLightning.java` in the diff showed why: it reused the game's random lightning, fired from the caster, and nothing aimed it at enemies. It now strikes the enemy nearest the cursor and chains from there, and `lightningChainsAcrossClump` tests it.

Also fixed in the same pass: remote clients never saw their own cooldowns, and altars only ever showed the level-0 cost.

### The part a reviewer is most likely to object to

**`Team.activateUnitFactories()`.** It's a shared hook used by `UnitFactory`, `Reconstructor` and `UnitAssembler`, and it now checks one specific game mode. A maintainer would rather not have mode-specific logic in `Team`, and they'd be right to worry. This exact change caused the HUD bug in item 2.

**Why I did it this way:** the alternative was to change all three factory classes separately, plus any future factory type. That means three places to forget instead of one. The hook already exists to turn factories off (it's how the game delays enemy factories at the start of a map), so turning them off for the player team in wizard mode is the same kind of decision. The early return only runs when `state.rules.wizard` is on, and `wizardOffUnchanged` checks that normal modes are unaffected.

