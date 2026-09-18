# Requirements and Use Cases

**Project:** Mindustry, fork at https://github.com/jaywilliams9999-sudo/Mindustry
**Upstream:** https://github.com/Anuken/Mindustry

All file paths are relative to the repo root. Line numbers are from commit `c8d23cb6d1`.

---

## Part 1: Requirements (FURPS+)

| Category | Requirement | Evidence |
|---|---|---|
| **Functional** | The player must be able to unlock new blocks, units, and sectors by spending items in a tech tree. Items can be paid in installments: each payment is saved as partial progress until the full cost is met. | `core/src/mindustry/ui/dialogs/ResearchDialog.java:567-605` (`spend()` removes items, adds to `finishedRequirements`, and calls `unlock()` only when every requirement is complete). The tech tree itself is in `core/src/mindustry/content/SerpuloTechTree.java`. |
| **Usability** | The interface must adapt to the player's screen and input device. The UI can be scaled from 25% to 300%, keyboard controls can be remapped, and touch devices get an explicit "Research" button because they have no mouse hover. | `SettingsMenuDialog.java:435` (`uiscale` slider, 25-300), `ui/dialogs/KeybindDialog.java`, and `ResearchDialog.java:758` (`if(mobile && locked(node) ...)` adds the button on mobile only). |
| **Reliability** | The game must not lose the player's progress. It autosaves on a configurable interval, saves before every sector launch, and writes a crash log to disk when it fails. | `core/src/mindustry/game/Saves.java:219` (autosave when time exceeds `saveinterval`, default 60 s, `SettingsMenuDialog.java:374`). `PlanetDialog.java:1385-1392` saves before launching. `core/src/mindustry/net/CrashHandler.java:50` writes `crashes/crash_<time>.txt`. |
| **Performance** | Rendering speed must be controllable. The frame rate cap is configurable from 10 to 240 FPS (or unlimited), and sprites are packed into texture atlases at build time so the renderer can draw from a few large textures. | `SettingsMenuDialog.java:446` (`fpscap` slider, 10-245 where 245 = no limit). `desktop/build.gradle:68-71` makes `run` depend on `:tools:pack` (seen in my build: "Scheduling sprite packing."). |
| **Supportability** | The game must be translatable and extensible without changing its source code. All UI text lives in translation bundles, and players can load mods. | 36 files in `core/assets/bundles/` (`bundle_<locale>.properties`). `TRANSLATING.md` explains how to add one. Mod loading: `core/src/mindustry/mod/Mods.java` and `ui/dialogs/ModsDialog.java`. |
| **+ (Implementation constraint)** | The project must be built with Java 17 or newer. | `settings.gradle:1-3` throws "YOU MUST USE JAVA 17 OR ABOVE" on older JDKs. |
| **+ (Interfaces)** | The client must read the community server list and the mod list as JSON files hosted on GitHub, with a jsDelivr CDN mirror as a fallback. | `core/src/mindustry/Vars.java:89` (`serverJsonURLs`) and `Vars.java:91` (`modJsonURLs`). `JoinDialog.java:727` tries the next URL on failure. |
| **+ (Licensing)** | The source code is distributed under GPL-3.0. | `LICENSE` |

---

## Part 2: Actors

| Type | Actor | Who or what it is |
|---|---|---|
| **Primary** | Player | Any person that plays the game. This could be single player or multiplayer. |
| **Supporting** | GitHub | This is where everything is hosted. This includes the server list, mod list, and the repositories for the mods themselves. |
| **Offstage** | Mod Author | This is someone who has chosen to create mods for the game and post them on the community page so everyone can play them for free. The mod author never directly interacts with any player's game. |

---

## Part 3: Brief Use Cases

**Launch to Sector.** From the planet map, the Player selects an uncaptured sector next to one they already hold. The game shows a launch loadout (a core schematic and starting items) and checks that the launching sector has enough items. The Player confirms, and the items are removed from the source sector. After a launch animation the game generates or loads the new sector's map with the Player's core placed on it.
*Implemented in:* `ui/dialogs/PlanetDialog.java` (`playSelected()`), `ui/dialogs/LaunchLoadoutDialog.java`, `core/Control.java` (`playSector()`).

**Research Technology.** The Player opens the tech tree from the planet map or the pause menu and picks a locked node whose prerequisites are complete. The dialog shows the item cost and how many of each item the Player owns across all their sectors on that planet. The Player clicks the node, the items are taken, and once the full cost has been paid the block or unit is unlocked and becomes available to build.
*Implemented in:* `ui/dialogs/ResearchDialog.java` (`canSpend()`, `spend()`, `unlock()`).

