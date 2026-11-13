# A7: Automated Testing

Fork: [jaywilliams9999-sudo/Mindustry](https://github.com/jaywilliams9999-sudo/Mindustry)

| Commit | Link |
|---|---|
| A7-Tests: Characterize Administration, Schematics and TypeIO | [`ee0bbe97`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/ee0bbe9708) |
| A7-Red: Failing test for case-sensitive player search with color tags | [`f38a78ed`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/f38a78ed34) |
| A7-Green: Fix case-sensitive player search with color tags | [`f604f1da`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/f604f1da5a) |
| A7-Refactor: Clean up Administration.searchNames | [`11b68f66`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/11b68f6628) |
| Coverage before / after | [`61529a10`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/61529a10da) · [`d7b72e54`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/d7b72e54d0) |

---

## Part 1: Coverage Baseline

Mindustry has no coverage tooling. I added **JaCoCo 0.8.13** with an init script ([`docs/jacoco-init.gradle`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/jacoco-init.gradle)) so `build.gradle` is unchanged, and measured the `:core` classes while the `:tests` suite ran.

```
./gradlew --continue -I docs/jacoco-init.gradle tests:test
```

| Counter | Baseline ([`docs/coverage-before`](https://github.com/jaywilliams9999-sudo/Mindustry/tree/master/docs/coverage-before)) |
|---|---|
| **Line** | 27.0% (33,255 / 123,340) |
| **Branch** | 9.7% (6,861 / 70,738) |

JaCoCo measures both line coverage and branch coverage.

**Do I believe the number?** I do not fully believe the line coverage percentage reflects actual tested behavior. While 27.0% of lines are executed during the test suite, this metric is heavily inflated by classes initializing during the game's startup sequence. Evidence:
- `logic.LAccess` reports **100%** and `logic.LogicOp` **98%**, but no test checks them. They are enums whose code runs when the game loads its content, so every line "ran" without a single assertion verifying their behavior.
- `ItemModule` (38%) and `TypeIO` (28%) are mostly covered by the save-loading tests (`load77Save` and others), which only check that loading does not crash, without asserting specific application state.
- Branch coverage (9.7%) is far below line coverage (27.0%), revealing that most `if` statements and conditional logic paths are only ever executed down a single "happy path."

---

## Part 2: Characterization Tests

Commit [`A7-Tests`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/ee0bbe9708). 50 tests in `tests/src/test/java/`, all passing.

| Component | File | Normal | Boundary | Failure |
|---|---|---|---|---|
| `net.Administration`: bans, admins, whitelist, player search (the server's access-control layer) | `AdministrationTests` (24) | `isAdmin_whenPlayerWasMadeAdminWithSameUsid_returnsTrue`, `banPlayerIP_bansEveryPlayerWhoHasEverUsedThatIp` | `checkUuidChanges_atTheLimit_allowsButOneOverTheLimit_bansTheIp` (10 allowed, 11th bans), `isSubnetBanned_matchesAnyIpThatStartsWithTheBannedText` ("10.1" also bans 10.10.x.x) | `addNameBan_withInvalidRegex_throwsPatternSyntaxException`, `isAdmin_whenUsidDoesNotMatch_returnsFalse` |
| `game.Schematics`: saving, loading and rotating player blueprints | `SchematicsTests` (13) | `writeThenRead_keepsSizeNameBlocksPositionsRotationAndConfig`, `base64_roundTrip_…` | `read_128x128_isAcceptedBut129Wide_isRejected`, `read_emptySchematic_hasNoTiles`, `read_unknownBlockName_isDroppedFromTheSchematic` | `read_bytesWithoutHeader_throwsIOException`, `read_newerFormatVersion_throwsIOException`, `readBase64_withGarbageText_throwsRuntimeException` |
| `io.TypeIO` object serialization: every block config sent over the network or saved | `TypeIOObjectTests` (13) | `roundTrip_primitiveValues_comeBackEqual`, `roundTrip_content_returnsTheSameContentInstance` | `readObject_intSeqOf200_isAcceptedButOf201_isRejected`, `roundTrip_null_writesOneByteAndReadsNull` | `read_arrayNestedInsideObjectArray_isRejected`, `read_unknownTypeByte_throwsIllegalArgumentException`, `read_truncatedInput_throws` |

**No production code was changed to make these reachable.**

Surprising current behavior the tests pin down:
- `isAdmin(id, usid)` on an unknown player **creates a PlayerInfo record** (`isAdmin_forUnknownPlayer_returnsFalseButCreatesAPlayerRecord`).
- `Schematics.write` **adds `labels` and `contentMap` tags to the caller's schematic** (`write_addsLabelsAndContentMapTagsToTheSchematicPassedIn`).
- `TypeIO.writeObject` accepts arrays up to 1000 elements, but the default `readObject` rejects anything over 200, so data the game writes can fail to read back.
- The Javadoc on `Schematics.writeBase64` says output starts with `bXNjaAB`. That was format version 0; since version 1 it starts with `bXNjaAF`.

---

## Part 3: Red, Green, Refactor

**Defect:** `Administration.searchNames` (used by the server console `search` command, `ServerControl.java:1266`) did not find a player named `[red]B[blue]ob` when searching `Bob`, though `bob` worked.

```java
// before (Administration.java:437)
n.toLowerCase().contains(name.toLowerCase())                     // 1: lowercases both
|| Strings.stripColors(n).trim().toLowerCase().contains(name)    // 2: forgot to lowercase the search
```
The color tags break comparison 1, and the capital B breaks comparison 2.

**How I found it:** I discovered this defect by reading through the `searchNames` implementation while designing my characterization tests. I noticed an unhandled edge case in how the second boolean condition was chained: it stripped colors, trimmed, and lowercased the target name, but failed to lowercase the incoming search query. There was no matching open issue upstream; it was found purely through manual code inspection and asking, "What happens if a user searches with a capital letter against a colored name?"

**Red** ([`f38a78ed`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/f38a78ed34)): `searchNames_whenNameHasColorTagsAndSearchHasCapitals_stillFindsPlayer`. The lowercase assertion passes and the capital one fails, so it fails for the right reason. Output ([`docs/a7-red-failure.txt`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/a7-red-failure.txt)):
```
AdministrationTests > searchNames_whenNameHasColorTagsAndSearchHasCapitals_stillFindsPlayer() FAILED
    org.opentest4j.AssertionFailedError: search should ignore capitals, like it does without color tags ==> expected: <1> but was: <0>
```

**Green** ([`f604f1da`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/f604f1da5a)): one line, `.contains(name)` → `.contains(name.toLowerCase())`. Whole suite: **264 tests, 263 pass**. The one failure, `ModTestAllure`, downloads a third-party mod whose GitHub URL returns HTTP 404, and fails on unchanged code too ([`docs/a7-green-output.txt`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/a7-green-output.txt)).

**Refactor** ([`11b68f66`](https://github.com/jaywilliams9999-sudo/Mindustry/commit/11b68f6628)): lowercase the search text once instead of once per stored name, and move the two comparisons into a named helper `nameContains(playerName, lowercaseQuery)`. Test files unchanged; same 264/263 result.

---

## Part 4: What the Code Told Me

| Obstacle | Where | Principle violated | What I would introduce |
|---|---|---|---|
| Every test class must boot a whole headless game (`ApplicationTests.launchApplication()`) just to test a ban list or a serializer | `AdministrationTests`, `SchematicsTests`, `TypeIOObjectTests` setup | **Low Coupling** | Pass dependencies in instead of reading globals |
| **Constructor does real work:** `new Administration()` calls `load()`, which reads `Core.settings` (a file on disk) | `net/Administration.java:38-39, 513-529` | **Low Coupling**, **Protected Variations** | A `PlayerStore` interface passed to the constructor, with an in-memory version for tests |
| **Global static state:** `Core.settings`, `Vars.content`, `Groups.player`, `Events`. My tests have to clear settings keys before each test so they do not leak into each other | `Administration`, `TypeIO.readObject` (`content.getByID`), `Schematics.read` | **Low Coupling**, **Protected Variations** | Inject a `ContentProvider` / settings object; `Schematics.read` already has a `ContentMapper` hook that shows the idea |
| **Static config captured at class load:** `Config.antiSpam` defaults to the value of `headless` when the class is first loaded | `Administration.java:550, 563` | **Protected Variations** | Read the default when needed, or inject config |
| **Hidden clock:** kicks and UUID-change windows use `Time.millis()` directly | `Administration.java:46, 115, 297` | **Low Coupling** | A `Clock` parameter so tests can move time |
| **Queries with side effects:** `isAdmin`/`isIDBanned`/`getKickTime` create records; `Schematics.write` mutates its input | `Administration.getCreateInfo`, `Schematics.java:660, 670` | Command–Query Separation (**Information Expert** done badly: the query changes the data it reports on) | Read-only lookups that return a default without storing it |
| **Static utility class:** all of `TypeIO` and the IO half of `Schematics` are static, so nothing can be swapped in | `io/TypeIO.java`, `game/Schematics.java` | **Protected Variations** (no interface to vary behind) | An instance serializer behind an interface |

**Coverage before → after** ([`docs/coverage-after`](https://github.com/jaywilliams9999-sudo/Mindustry/tree/master/docs/coverage-after)):

| | Line | Branch |
|---|---|---|
| Whole project | 27.0% → **27.3%** | 9.7% → **10.0%** |
| `net.Administration` | 11% → 62% | 1% → 48% |
| `game.Schematics` | 15% → 35% | 11% → 24% |
| `io.TypeIO` | 28% → 39% | 24% → 37% |

**What the number does not tell you:** The overall coverage number does not tell you the *quality* of the assertions or highlight localized improvements. Even though three core classes are now much better tested (`Administration` went from 11% to 62%), the project-wide line coverage barely moved (27.0% to 27.3%). Conversely, as seen with `LAccess` sitting at 100% without a single assertion in the entire test suite, high line coverage only proves that a line was executed at some point, not that its behavior was meaningfully checked against expected outcomes.

**Worth reporting upstream?** The defect is real, and the fix is extremely simple (a one-line addition), so it would be a reasonable contribution. However, the practical impact is low: it only affects server operators using the console `search` command, and searching in full lowercase (like `bob`) still successfully returns results. Given the assignment's explicit guideline to avoid opening PRs upstream unless directly requested by the maintainers, I will leave this fix in my fork.

---

## Part 5: Write-Up

### What did testing this code tell you about how the project is built?
Testing this code revealed that the project heavily relies on tight coupling and global static state. Because central classes directly access globals like `Core.settings` and `Vars.content`, and constructors execute real I/O work, writing isolated unit tests is nearly impossible. I was forced to boot an entire headless game instance just to test a ban list and a serializer. This architectural style violates Low Coupling and Protected Variations, making the system difficult to test without side-effects bleeding between cases.

### What was the defect, how did you find it, and what was the smallest change that fixed it?
The defect was a bug in `Administration.searchNames` where searching for a player using capital letters would fail if the player's name contained color tags (e.g., searching "Bob" for "[red]B[blue]ob"). I found this while reading the source code to design characterization tests, noticing the fallback search condition failed to lowercase the incoming query string. The smallest change that fixed it was modifying one line in `Administration.java` to append `.toLowerCase()` to the search variable during the `contains` check (`.contains(name)` → `.contains(name.toLowerCase())`). 

### Where did the AI assistant help and where did it mislead you?
The AI wrote the tests and suggested boundary cases quickly, but it misled me by making logical assumptions instead of reading the source code. Examples include:
*   Its first `rotate_nonSquareSchematic` test asserted width and height stay the same. It failed because `rotate` actually swaps them on the last two lines (`Schematics.java:765-766`), which the AI had not read.
*   It blindly trusted the `writeBase64` Javadoc, assuming the output started with `bXNjaAB`. The test failed because the comment is stale; the format moved to version 1 and now starts with `bXNjaAF`.
*   Its initial refactor plan suggested removing a double `stripColors` call in `findByName`. This would have changed application behavior because `[[` acts as an escape in color markup, violating the core rule of a refactor.

### Which component would you least like to change without tests, and why?
I would least like to change `io.TypeIO` without tests. It handles low-level byte serialization and deserialization for nearly every block configuration sent over the network or saved to disk. Because it relies on magic byte markers and strict sequential reading, a single misaligned byte or unhandled array boundary (like the undocumented 200 vs 1000 element mismatch) could corrupt user save files or crash network synchronization. Maintaining exact backward compatibility here is critical, making it incredibly risky to touch blindly.

---

## Testing Evolution

The project began with 213 tests, which were predominantly whole-game integration tests rather than isolated unit tests. This resulted in a baseline project coverage of 27.0% for lines and 9.7% for branches. Critical backend classes were largely ignored; `Administration`, for example, sat at just 11% coverage. 

Through this assignment, I introduced 50 characterization tests and 1 regression test, aggressively targeting edge cases, error handling, and serialization formats. This bumped `Administration` line coverage to 62% and significantly characterized the volatile `Schematics` and `TypeIO` components. 

The logical next step for the project's evolution would be refactoring the codebase to use dependency injection (e.g., passing in a `ContentProvider` or an in-memory settings interface). This would untangle the logic from the global state, allowing developers to write fast, highly isolated tests without the overhead of booting the entire game engine.