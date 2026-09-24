# SSDs and Operation Contracts

**Project:** Mindustry, fork at https://github.com/jaywilliams9999-sudo/Mindustry
**Use cases:** [Requirements and Use Cases](Requirements-and-Use-Cases)
**Diagram source:** [`docs/`](https://github.com/jaywilliams9999-sudo/Mindustry/tree/master/docs) (`domain-model.md`, `ssd-*.mmd`)

---

## Part 1: Tighten the Domain Model

### Noun phrase analysis

UC1 = Launch to Sector, UC2 = Research Technology, UC3 = Join Multiplayer Game.

| Noun phrase | Found in | Decision | Why |
|---|---|---|---|
| player | UC1 step 1, UC3 step 6 | Conceptual class (Player) | The in-game player fights for a Team and connects to a Server |
| campaign | UC1 preconditions | Neither | The overall game mode, not a thing inside it. Sectors and Planets already capture it |
| planet | UC1 preconditions, UC2 step 2 | Conceptual class (Planet) | A real world in the game that is divided into sectors and has its own tech tree |
| planet map | UC1 step 1 | Neither | The screen that shows the planet (user interface) |
| sector | UC1 steps 1, 5, 9 | Conceptual class (Sector) | A region with its own map, items, and captured state |
| info panel | UC1 step 2 | Neither | User interface |
| "Launch" button | UC1 steps 2, 3 | Neither | User interface |
| game (save) | UC1 step 4 | Neither | Saving is a technical service, not a domain concept |
| neighboring sector | UC1 step 5 | Association (Sector *is next to* Sector) | Describes how two Sectors relate, not a new thing |
| captured | UC1 step 5, UC2 step 2 | Attribute of Sector (`captured`) | A yes/no fact about a sector |
| locked | UC1 extension 1a | Attribute of Sector (`locked`) | A yes/no fact about a sector |
| launch loadout dialog | UC1 step 5 | Neither | User interface |
| loadout | UC1 step 6 | Conceptual class (Loadout) | The package of core plus starting items sent to a new sector |
| core schematic | UC1 step 5 | Attribute of Loadout (`coreType`) | Names which kind of core the loadout carries |
| launch cost | UC1 step 5 | Conceptual class (ItemCost) | A quantity of a specific Resource, so more than a single number |
| launch resources | UC1 step 7 | Part of Loadout (ItemCost) | Extra items the loadout brings, priced the same way |
| items | UC1 step 5, UC2 step 2 | Conceptual class (Stock) | An amount of a Resource held in a Sector |
| source sector | UC1 steps 5, 7 | Association (Sector *was launched from* Sector) | A role a Sector plays, not a new class |
| launch animation | UC1 step 8 | Neither | Visual effect |
| map | UC1 step 9, UC3 step 2 | Conceptual class (Map) | The terrain a Sector or a Server's game is played on |
| core | UC1 step 9 | Conceptual class (Core) | Already in the model as a kind of Structure |
| tech tree | UC2 step 1 | Association (Technology *requires* Technology) | The tree is just Technologies linked to their prerequisites |
| node | UC2 steps 3, 5 | Conceptual class (Technology) | A block or unit that can be researched. "Node" is the code's word for it |
| item cost | UC2 step 4 | Conceptual class (ResearchCost) | A Resource and an amount, plus how much has been paid so far |
| progress | UC2 steps 7, 9 | Attribute of ResearchCost (`amountPaid`) | A number |
| objectives | UC2 extension 5a | Conceptual class (Objective) | Conditions such as "capture sector X" that must be complete first |
| unlock sound | UC2 step 8 | Neither | Audio effect |
| content (block or unit) | UC2 step 8 | Attribute of Technology (`unlocked`) | For this use case, only *whether* it is unlocked matters |
| server list | UC3 step 2 | Neither | A downloaded list of Servers, just a collection |
| server | UC3 step 3 | Conceptual class (Server) | A game other players join, with its own map, rules, and player limit |
| player count | UC3 step 2 | Neither (derived) | Counted from the Players connected to the Server |
| version | UC3 step 4 | Attribute of Server (`version`) and Player (`gameVersion`) | A build number |
| connection | UC3 step 5 | Association (Player *is connected to* Server) | Describes a link between Player and Server |
| ConnectPacket | UC3 step 6 | Neither | Network message (software) |
| name, color, locale | UC3 step 6 | Attributes of Player | Text and color values |
| mod list | UC3 step 6 | Conceptual class (Mod) | A mod has a name and version and must match the server's mods |
| ban, player limit | UC3 step 7 | Attribute of Server (`playerLimit`). Bans are left out | Player limit is a number. Bans only matter in an extension |

### Updated domain model

Source: [`docs/domain-model.md`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/domain-model.md)

```mermaid
classDiagram
    class Team {
        name
        color
    }
    class Player {
        name
        color
        gameVersion
        admin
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
    class Planet {
        name
    }
    class Sector {
        name
        captured
        locked
        threat
    }
    class Map {
        name
    }
    class Loadout {
        coreType
    }
    class ItemCost {
        amount
    }
    class Technology {
        name
        unlocked
    }
    class ResearchCost {
        amount
        amountPaid
    }
    class Objective {
        description
        complete
    }
    class Server {
        name
        address
        version
        playerLimit
    }
    class Mod {
        name
        version
    }

    Structure <|-- Core

    Team "1" -- "0..*" Player : fights for
    Player "0..1" -- "0..1" Unit : controls
    Team "1" -- "0..*" Unit : commands
    Team "1" -- "0..*" Structure : owns
    Structure "0..*" -- "1..*" Resource : costs
    Stock "0..*" -- "1" Resource : amount of
    Team "1" -- "0..*" Wave : sends
    Wave "0..1" -- "0..*" Unit : spawns
    Wave "0..*" -- "1..*" SpawnPoint : enters at

    Planet "1" -- "1..*" Sector : divided into
    Sector "0..*" -- "0..*" Sector : is next to
    Sector "0..*" -- "0..1" Sector : was launched from
    Sector "1" -- "1" Map : has terrain
    Sector "1" -- "0..*" Structure : contains
    Sector "1" -- "0..*" Stock : holds
    Team "1" -- "0..*" Sector : has captured

    Loadout "0..*" -- "1..*" ItemCost : costs
    ItemCost "0..*" -- "1" Resource : amount of

    Planet "1" -- "1..*" Technology : has tech tree of
    Technology "0..*" -- "0..1" Technology : requires
    Technology "1" -- "0..*" ResearchCost : costs
    ResearchCost "0..*" -- "1" Resource : amount of
    Technology "1" -- "0..*" Objective : requires

    Server "0..*" -- "1" Map : is running
    Player "0..*" -- "0..1" Server : is connected to
    Player "0..*" -- "0..*" Mod : has installed
    Server "0..*" -- "0..*" Mod : requires
```

### What changed and why

While the A2 model focused only on the battle phase with classes like Team, Unit, Structure, and Wave, the A1b use cases expand into the campaign and multiplayer. This added 10 new classes: Planet, Sector, Map, Loadout, ItemCost, Technology, ResearchCost, Objective, Server, and Mod. To account for research systems that total items across multiple areas, the Stock entity was moved so that Sector "holds" Stock rather than it being "held in" Core, and the "Team stockpiles Stock" relationship was removed. Several attributes were also updated; the Player class gained color, gameVersion, and admin based on the join contract, while ResearchCost.amountPaid was added to satisfy the FURPS+ functional requirement allowing research to be done partially/incrementally by the player. Also, the game remembers which sector each launch came from, so I added a relationship showing that a Sector 'was launched from' another Sector. Finally, purely implementation-focused UI elements like dialogs, buttons, animations, and sounds, alongside network nouns such as ConnectPacket, were deliberately rejected from the domain model.

---

## Part 2: System Sequence Diagrams

Each SSD shows the main success scenario only, with Mindustry as one black box.

### SSD 1: Launch to Sector

Source: [`docs/ssd-launch-to-sector.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/ssd-launch-to-sector.mmd)

```mermaid
sequenceDiagram
    actor Player
    participant S as :MindustrySystem
    Player->>S: selectSector(sectorId)
    S-->>Player: sector info, launch availability
    Player->>S: requestLaunch(targetSectorId)
    S-->>Player: source sector, loadouts, launch cost, source items
    Player->>S: confirmLaunch(loadoutId)
    S-->>Player: target sector map with Player's core
```

| Event | Use case steps |
|---|---|
| `selectSector(sectorId)` | 1–2 |
| `requestLaunch(targetSectorId)` | 3–5 (save and finding the source sector happen inside the system) |
| `confirmLaunch(loadoutId)` | 6–10 |

### SSD 2: Research Technology

Source: [`docs/ssd-research-technology.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/ssd-research-technology.mmd)

```mermaid
sequenceDiagram
    actor Player
    participant S as :MindustrySystem
    Player->>S: openTechTree(planetId)
    S-->>Player: tech tree, items owned across captured sectors
    loop more technologies to inspect
        Player->>S: inspectTechnology(technologyId)
        S-->>Player: name, item cost, amount owned of each item
    end
    Player->>S: research(technologyId)
    S-->>Player: research progress, unlocked status
```

| Event | Use case steps |
|---|---|
| `openTechTree(planetId)` | 1–2 |
| `inspectTechnology(technologyId)` | 3–4 (the Player can hover over several nodes before choosing) |
| `research(technologyId)` | 5–9 |

### SSD 3: Join Multiplayer Game

Source: [`docs/ssd-join-multiplayer-game.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/ssd-join-multiplayer-game.mmd)

```mermaid
sequenceDiagram
    actor Player
    participant S as :MindustrySystem
    Player->>S: openServerBrowser()
    S-->>Player: servers (name, map, player count, version)
    Player->>S: joinServer(serverAddress)
    S-->>Player: server's map, connection confirmed
```

| Event | Use case steps |
|---|---|
| `openServerBrowser()` | 1–2 |
| `joinServer(serverAddress)` | 3–9 (version check, connect, and the server's validation all happen inside the system) |

The server the Player joins is also Mindustry, so it is inside the black box. GitHub (a supporting actor) is left out because an SSD shows only the primary actor and the system.

---

## Part 3: Operation Contracts

### Contract CO1: confirmLaunch

**Operation:** `confirmLaunch(loadoutId: LoadoutID)`

**Cross-references:** Use case Launch to Sector

**Preconditions:**
- A launch is in progress for a target Sector that is not captured and not locked.
- A source Sector exists that the Team has captured and that is next to the target Sector.
- A Loadout with loadoutId exists.
- For every ItemCost of the Loadout, the source Sector holds a Stock of that Resource with quantity ≥ ItemCost.amount.

**Postconditions:**
- For every ItemCost of the Loadout, the source Sector's Stock.quantity of that Resource was set to its old value minus ItemCost.amount.
- A Core instance was created.
- Core.storageCapacity was set to the capacity of the Loadout's coreType.
- The Core was associated with the target Sector (*contains*).
- The Core was associated with the Player's Team (*owns*).
- The target Sector was associated with the source Sector (*was launched from*).

*Code:* `PlanetDialog.java:1410-1411` (`from.removeItems(...)`), `Control.java:577` (`sector.info.origin = origin`).

### Contract CO2: research

**Operation:** `research(technologyId: TechnologyID)`

**Cross-references:** Use case Research Technology

**Preconditions:**
- A Technology with technologyId exists on the Planet, and Technology.unlocked is false.
- The Technology it *requires* has unlocked = true, and every Objective it requires has complete = true.
- For at least one ResearchCost of the Technology with amountPaid < amount, the Sectors the Team has captured on the Planet hold a Stock of that Resource with quantity > 0.

**Postconditions:**
- For each ResearchCost associated with the Technology, ResearchCost.amountPaid was set to its old value plus the amount taken, where the amount taken is the smaller of (amount − amountPaid) and the quantity of that Resource the Team's captured Sectors on the Planet hold.
- For each ResearchCost, the Stock.quantity of that Resource held in the Team's captured Sectors on the Planet was set to its old value minus the amount taken.
- If every ResearchCost associated with the Technology has amountPaid equal to amount, Technology.unlocked was set to true.

*Code:* `ResearchDialog.java:567-605` (`spend()`), `ResearchDialog.java:608` (`unlock()`).

### Contract CO3: joinServer

**Operation:** `joinServer(serverAddress: Address)`

**Cross-references:** Use case Join Multiplayer Game

**Preconditions:**
- A Server with Server.address = serverAddress exists and is reachable.
- The Player has a non-empty name.
- Server.version equals the Player's gameVersion (or both are source builds).
- The Mods the Player has installed match the Mods the Server requires.
- The number of Players connected to the Server is less than Server.playerLimit.

**Postconditions:**
- A Player instance was created on the Server.
- Player.name and Player.color were set to the values the joining Player chose.
- Player.admin was set to true if the Player is on the Server's admin list, otherwise false.
- The Player was associated with the Server (*is connected to*).
- The Player was associated with a Team (*fights for*), chosen by the Server.

*Code:* `NetServer.java:291-318` (`Player.create()`, `player.name = ...`, `player.team(assignTeam(player))`), `NetServer.java:1000` (`player.add()` in `connectConfirm`).

---

## AI Use Log

See [A2b AI Use Log](A2b-AI-Use-Log).