**Install Mod from Browser.** The Player opens Mods, then the mod browser. The game downloads the mod list from GitHub and shows each mod with its description and star count. The Player selects a mod and clicks "Install". The game downloads the mod from its GitHub repository, installs it, and shows "Restart Required" so the mod loads on the next start (`ModsDialog.java:124`).
*Implemented in:* `ui/dialogs/ModBrowserDialog.java` (`getModList()`, the "Install" button at line 340), `ui/dialogs/ModsDialog.java` (`githubImportMod()`, line 526).

---

## Part 4: Fully-Dressed Use Cases

### Use Case 1: Launch to Sector

**Primary Actor:** Player

**Stakeholders and Interests:**
- *Player:* wants to expand to a new sector without losing progress, and wants the right items to arrive with the new core.
- *Mod Author:* wants modded sectors and loadouts to work through the same launch path (`SectorLaunchLoadoutEvent` is fired for mods to listen to, `PlanetDialog.java:1413`).

**Preconditions:** The Player has a campaign in progress and has captured at least one sector on the planet. The planet map (`PlanetDialog`) is open.

**Success Guarantee:** The launch items are removed from the source sector. The game was saved before leaving. The Player is playing the new sector, with a core placed on it.

**Main Success Scenario:**
1. Player clicks an uncaptured sector on the planet map.
2. System shows the sector's info panel with a "Launch" button (`PlanetDialog.java:1340`).
3. Player clicks "Launch".
4. System saves the current game (`PlanetDialog.java:1385-1392`).
5. System finds the neighboring captured sector to launch from (`findLauncher()`) and opens the launch loadout dialog, showing the core schematic, the launch cost, and the source sector's items (`PlanetDialog.java:1407`).
6. Player chooses a loadout and clicks "Launch" (`LaunchLoadoutDialog.java:150`).
7. System removes the loadout cost and launch resources from the source sector (`PlanetDialog.java:1410-1411`).
8. System plays the core launch animation (`renderer.showLaunch(core)`, `PlanetDialog.java:1428`).
9. System loads or generates the target sector's map and places the Player's core (`Control.java:436`, `playSector()`).
10. Player begins playing the new sector.

**Extensions:**
- 1a. The sector is locked (its preset needs research, or it is shielded or cannot be landed on) (`canSelect()`, `PlanetDialog.java:414`):
  1. System shows the button as "Locked" and disables it. The use case ends.
- 1b. The sector is already captured:
  1. System shows "Go" (or "Resume" if it is the current sector) instead of "Launch".
  2. Player clicks it, and System loads that sector without a loadout (`PlanetDialog.java:1449`). The use case ends.
- 4a. The save fails:
  1. System shows "Failed to save game!" and continues the launch (`PlanetDialog.java:1389`).
- 5a. No captured sector is close enough to launch from:
  1. If this is the planet's starting sector, System launches for free with the basic loadout (`PlanetDialog.java:1400-1403`) and continues at step 9.
  2. Otherwise System shows "No Launch Sector" and disables the button. The use case ends.
- 6a. The source sector does not have enough items for the loadout:
  1. System shows the missing items in red and keeps the "Launch" button disabled (`LaunchLoadoutDialog.java:91, 154`).
  2. Player picks a cheaper loadout or cancels.
- 8a. The "skip core animation" setting is on, or the Player has no core:
  1. System skips the animation and goes straight to step 9 (`PlanetDialog.java:1418`).

**Special Requirements:** Launch items must be removed exactly once, before the new sector loads.

**Implemented in:** `core/src/mindustry/ui/dialogs/PlanetDialog.java` (`selectSector()`, `canSelect()`, `playSelected()`), `ui/dialogs/LaunchLoadoutDialog.java`, `core/src/mindustry/core/Control.java` (`playSector()`).

---

### Use Case 2: Research Technology

**Primary Actor:** Player

**Stakeholders and Interests:**
- *Player:* wants to unlock new blocks and units, and wants items paid toward research to count even if the full cost can't be paid yet.
- *Mod Author:* wants modded content placed in the tech tree to unlock the same way (`ResearchEvent` is fired on unlock, `ResearchDialog.java:624`).

**Preconditions:** The Player is in a campaign (not a multiplayer client) and has at least one captured sector on the planet.

**Success Guarantee:** The items paid are removed from the Player's sectors, and progress is saved on the tech node. If the full cost was met, the content is unlocked and a `ResearchEvent` has fired.

