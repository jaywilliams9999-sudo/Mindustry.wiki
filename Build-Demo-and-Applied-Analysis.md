
# Build Demo and Applied Analysis

**Project:** Mindustry, fork at https://github.com/jaywilliams9999-sudo/Mindustry
**Upstream:** https://github.com/Anuken/Mindustry

---

## Build Notes

### Prerequisites

| Tool | Version I used | Notes |
|---|---|---|
| OS | Windows 11 Home | |
| Git | 2.53.0.windows.1 | Used to clone the fork |
| JDK | Oracle JDK 24.0.2 (`JAVA_HOME = C:\Program Files\Java\jdk-24`) | The README says JDK 17 is required. 24 worked (see Documentation Accuracy) |
| Gradle | 9.3.1 | **Not installed by hand.** The Gradle wrapper (`gradlew`) downloads it on first run |
| Internet connection | | First build downloads Gradle, all dependencies, and the Arc engine library from jitpack |

No Android SDK or IDE is needed for the desktop build.

### Commands (PowerShell, in order)

```powershell
git clone https://github.com/jaywilliams9999-sudo/Mindustry.git
cd Mindustry
git remote add upstream https://github.com/anuken/mindustry   # so the fork can pull upstream changes
.\gradlew desktop:run
```

`desktop:run` compiles everything and launches the game. On a fresh checkout it also packs the sprites automatically (see below), so no separate `tools:pack` step is needed.

### How long it took

- **First build (2026-08-28): about 10 minutes.**
- **Every run after that: a few seconds.**

Almost all of the first 10 minutes is one-time work that Gradle caches:

