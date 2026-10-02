# Logical Architecture

**Project:** Mindustry, fork at https://github.com/jaywilliams9999-sudo/Mindustry
**Builds on:** [SSDs and Operation Contracts](SSDs-and-Operation-Contracts)
**Diagram source:** [`docs/`](https://github.com/jaywilliams9999-sudo/Mindustry/tree/master/docs) (`logical-architecture.mmd`, `sd-research-technology.mmd`, `sd-confirm-launch.mmd`)

---

## Part 1: Architectural Style

Mindustry is a **hybrid**: it is layered at the module level, loosely layered inside `core`, and it also uses client-server and event-driven styles. At the top level, `settings.gradle` includes `desktop`, `server`, `android`, `ios`, `core`, `annotations`, `tools`, and `tests`. In `build.gradle` every platform module depends on core (`project(":desktop")` → `implementation project(":core")`, and the same for `server`, `tools`, and `tests`), and core never depends on them. That is a clean layer: platform launchers on top, shared game code below, and the Arc framework (`arc.*`) at the bottom. Inside `core/src/mindustry`, though, the 20 packages are named after features (`world`, `entities`, `ui`, `input`, `net`, `io`), not after layers, so I measured the imports between them. The main direction fits a layered design: `ui` imports `game` (31 files), `world` (11), and `core` (23), and `core` holds the application objects (`Control`, `Logic`, `World`, `NetServer`, `NetClient`). But the dependencies also run upward: `world` imports `mindustry.ui` in 53 files and `mindustry.input` in 9, and `core/Control.java` imports `mindustry.ui`. Two other styles run through the same code. It is **client-server**, because `core/NetServer.java` and `core/NetClient.java` exchange `@Remote`-annotated calls (17 and 32 of them, plus 36 in `input/InputHandler.java`) over `net/Net.java`. It is also **event-driven**, because subsystems talk through `arc.Events`, with 169 `Events.fire(...)` calls and 181 `Events.on/run(...)` listeners (12 listener files are in `ui`). Finally, `Vars.java` works as a global service locator. `import static mindustry.Vars.*;` appears in 339 of the 823 files in core, so any class can reach `ui`, `world`, `net`, or `control` directly, and that is what lets the layer rules be bypassed.

---

## Part 2: Logical Architecture Diagram

Source: [`docs/logical-architecture.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/logical-architecture.mmd)

Solid black arrows are the intended dependency direction (top to bottom). Dashed red arrows are measured imports that point the wrong way.

```mermaid
flowchart TB
    subgraph PLAT["Platform layer (Gradle modules)"]
        direction LR
        desktop["desktop<br/>DesktopLauncher, steam.SNet"]
        server["server<br/>ServerLauncher, ServerControl"]
        android["android<br/>AndroidLauncher"]
        ios["ios<br/>IOSLauncher"]
    end

    subgraph PRES["Presentation layer (core/src/mindustry)"]
        direction LR
        ui["ui<br/>dialogs.ResearchDialog, dialogs.PlanetDialog,<br/>dialogs.LaunchLoadoutDialog, fragments.*"]
        input["input<br/>InputHandler, DesktopInput, MobileInput"]
        graphics["graphics<br/>Pal, MinimapRenderer, BlockRenderer"]
        editor["editor<br/>MapEditor, MapEditorDialog"]
    end

    subgraph APP["Application layer: mindustry.core"]
        direction LR
        core["core<br/>ClientLauncher, Control, Logic, World,<br/>NetServer, NetClient, UI, Renderer"]
    end

    subgraph DOM["Domain layer"]
        direction LR
        world["world<br/>Block, Tile, Build, blocks.*"]
        entities["entities<br/>comp.BuildingComp, comp.UnitComp"]
        type["type<br/>Sector, Planet, UnitType, ItemSeq"]
        content["content<br/>TechTree, Blocks, Items, Planets"]
        game["game<br/>Team, Rules, Universe, EventType, Schematic"]
        ctype["ctype<br/>UnlockableContent, Content"]
        other["logic, ai, maps"]
    end

    subgraph SVC["Technical services layer"]
        direction LR
        io["io<br/>SaveIO, TypeIO"]
        net["net<br/>Net, Net.NetProvider, ArcNetProvider"]
        mod["mod<br/>Mods, ContentParser"]
        misc["audio, async, service"]
    end

    subgraph FW["Framework (external library)"]
        arc["Arc<br/>arc.Core, arc.Events, arc.scene, arc.graphics"]
    end

    vars(["Vars<br/>global service locator<br/>import static mindustry.Vars.*<br/>in 339 of 823 files"])

    PLAT --> PRES
    PLAT --> APP
    PRES --> APP
    PRES --> DOM
    APP --> DOM
    APP --> SVC
    DOM --> SVC
    SVC --> FW
    DOM --> FW
    PRES --> FW

    world -. "violation: 53 files import mindustry.ui" .-> ui
    world -. "violation: 9 files import mindustry.input" .-> input
    core -. "violation: Control, UI import mindustry.ui" .-> ui

    PRES ~~~ vars
    vars ~~~ DOM

    linkStyle 10,11,12 stroke:#d33,stroke-width:2px,stroke-dasharray:6 4
```

**How the layers were assigned.** I counted `import mindustry.<pkg>` lines between every pair of packages in `core/src/mindustry`. A package went in a lower layer when most of its imports point at the packages placed below it. For example, `world` mostly imports `entities` (103 files), `type` (102), and `content` (66). `io` and `net` serialize domain objects (for example, `io` imports `world` in 8 files), which is normal for a persistence or transport service and is not drawn as a violation.

---

## Part 3: Interaction Diagrams

### Diagram 1: `research(technologyId)`, which expands SSD 2

Source: [`docs/sd-research-technology.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/sd-research-technology.mmd)

Last week, `research(technologyId)` went into `:MindustrySystem` as one black box (SSD 2, contract CO2). This is what happens inside. All participants are in `core/src/mindustry`: `ui/dialogs/ResearchDialog.java` (inner class `View` and the anonymous `ItemSeq` in `rebuildItems()`), `type/Sector.java`, `content/TechTree.java` (`TechNode`), and `ctype/UnlockableContent.java`.

```mermaid
sequenceDiagram
    actor Player
    participant V as :ResearchDialog.View
    participant IS as items :ItemSeq<br/>(anonymous subclass in<br/>ResearchDialog.rebuildItems)
    participant S as :Sector
    participant TN as node :TechNode
    participant UC as node.content :UnlockableContent
    participant EV as Events (arc.Events)
    participant ST as Core.settings :Settings

    Player->>V: research(technologyId) [click on node button]
    V->>V: canSpend(node)
    alt net.client() or nothing affordable
        V-->>Player: button disabled, nothing happens
    else can spend
        V->>V: spend(node)
        loop for each requirement i of node.requirements
            V->>IS: get(req.item)
            IS-->>V: amount owned across captured sectors
            Note over V: used = min(req.amount - finishedRequirements[i].amount, owned)
            V->>IS: remove(req.item, used)
            IS->>IS: add(item, -used)
            loop each cached Sector except the one being played
                IS->>S: removeItem(item, toRemove)
                S->>S: addItems(seq) then saveInfo()
            end
            opt items still owed and a sector is being played
                IS->>S: removeItem(item, toRemove) [current sector]
            end
            V->>V: finishedRequirements[i].amount += used
        end
        alt every requirement complete
            V->>V: unlock(node)
            V->>UC: unlock()
            UC->>ST: put(name + "-unlocked", true)
            UC->>EV: fire(new UnlockEvent(this))
            loop each parent TechNode
                V->>UC: parent.content.unlock()
            end
            V->>EV: fire(new ResearchEvent(node.content))
        end
        V->>TN: save()
        TN->>ST: put("req-" + content.name + "-" + item.name, amount)
        V->>V: rebuild(shine), itemDisplay.rebuild(items, usedShine)
        V-->>Player: research progress, unlocked status
    end
```

How it maps to contract CO2:

| CO2 postcondition | Message in the diagram | Code |
|---|---|---|
| ResearchCost.amountPaid set to old + amount taken | `finishedRequirements[i].amount += used` | `ResearchDialog.java:582` |
| Stock.quantity in captured Sectors reduced | `items.remove(...)` → `Sector.removeItem(...)` | `ResearchDialog.java:248-292`, `Sector.java:213` |
| Technology.unlocked set to true if all paid | `unlock(node)` → `UnlockableContent.unlock()` | `ResearchDialog.java:595-596, 608-614`, `UnlockableContent.java:251` |

### Diagram 2: `confirmLaunch(loadoutId)`, which expands SSD 1

Source: [`docs/sd-confirm-launch.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/sd-confirm-launch.mmd)

This operation goes through more layers: from `ui` (`LaunchLoadoutDialog`, `PlanetDialog`), through `game` (`Universe`, `Schematic`) and `type` (`Sector`), into the application layer (`Control`, `UI`, `World`, `Logic`) and `game/Saves`.

```mermaid
sequenceDiagram
    actor Player
    participant LD as :LaunchLoadoutDialog
    participant PD as :PlanetDialog
    participant U as universe :Universe
    participant SC as loadout :Schematic
    participant FROM as from :Sector
    participant EV as Events (arc.Events)
    participant C as control :Control
    participant UI as ui :UI
    participant W as world :World
    participant L as logic :Logic
    participant SV as control.saves :Saves

    Player->>LD: confirmLaunch(loadoutId) [click "Launch"]
    LD->>PD: confirm.run() [lambda passed to loadouts.show(...)]
    PD->>U: getLastLoadout()
    U-->>PD: loadout
    PD->>SC: requirements()
    SC-->>PD: ItemSeq cost
    PD->>FROM: removeItems(loadout.requirements())
    PD->>U: getLaunchResources()
    U-->>PD: ItemSeq extra
    PD->>FROM: removeItems(extra)
    PD->>EV: fire(new SectorLaunchLoadoutEvent(sector, from, loadout))
    alt no core or "skipcoreanimation" setting is on
        PD->>C: playSector(from, sector)
    else play launch animation first
        PD->>PD: hide(), renderer.showLaunch(core)
        PD->>C: playSector(from, sector) [after launchDuration]
    end
    C->>UI: loadAnd(Runnable)
    UI-->>C: runs the Runnable after the loading screen shows
    alt sector has no save (first landing)
        C->>C: playNewSector(origin, sector, reloader)
        C->>W: loadSector(sector, params)
        W->>W: setSectorRules(), planet generator places tiles and core
        Note over C: sector.info.origin = origin
        C->>EV: fire(new RulesLoadEvent(state.rules))
        C->>L: play()
        L->>EV: fire(new PlayEvent())
        C->>SV: saveSector(sector)
        C->>EV: fire(new SectorLaunchEvent(sector))
    else sector already has a save
        C->>C: slot.load(world.makeSectorContext(sector))
    end
    C-->>Player: target sector map with Player's core
```

Code: `LaunchLoadoutDialog.java:150-153`, `PlanetDialog.java:1404-1421`, `Control.java:436-447, 563-564, 573-591`, `World.java:265`, `Logic.java:269`.

---

## Part 4: Architectural Concern: the domain layer depends on the UI

`world/Block.java` is the base class for every building in the game. It belongs in the domain layer, yet it imports the presentation layer and builds UI widgets itself:

```java
// core/src/mindustry/world/Block.java
27:  import mindustry.input.InputHandler.*;
31:  import mindustry.ui.*;

542:     Font font = Fonts.outline;                       // drawPlaceText()

706: public void setBars(){
707:     addBar("health", entity -> new Bar("stat.health", Pal.health, entity::healthf).blink(Color.white));
         ...
714:         () -> buffered ? Core.bundle.format("bar.poweramount", ... UI.formatAmount(...)) :
```

`Bar` and `Fonts` live in `mindustry.ui`, and `UI` is the class behind the global `Vars.ui`. This is not a one-off: 53 files in `world/` import `mindustry.ui` and 9 import `mindustry.input`, and `world/` has 18 files that check `headless` to avoid running UI code on the dedicated server.

**What it costs:**

When a domain class directly constructs UI elements, it tightly couples core game rules to the presentation layer, making the domain significantly harder to test in isolation. This coupling forces headless environments like dedicated servers to carry unnecessary graphical dependencies and rely on fragile headless conditional checks to avoid runtime crashes. Ultimately, it degrades maintainability by violating the separation of concerns—a simple visual update to a health bar or font should never require modifying foundational game entities.

---

## Part 5: GRASP in the Project

### Applied well #1: Information Expert, `UnlockableContent.unlock()`

```java
// core/src/mindustry/ctype/UnlockableContent.java:251
public void unlock(){
    if(!unlocked && !alwaysUnlocked){
        unlocked = true;
        Core.settings.put(name + "-unlocked", true);

        onUnlock();
        Events.fire(new UnlockEvent(this));
    }
}
```

`UnlockableContent` owns the `unlocked` and `alwaysUnlocked` fields, so it is the expert on whether it can be unlocked and how that state is saved. Callers such as the research dialog, and `Control.playSector` through its sibling method `sector.preset.quietUnlock()` (`Control.java:444`), ask the content to unlock itself. None of them needs to know the settings key or remember to fire `UnlockEvent`. Subclasses hook into the change through `onUnlock()`.

### Applied well #2: Protected Variations, `Net.NetProvider`

```java
// core/src/mindustry/net/Net.java:415
public interface NetProvider{ ... void connectClient(String ip, int port, Runnable success); ... }

// core/src/mindustry/core/Platform.java:68
default NetProvider getNet(){
    return new ArcNetProvider();
}

// desktop/src/mindustry/desktop/DesktopLauncher.java:418
public NetProvider getNet(){
    return steam ? SVars.net : new ArcNetProvider();
}

// core/src/mindustry/ClientLauncher.java:148
Vars.net = new Net(platform.getNet());
```

The transport is the part most likely to change: plain sockets (`ArcNetProvider`) on most platforms, and Steam networking (`steam.SNet implements NetProvider`) on the Steam desktop build. `NetProvider` puts a stable interface around that variation. `Net`, `NetServer`, and `NetClient` only ever call the interface, so adding Steam support meant writing one class in `desktop` and overriding one method in `Platform`, with no changes to the networking code in core.

### Violated: Information Expert (and High Cohesion), `ResearchDialog.View.spend()`

```java
// core/src/mindustry/ui/dialogs/ResearchDialog.java:567
void spend(TechNode node){
    if(net.client()) return;
    boolean complete = true;
    ...
    for(int i = 0; i < node.requirements.length; i++){
        ItemStack req = node.requirements[i];
        ItemStack completed = node.finishedRequirements[i];

        //amount actually taken from inventory
        int used = Math.max(Math.min(req.amount - completed.amount, items.get(req.item)), 0);
        items.remove(req.item, used);
        completed.amount += used;
        ...
        if(completed.amount < req.amount){
            complete = false;
        }
    }
    if(complete){
        unlock(node);
    }
    node.save();
    ...
```

`TechNode` (`content/TechTree.java:78`) holds `requirements` and `finishedRequirements` and already knows how to `save()` and `reset()` them. Yet the rule for "pay what you can and unlock when everything is paid" is written inside a UI widget, which reaches into the node's arrays. The rule for taking items from several sectors (`ResearchDialog.java:248-292`) is in the same file, inside an anonymous `ItemSeq` subclass. As a result, research can only happen through this dialog. A server, a test, or a mod that wants to research a node would have to duplicate the logic, and you cannot unit-test the CO2 postconditions without building a Scene2D dialog. Interaction Diagram 1 shows this directly: the `:ResearchDialog.View` lifeline sends every domain message.

---

## AI Use Log

See [A3 AI Use Log](A3-AI-Use-Log).