**Main Success Scenario:**
1. Player opens the tech tree from the planet map or pause menu (`PlanetDialog.java:316`, `PausedDialog.java:140`).
2. System totals the items stored in every captured, non-frozen sector on the planet (`rebuildItems()`, `ResearchDialog.java:212-240`) and draws the tree.
3. Player hovers over a locked node.
4. System shows the node's name, the item cost, and how much the Player has of each item.
5. Player clicks the node.
6. System checks that the node is selectable and the Player owns at least one needed item (`canSpend()`, `ResearchDialog.java:551`).
7. System removes the items from the Player's sectors and adds them to the node's progress (`spend()`, `ResearchDialog.java:567-585`).
8. System unlocks the content and plays the unlock sound (`unlock()`, `ResearchDialog.java:608`).
9. System saves the node's progress and redraws the tree, showing the newly unlocked node and any children that are now reachable.

**Extensions:**
- 3a. The Player is on a mobile device:
  1. Player taps the node, and System shows the info panel with a "Research" button (`ResearchDialog.java:758`).
  2. Player taps "Research". Continue at step 6.
- 5a. The node's objectives are not complete (for example, "capture sector X" or "research parent first"):
  1. System shows the incomplete objectives with a red X and does not spend anything (`ResearchDialog.java:737-748`). The use case ends.
- 6a. The Player owns none of the required items:
  1. System colors the missing items red and does nothing on click. The use case ends.
- 7a. The Player owns only part of the cost:
  1. System takes what the Player has, saves it as progress, and shows "N% complete" (`ResearchDialog.java:680-695`).
  2. The node stays locked. Skip step 8 and continue at step 9.
- 5b. The Player is a client in a multiplayer game:
  1. System does not attach a click handler, so nothing happens (`if(!net.client())`, `ResearchDialog.java:462`). Only the host can research.

**Implemented in:** `core/src/mindustry/ui/dialogs/ResearchDialog.java` (`rebuildItems()`, `canSpend()`, `spend()`, `unlock()`), `core/src/mindustry/content/TechTree.java`.

---

### Use Case 3: Join Multiplayer Game

**Primary Actor:** Player

**Stakeholders and Interests:**
- *Player:* wants to find a server and join quickly, and wants a clear reason if joining fails.
- *Server administrator:* wants to block banned players, players with the wrong version or mods, and players above the player limit.
- *GitHub (supporting):* hosts the community server list the game downloads.

**Preconditions:** The Player has set a player name. The server is running, reachable, and accepts the Player's build type (an official server for an official client, or a server built from the same source for a source build).

**Success Guarantee:** The Player is connected, the server's map is loaded, and the Player is in the game as a player on the server.

**Main Success Scenario:**
1. Player opens "Play → Join Game".
2. System downloads the community server list from GitHub, caches it to a file, and pings each server to show its name, map, player count, and version (`JoinDialog.java:701-760`).
3. Player clicks a server.
4. System checks that the server's version matches the game's version (`safeConnect()`, `JoinDialog.java:674`).
5. System shows "Connecting..." and opens a connection (`JoinDialog.java:625-650`).
6. System sends a `ConnectPacket` with the Player's name, color, locale, mod list, and unique ID (`NetClient.java:105-123`).
7. Server validates the Player (bans, player limit, mods, name, version) and sends the world data (`NetServer.java:158-337`).
8. System loads the world from the stream and confirms the connection (`NetClient.java:149-154`, `finishConnecting()` at line 697).
9. Player is in the game and can play.

**Extensions:**
- 2a. GitHub cannot be reached:
  1. System tries the jsDelivr mirror (`JoinDialog.java:727`).
  2. If that also fails, System uses the server list cached from the last successful fetch (`JoinDialog.java:705-710`).
- 3a. Player's name is empty:
  1. System shows "Pick a player name first." and does not connect (`JoinDialog.java:626-628`).
- 4a. Server version is different:
  1. System shows "client outdated" or "server outdated" with both build numbers and does not connect (`JoinDialog.java:675-677`).
- 7a. Server rejects the Player (banned, full, name in use, whitelist):
  1. Server kicks with a `KickReason` (`NetServer.java:175-270`).
  2. System disconnects and shows the reason (`NetClient.java:415-429`).
- 7b. The Player's mods don't match the server's:
  1. Server kicks with an "Incompatible mods!" message listing the missing and unnecessary mods (`NetServer.java:210-225`).