1. The wrapper downloads the Gradle 9.3.1 distribution into `~\.gradle\wrapper\dists`.
2. Gradle downloads all dependencies, including Arc (Mindustry's engine library) from jitpack.
3. **Sprite packing.** `desktop/build.gradle` (lines 68-71) makes `run` depend on `:tools:pack` whenever sprites haven't been packed for the current version. This step combines thousands of sprite PNGs into texture atlases. The console prints `Scheduling sprite packing.`
4. An annotation processor generates the entity classes (`Player`, `Unit`, `Building`, ...) from the component files in `core/src/mindustry/entities/comp/`, then all of `core` compiles.

Later runs skip all of this because Gradle sees nothing has changed. Tip: `build.gradle` (lines 79-81) decides whether to re-pack by comparing `core/build/last_pack_version` with the version number, so deleting `core/build` brings the 10-minute build back.

### What went wrong and how I fixed it

1. **`gradlew: command not found`.** Running `gradlew desktop:run` exactly as the README shows failed in Git Bash (`/usr/bin/bash: line 1: gradlew: command not found`). Neither Git Bash nor PowerShell runs scripts from the current folder unless you give the path.
   **Fix:** `.\gradlew desktop:run` in PowerShell (or `./gradlew desktop:run` in Git Bash). The README's bare `gradlew` only works in the old `cmd.exe`.
2. **Java 24 warnings on every Gradle command:**
   `WARNING: A restricted method in java.lang.System has been called ... by net.rubygrapefruit.platform.internal.NativeLibraryLoader`
   **Fix:** none needed. This comes from Gradle's own native library on Java 24+, and it is a warning, not a build error. The build continues and the game launches.
3. **`Local Arc not found` warning.** `settings.gradle` prints "Cloning https://github.com/Anuken/Arc to a directory next to Mindustry is highly recommended, as jitpack is unreliable."
   **Fix:** I didn't clone Arc. The jitpack download worked, so I left it. If jitpack is down, the fix is to `git clone https://github.com/Anuken/Arc` into the folder that contains `Mindustry`.

### How accurate the project's documentation was

| What the docs say | What actually happened | Verdict |
|---|---|---|
| README: "make sure you have JDK 17 installed. **Other JDK versions will not work.**" | Built and ran on JDK 24.0.2. `settings.gradle` line 1 only rejects Java **below** 17, and `build.gradle` compiles to Java 17 bytecode with any newer JDK. | **Outdated.** It should say "JDK 17 or newer." |
| README (Windows): run `gradlew desktop:run` | Fails in PowerShell and Git Bash. Needs `.\gradlew` or `./gradlew`. | **Incomplete.** Only true for `cmd.exe`. |
| README lists `gradlew tools:pack` as a separate step | `desktop:run` already runs it on a fresh checkout, and it's most of why the first build takes ~10 minutes. | **Missing.** Nothing warns that the first run is slow. |
| README never mentions Arc | The build itself warns that jitpack is unreliable and recommends cloning Arc next to Mindustry. | **Missing.** The advice exists only in build output. |

---

## Analysis vs. Design

Doing **analysis** on Mindustry means investigating the game world and how the gameplay works, without deciding anything about code. For example, I would investigate what a *wave* actually is from the player's side. How does the countdown work? How do waves grow harder from one to the next? Where do enemies enter the map? What happens on a map with no spawn points but an enemy core (waves then come from the enemy core)? I would ask the same about resources. When a player owns several cores, what do they mean by "my copper"? Playing the game shows that resources are pooled across all of a team's cores and spent when building. The result of analysis is understanding, recorded in the domain model below. It isn't a decision about classes.

Doing **design** means deciding which software objects will be responsible for those facts. A concrete design decision is whether Mindustry should have a first-class `Wave` object that owns its number, countdown, and enemy groups. Right now there isn't one: a wave is recomputed from a list of `SpawnGroup`s in `Rules`, plus a counter in `GameState`. A second decision is how to represent a team's pooled resources. Currently every core shares one `ItemModule` object by reference (`CoreBlock.java`, lines 710 and 717), rather than the team holding its own stockpile. Analysis asks "what is true about waves and resources?" Design asks "which object should know it, and how?"

---

## Initial Domain Model

Source: [`/docs/domain-model.md`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/domain-model.md)

```mermaid
classDiagram
    class Team {
        name
        color
    }
    class Player {
        name
    }
    class Unit {
        health
        position
    }
    class Structure {
        health
        size
        position
    }
    class Core {
        storageCapacity
    }
    class Resource {
        name
    }
    class Stock {
        quantity
    }
    class Wave {
        number
        countdown
    }
    class SpawnPoint {
        position
    }

    Structure <|-- Core

    Team "1" -- "0..*" Player : fights for
    Player "0..1" -- "0..1" Unit : controls
    Team "1" -- "0..*" Unit : commands
    Team "1" -- "0..*" Structure : owns
    Structure "0..*" -- "1..*" Resource : costs
    Team "1" -- "0..*" Stock : stockpiles
    Stock "0..*" -- "1" Resource : amount of
    Stock "0..*" -- "1..*" Core : held in
    Team "1" -- "0..*" Wave : sends
    Wave "0..1" -- "0..*" Unit : spawns
    Wave "0..*" -- "1..*" SpawnPoint : enters at
```

Modeling choices:

- **Words come from the player, not the code.** I used *Structure* instead of the code's `Block`/`Building`, and *Resource* instead of `Item`.
- **Core is a kind of Structure.** It's placed and destroyed like any structure, but it also stores the team's resources.
- **Stock is its own concept.** "500 copper" is a quantity of a resource that belongs to the team and is held across all of its cores, so it doesn't belong to any one core.
- **Wave and SpawnPoint are included even though the code has no classes for them.** A player thinks about both constantly (see the Representational Gap section).
- **Player to Unit is 0..1 on both ends.** A player may be between units after dying, and most units are controlled by AI rather than a player.

---

## The Representational Gap

| Domain concept | Where it lives in the code | How close is the match? |
|---|---|---|
| **Player** | `core/src/mindustry/entities/comp/PlayerComp.java`, `PlayerComp` (fields `name`, `team`, `unit`), generated into `mindustry.gen.Player` at build time | **Close.** One dedicated entity with the player's name and team. One small mismatch: the player *controls* a unit rather than being one, so the team is copied onto the unit by hand (`unit.team(team)`). |
| **Stock** (a team's pooled resources) | `world/modules/ItemModule.java` (an `int[] items` array indexed by item id), shared by reference across every core in `world/blocks/storage/CoreBlock.java` (lines 710, 717); `game/Team.java` `items()` returns `core().items` | **Split / buried.** There's no stockpile object. The team's resources are one core's inventory that every other core points to. And "an amount of a resource" has two unrelated forms: `ItemStack` for costs and a raw array slot for inventories. |
| **Wave** | *No class.* The wave recipe is a list of `SpawnGroup`s (`game/SpawnGroup.java`) in `Rules.spawns`. The counter and timer are in `core/GameState.java` (`wave`, `wavetime`). The countdown and trigger are in `core/Logic.java` (`runWave()`), and spawning is in `ai/WaveSpawner.java`. | **Poor, effectively missing.** A wave only exists implicitly as "every SpawnGroup that is active at wave number N". |

**What the Wave gap costs the project:** because no single object represents "wave N", every place that needs to know what's in a wave recalculates it from the `SpawnGroup` list. `SpawnGroup.getSpawned(...)` is called from six other files: the wave spawner, the wave editor dialog, the wave graph, the HUD, the music controller, and the logic processor. The wave counter itself is stored three times (`GameState`, `SectorInfo`, `SaveMeta`). Changing what a wave means, such as adding a reward for surviving a wave, means finding and updating all of these places, and nothing in the code shows they belong together.

(Close runner-up: a **spawn point** is also buried. It isn't an object at all but a floor overlay on a tile (`SpawnBlock extends OverlayFloor`), tracked in a private list inside `WaveSpawner`.)

---

## Iteration in a Live Project

Mindustry's current development most resembles **Construction**, with a short **Transition** at the end of every release. It is clearly past Inception and Elaboration. The project has 21,191 commits going back to April 2017, and its core architecture (the Arc engine, the entity-component code generator, the `Block`/`Building` split) is settled. Recent work builds on that architecture instead of changing it. Examples from August 2026 include "Add armor value access to Block and BuildingComp (#12510)", "Add lifeRnd and extraLife for Weapons (#11477)", and "Increase map editor undo history limit (#12536)". It also isn't winding down into maintenance: commits per month *rose* over the past year, from 70 in September 2025 to 246 in July 2026. The Transition part shows up after each release. After v159 (July 6, 2026), six patch releases followed within two weeks (v159.1 through v159.7), fixing crashes and bugs that real players reported. The newest release, v160 (September 11, 2026), says it outright: "This is the last 'feature' release of v8; there will be no more changes aside from bugfixes in this version." That is the v8 line formally moving from Construction into Transition.

A single iteration is roughly one release cycle of about one to two months (v158 on May 23, v159 on July 6, v160 on September 11, 2026). It is driven by the issue tracker rather than a fixed schedule. Players report bugs through the repository's issue template. The maintainer, Anuken, who wrote 1,211 of the last year's 1,749 commits (about 70%), fixes most of them directly on `master` with commits titled "Fixed #NNNN" (70 since June 1, 2026). Outside contributors submit pull requests with a short checklist ("my code compiles", "the feature works in-game"), and 114 were merged in the same period. Every push runs a GitHub Actions workflow that runs the unit tests and has a bot commit translation-bundle and class-mapping updates (59 bot commits since June). When enough work has built up, Anuken pushes a `v*` tag. That triggers a deployment workflow that builds the desktop and server jars and publishes the GitHub release. A burst of small patch releases usually follows as players find problems. So each iteration is short, lightly planned, and centered on one maintainer who integrates everyone else's work.



## AI Use Log: Build Demo and Applied Analysis

**Tool:** Claude Code (Anthropic, model Claude Opus 5), run in my terminal inside my Mindustry fork.
**Dates:** 2026-09-10 to 2026-09-11

| # | What I asked the AI to do | What it produced | How I used it / what I changed | How it was verified |
|---|---|---|---|---|
| 1 | Read the assignment and plan the work | A plan: I build and demo; AI gathers evidence and scaffolds the diagram | Chose "research + scaffold" first, then later asked for examples. | n/a |
| 2 | Compare the README's build instructions to the actual build scripts | Found the README's "JDK 17 only" claim, the missing Arc instructions, and the automatic sprite packing, with file and line references | Used as the "Documentation accuracy" table | Confirmed by my own build: `.\gradlew --version` showed Gradle ran on my JDK 24.0.2 |
| 3 | Gather project history (commits per month, authors, releases, CI workflows) | Git statistics, release dates from GitHub, and a description of the CI and release workflows | Used as evidence in the two iteration paragraphs | AI re-checked its numbers and corrected two (Anuken's share 69%, not 75%; 59 bot commits, not 92). I checked v160's date and wording on the GitHub releases page |
| 4 | Trace domain concepts to code for the representational gap | A table of 11 concepts with file:line locations and match ratings | Picked Player, Stock, and Wave for my table | AI spot-checked the key claims with code searches (no Wave class, SpawnBlock extends OverlayFloor). TODO(me): open WaveSpawner.java and CoreBlock.java myself before class |
| 5 | Draft the domain model | Mermaid diagram with 9 conceptual classes, committed in `/docs/domain-model.md` | I kept the classes AI suggested because they do a great job of explaining gameplay and keeping it simple. | Rendered in a browser to confirm the Mermaid syntax works |
| 6 | Draft the full wiki page (Build Notes + Parts 2–5) | A complete first draft | Build Notes use my own build facts (10-minute first build on 8/28, a few seconds after, the `gradlew` error I hit). TODO(me): list which paragraphs I rewrote in my own words | I built and ran the game myself. Numbers were re-verified (see #3) |
| 7 | Fix a rejected `git push` | Explained that my fork was 186 commits ahead from "Sync fork". Discarded line-ending-only changes, rebased my commit, and pushed | Commit `c8d23cb6d1` "A2: Add build notes and applied analysis" | `git status` shows my branch matches GitHub |

**What I did without AI:** built and ran Mindustry from source (first build 2026-08-28, ~10 minutes), ran the demo, recorded my timing and errors, reviewed and edited the draft, and published the wiki page.

**Reflection** The AI did a great job analyzing this codebase. It would have taken me much longer to actually go into the code and figure out exactly how each of these systems actually works to compare to my simple domain model.