- 7c. The Player is running a custom (source-built) client and the server is an official build:
  1. Server kicks with `KickReason.customClient` unless the server admin allows custom clients (`NetServer.java:239-240`, `Administration.allowsCustomClients()`).
  2. System shows "This server does not support custom builds. Download an official version." (`bundle.properties:268`). The use case ends.
  3. *Note:* a source build has `Version.build = -1` (`Version.java:51-54`), so it skips the client-side version check in step 4 and is only rejected here, by the server. I tested this path myself by building from source. A server built from the same source (`gradlew server:run`) accepts the client, because the check only applies when the server's own build is not -1.
- 5a. Player clicks "Cancel" while connecting:
  1. System disconnects quietly and returns to the server list (`JoinDialog.java:633-636`).

**Implemented in:** `core/src/mindustry/ui/dialogs/JoinDialog.java`, `core/src/mindustry/core/NetClient.java`, `core/src/mindustry/core/NetServer.java`, `core/src/mindustry/net/Net.java`.

---

## Part 5: Use Case Diagram

Source: [`docs/use-case-diagram.puml`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/use-case-diagram.puml)

![Use case diagram](https://raw.githubusercontent.com/jaywilliams9999-sudo/Mindustry/master/docs/use-case-diagram.png)

The Player is associated with all four use cases. GitHub supports Join Multiplayer Game (server list) and Install Mod from Browser (mod list and downloads). The Mod Author is offstage, so it has no association line. It is linked to Install Mod from Browser only through a note.


## AI Use Log: Requirements and Use Cases

**Tool:** Claude Code (Anthropic, model Claude Opus 5), run in my terminal inside my Mindustry fork.
**Dates:** 2026-09-17

| # | What I asked the AI to do | What it produced | How I used it / what I changed | How it was verified |
|---|---|---|---|---|
| 1 | Read the assignment and find code evidence for FURPS+ requirements | 8 requirements (F, U, R, P, S, plus 3 "+") with file:line evidence | Kept all 8 because each one cites real code or config. The Performance row uses my own build output ("Scheduling sprite packing.") |  AI re-opened every cited line with `sed -n` and fixed 3 wrong line numbers (ResearchDialog 621→624, 467→462, NetServer 340→337) |
| 2 | Propose actors and use cases drawn from real features | Player / GitHub / Mod Author. Use cases: Launch to Sector, Research Technology, Join Multiplayer Game, Install Mod from Browser | Kept the actors and use cases. Rewrote the three actor sentences in my own words |  Each use case was traced to its code (`PlanetDialog.playSelected()`, `ResearchDialog.spend()`, `JoinDialog.connect()` + `NetServer` ConnectPacket handler, `ModsDialog.githubImportMod()`). GitHub was confirmed as a real supporting actor by the URLs in `Vars.java:87-91` |
| 3 | Draft the three fully-dressed use cases | Steps and extensions, each tied to a line of code | Kept the structure. Extension 7c of Join Multiplayer Game came from my own failed join (see row 5) |  **Caught AI mistakes:** the draft quoted UI text that doesn't exist ("Add" instead of "Install", "You must choose a name" instead of "Pick a player name first.", "No launch candidate" instead of "No Launch Sector"). Fixed by checking `core/assets/bundles/bundle.properties`. I ran all three fully-dressed use cases in the game myself: launched to a new sector, researched a technology, and joined a multiplayer game (row 5) |
| 4 | Draw the use case diagram | `docs/use-case-diagram.puml`, rendered to `docs/use-case-diagram.png` with PlantUML 1.2024.7 | Used as-is on the wiki page. Mod Author is linked with a note, not a line, because an offstage actor never interacts with the system |  Rendered it and checked the system boundary, all 3 actors, and all 4 use cases |
| 5 | Explain why I couldn't join any server with my source build | Traced it to `NetServer.java:239-240` (official servers kick custom builds, `Version.build = -1`) and suggested hosting a local server with `gradlew server:run` | Added extension 7c to Join Multiplayer Game and changed its precondition | I got the kick myself when joining an official server. Joined `localhost` successfully on 2026-09-17 using a server started with `.\gradlew server:run` |

**What I did without AI:** rewrote the three actor descriptions in my own words, launched to a sector and researched a technology in the running game to check those use cases, tried to join an official server and got the custom-build kick, tested joining my own server on `localhost`, reviewed the draft, and published the wiki page.

**Reflection:** The model found where each feature lives in the code surprisingly fast. It quoted some stuff in the UI that did not actually exist in the game, which we caught by checking the game's text files, and then I confirmed the rest by playing. The most interesting thing my model missed is being able to join servers without an official build. In order to join a server, I had to host it myself and then join.

