# Design Patterns

**Project:** Mindustry, fork at https://github.com/jaywilliams9999-sudo/Mindustry
**Builds on:** [Logical Architecture](Logical-Architecture)
**Diagram source:** [`docs/`](https://github.com/jaywilliams9999-sudo/Mindustry/tree/master/docs) (`gof-observer.mmd`, `gof-strategy.mmd`, `gof-command.mmd`)
**Commits:** [A8: Apply Strategy to UnitComp](https://github.com/jaywilliams9999-sudo/Mindustry/commit/b2e6f6a50385d391669866e08e646daca3db1a9b) · [A8-GRASP: Refactor UnitComp to apply Information Expert](https://github.com/jaywilliams9999-sudo/Mindustry/commit/8de7ead91d4db863849f5868c262fc9c2842c65c)

> Note on names: Mindustry generates its entity classes at build time from `*Comp` component classes. `UnitComp` becomes `mindustry.gen.Unit` and `PlayerComp` becomes `mindustry.gen.Player`. The diagrams use the `Comp` names because that is where the source code lives.

---

## Part 1: Three GoF Patterns in Mindustry

### 1.1 Observer: unlock and research events (`arc.Events` + `EventType`)

| Role | Class |
|---|---|
| Subject | `arc.Events` (Arc library) |
| Event messages | `EventType.UnlockEvent`, `EventType.ResearchEvent` (`core/src/mindustry/game/EventType.java`) |
| Publishers | `UnlockableContent.unlock()`, `ResearchDialog` |
| Observers | `Control`, `Logic`, `GameService` (each registers a `Cons<T>` lambda) |

Source: [`docs/gof-observer.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/gof-observer.mmd)

```mermaid
---
title: "GoF Observer: Unlock / Research events (arc.Events + EventType)"
---
classDiagram
    direction LR

    class Events {
        <<Subject · arc library>>
        -ObjectMap events$
        +on(Class~T~ type, Cons~T~ listener)$ void
        +remove(Class~T~ type, Cons~T~ listener)$ boolean
        +fire(T type)$ void
    }

    class Cons~T~ {
        <<interface · Observer>>
        +get(T t) void
    }

    class UnlockEvent {
        <<EventType · message>>
        +UnlockableContent content
        +UnlockEvent(UnlockableContent content)
    }

    class ResearchEvent {
        <<EventType · message>>
        +UnlockableContent content
        +ResearchEvent(UnlockableContent content)
    }

    class UnlockableContent {
        <<Publisher>>
        +boolean unlocked
        +unlock() void
        +onUnlock() void
    }

    class ResearchDialog {
        <<Publisher>>
    }

    class Control {
        <<Concrete observer · UI feedback>>
        +checkAutoUnlocks() void
    }

    class Logic {
        <<Concrete observer · multiplayer sync>>
    }

    class GameService {
        <<Concrete observer · achievements>>
    }

    UnlockableContent ..> Events : fire(new UnlockEvent(this))
    ResearchDialog ..> Events : fire(new ResearchEvent(node.content))
    UnlockableContent ..> UnlockEvent : creates
    ResearchDialog ..> ResearchEvent : creates

    Events o--> "0..*" Cons : notifies
    Control ..> Cons : registers lambda via on(UnlockEvent.class, ...)
    Logic ..> Cons : registers lambda via on(UnlockEvent.class, ...)
    GameService ..> Cons : registers lambda via on(ResearchEvent.class, ...)
```

```java
// ctype/UnlockableContent.java: the publisher does not know who is listening
public void unlock(){
    if(!unlocked && !alwaysUnlocked){
        unlocked = true;
        Core.settings.put(name + "-unlocked", true);

        onUnlock();
        Events.fire(new UnlockEvent(this));
    }
}

// core/Logic.java: multiplayer sync subscribes on its own
Events.on(UnlockEvent.class, e -> {
    if(net.server()){
        Call.researched(e.content);
    }
});
```

**What problem it solves in this codebase:**

> Without the `Events` bus, `UnlockableContent`—a low-level data class—would have to directly import and call high-level subsystems like `Vars.control` (to trigger HUD toasts and auto-unlocks), `Vars.net` / `Call.researched` (to sync tech tree progress in multiplayer), and `Vars.service` (to award Steam achievements). That would tightly couple content definitions to UI, networking, and platform APIs, making it difficult to run content code on a headless server where UI and achievement services do not exist, and forcing edits to `UnlockableContent` every time a new subsystem wants to react to research or unlocks.

### 1.2 Strategy: unit behavior (`UnitController`)

| Role | Class |
|---|---|
| Strategy interface | `UnitController` (`core/src/mindustry/entities/units/UnitController.java`) |
| Concrete strategies | `AIController` subclasses in `ai/types/` (`GroundAI`, `FlyingAI`, `LogicAI`, `CommandAI`, … 17 in total), and `PlayerComp` |
| Context | `UnitComp`: holds `controller` and calls `controller.updateUnit()` every frame |
| Strategy selection | `UnitType.aiController` / `UnitType.controller` |

Source: [`docs/gof-strategy.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/gof-strategy.mmd)

```mermaid
---
title: "GoF Strategy: Unit behavior (UnitController)"
---
classDiagram
    direction TB

    class UnitComp {
        <<Context · generated as Unit>>
        -UnitController controller
        +controller(UnitController next) void
        +controller() UnitController
        +update() void
    }

    class UnitType {
        <<Strategy selection>>
        +Prov~UnitController~ aiController
        +Func~Unit, UnitController~ controller
        +createController(Unit unit) UnitController
    }

    class UnitController {
        <<interface · Strategy>>
        +unit(Unit unit) void
        +unit() Unit
        +updateUnit() void
        +isValidController() boolean
        +isLogicControllable() boolean
        +hit(Bullet bullet) void
        +removed(Unit unit) void
    }

    class AIController {
        #Teamc target
        +updateUnit() void
        +updateMovement() void
        +updateTargeting() void
        +target(x, y, range, air, ground) Teamc
    }

    class GroundAI {
        +updateMovement() void
    }

    class FlyingAI {
        +updateMovement() void
    }

    class LogicAI {
        +updateMovement() void
    }

    class CommandAI
    class PlayerComp {
        <<generated as Player>>
    }

    UnitComp o--> "1" UnitController : controller.updateUnit()
    UnitType ..> UnitController : creates
    UnitController <|.. AIController
    UnitController <|.. PlayerComp
    AIController <|-- GroundAI
    AIController <|-- FlyingAI
    AIController <|-- LogicAI
    AIController <|-- CommandAI
```

```java
// type/UnitType.java: each unit type picks its default strategy
public Prov<? extends UnitController> aiController = () -> !flying ? new GroundAI() : new FlyingAI();
public Func<Unit, ? extends UnitController> controller = u -> !playerControllable || (u.team.isAI() && !u.team.rules().rtsAi) ? aiController.get() : new CommandAI();

// entities/comp/UnitComp.java: the unit just delegates
controller.updateUnit();
```

**What problem it solves in this codebase:**

> Without `UnitController`, `UnitComp.update()` would turn into a giant conditional (`if/else` or `switch`) branching on every possible control mode—checking whether the unit is driven by a local player, a remote player, a logic processor, an RTS command, or one of the 17 built-in AI routines (`GroundAI`, `FlyingAI`, `BuilderAI`, etc.). Because units frequently switch controllers at runtime (such as when a player possesses an AI unit or a logic processor binds to it), `UnitComp` would also be forced to hold state fields for every AI and player mode simultaneously instead of cleanly swapping a single `controller` reference.

### 1.3 Command: logic processor instructions (`LInstruction`)

| Role | Class |
|---|---|
| Command interface | `LExecutor.LInstruction` (`core/src/mindustry/logic/LExecutor.java`) |
| Concrete commands | `SenseI`, `UnitBindI`, `UnitControlI`, `ControlI`, `ReadI`, `WriteI`, … |
| Invoker | `LExecutor.runOnce()` |
| Client / builder | `LStatement.build(LAssembler)` subclasses (`SensorStatement`, `UnitBindStatement`, …), via `LAssembler.assemble()` |

Source: [`docs/gof-command.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/gof-command.mmd)

```mermaid
---
title: "GoF Command: Logic processor instructions (LInstruction)"
---
classDiagram
    direction TB

    class LStatement {
        <<abstract · Client, editor-side>>
        +build(Table table)* void
        +build(LAssembler builder)* LInstruction
    }

    class SensorStatement {
        +String to
        +String from
        +String type
        +build(LAssembler builder) LInstruction
    }

    class UnitBindStatement {
        +String type
        +build(LAssembler builder) LInstruction
    }

    class LAssembler {
        <<Builder>>
        +LInstruction[] instructions
        +assemble(String data, boolean privileged)$ LAssembler
        +var(String symbol) LVar
    }

    class LExecutor {
        <<Invoker>>
        +LInstruction[] instructions
        +LVar counter
        +load(LAssembler builder) void
        +runOnce() void
    }

    class LInstruction {
        <<interface · Command>>
        +run(LExecutor exec) void
    }

    class SenseI {
        +LVar from
        +LVar to
        +LVar type
        +run(LExecutor exec) void
    }

    class UnitBindI {
        +LVar type
        +run(LExecutor exec) void
    }

    class UnitControlI {
        +LUnitControl type
        +LVar p1
        +LVar p2
        +LVar p3
        +run(LExecutor exec) void
    }

    LStatement <|-- SensorStatement
    LStatement <|-- UnitBindStatement
    LAssembler ..> LStatement : read() then l.build(asm)
    SensorStatement ..> SenseI : creates
    UnitBindStatement ..> UnitBindI : creates
    LExecutor o--> "0..*" LInstruction : instructions[counter++].run(this)
    LExecutor ..> LAssembler : load()
    LInstruction <|.. SenseI
    LInstruction <|.. UnitBindI
    LInstruction <|.. UnitControlI
```

```java
// logic/LExecutor.java
public interface LInstruction{
    void run(LExecutor exec);
}

/** Runs a single instruction. */
public void runOnce(){
    //reset to start
    if(counter.numval >= instructions.length || counter.numval < 0){
        counter.numval = 0;
    }

    if(counter.numval < instructions.length){
        counter.isobj = false;
        instructions[(int)(counter.numval++)].run(this);
    }
}
```

**What problem it solves in this codebase:**

> Compiling a player's text script once into an array of `LInstruction` objects separates text parsing and variable resolution from runtime execution. Because instructions sit in a flat array with pre-resolved `LVar` references, `LExecutor.runOnce()` can step through hundreds of logic processors every frame without re-parsing strings, implement `jump` instructions simply by mutating the `counter` index, and support new instruction types via new `LStatement` and `LInstruction` classes without changing the executor loop.

---

## Part 2: A Missing Pattern

**Where:** `UnitComp.sense()` and `UnitComp.senseObject()` (`core/src/mindustry/entities/comp/UnitComp.java`), which answer logic-processor `sensor` queries about a unit.

**Evidence from the code:**

- 10 sensor cases type-checked the unit's controller (`controller instanceof Player`, `instanceof LogicAI`, `instanceof CommandAI`) before answering.
- The four camera cases repeated the same expression (`player.con == null ? Core.camera.… : player.con.view…`).
- `UnitComp`, an entity component, read `arc.Core.camera` directly.
- `controller instanceof Player` appears 15 times across the codebase.

```java
case cameraX -> controller instanceof Player player ? World.conv(player.con == null ? Core.camera.position.x : player.con.viewX) : 0;
case cameraY -> controller instanceof Player player ? World.conv(player.con == null ? Core.camera.position.y : player.con.viewY) : 0;
// ... cameraWidth, cameraHeight
case controlled -> !isValid() ? 0 :
        controller instanceof LogicAI ? ctrlProcessor :
        controller instanceof Player ? ctrlPlayer :
        controller instanceof CommandAI command && command.hasCommand() ? ctrlCommand :
        0;
```

**The concrete problem this causes:**

> Whenever a new kind of `UnitController` is added that exposes sensor properties or represents a distinct control mode, a developer cannot simply implement `UnitController`—they also have to hunt down `UnitComp.sense()` and `UnitComp.senseObject()` and add new `instanceof` branches. Worse, `UnitComp` has to reach inside concrete controller internals (like checking `player.con == null` and reading `Core.camera`), coupling the core entity class directly to client rendering and networking details.

**Pattern that fixes it:** Strategy (`UnitController` already is one, but `sense()` bypasses it).

> We push the sensor responsibility into the existing `UnitController` Strategy interface by adding three default methods—`controlType()`, `senseControl(LAccess)`, and `senseControlObject(LAccess)`—that return safe defaults (`0`, `Double.NaN`, or `null`). `UnitComp.sense()` and `senseObject()` now delegate all controller-specific queries directly to `controller`, and concrete strategies (`PlayerComp`, `LogicAI`, `CommandAI`) override only the methods that apply to them.

**GRASP connection:**

> The original code violates **Polymorphism** (branching on explicit `instanceof` type checks instead of dispatching via an interface), **Information Expert** (`UnitComp` inspects `Player.con` and `Core.camera` instead of letting `PlayerComp` compute its own camera bounds from its own fields), and **Protected Variations / Low Coupling** (`UnitComp` depends directly on concrete controller subclasses). Completing the Strategy pattern restores **Polymorphism** and **Information Expert** by moving the sensor logic into the specific controller classes that actually own the state.

---

## Part 3: Implementation

**Commit:** [A8: Apply Strategy to UnitComp](https://github.com/jaywilliams9999-sudo/Mindustry/commit/b2e6f6a50385d391669866e08e646daca3db1a9b) (5 files, +62/−15)

**Before:** `UnitComp` decides by checking the controller's type (see the Part 2 snippet).

**After:** the strategy interface answers for itself.

```java
// entities/units/UnitController.java: new default hooks
default double controlType(){
    return 0;
}

default double senseControl(LAccess sensor){
    return sensor == LAccess.pingX || sensor == LAccess.pingY ? Double.NaN : 0;
}

default @Nullable Object senseControlObject(LAccess sensor){
    return null;
}
```

```java
// entities/comp/UnitComp.java: the type checks are gone
case cameraX, cameraY, cameraWidth, cameraHeight, selectedRotation, pingX, pingY -> controller.senseControl(sensor);
case controlled -> !isValid() ? 0 : controller.controlType();
// senseObject():
case name, selectedBlock, pingText -> controller.senseControlObject(sensor);
```

```java
// LogicAI.java
@Override
public double controlType(){
    return GlobalVars.ctrlProcessor;
}

// CommandAI.java
@Override
public double controlType(){
    return hasCommand() ? GlobalVars.ctrlCommand : 0;
}

// entities/comp/PlayerComp.java: the player answers for its own camera, ping and selection
@Override
public double senseControl(LAccess sensor){
    //a null connection means this is the local player, so read the client's own camera
    return switch(sensor){
        case cameraX -> World.conv(con == null ? Core.camera.position.x : con.viewX);
        case cameraY -> World.conv(con == null ? Core.camera.position.y : con.viewY);
        case cameraWidth -> World.conv(con == null ? Core.camera.width : con.viewWidth);
        case cameraHeight -> World.conv(con == null ? Core.camera.height : con.viewHeight);
        case selectedRotation -> selectedRotation;
        case pingX -> isPinging() ? World.conv(pingX) : Float.NaN;
        case pingY -> isPinging() ? World.conv(pingY) : Float.NaN;
        default -> 0;
    };
}
```

**Verification:** `core`, `desktop` and `server` compile, and 212 of 213 tests pass. The one failure, `ModTestAllure`, fails the same way on the original code: it downloads a third-party mod from a GitHub URL that now returns 404. I also ran the game with `gradlew desktop:run`.

**What is now easier to change:**

> Adding a new controller type (such as a formation AI, cutscene controller, or replay bot) is now completely modular: you implement `UnitController` and override `controlType()`, `senseControl()`, or `senseControlObject()` inside the new controller class itself, without touching `UnitComp` or adding a single `instanceof` check.

---

## Part 4: A GRASP Refactoring (Information Expert)

**Commit:** [A8-GRASP: Refactor UnitComp to apply Information Expert](https://github.com/jaywilliams9999-sudo/Mindustry/commit/8de7ead91d4db863849f5868c262fc9c2842c65c) (2 files, +4/−14)

**Before** (`UnitComp.senseObject()`):

```java
case payloadType -> ((Object)this) instanceof Payloadc pay ?
    (pay.payloads().isEmpty() ? null :
    pay.payloads().peek() instanceof UnitPayload p1 ? p1.unit.type :
    pay.payloads().peek() instanceof BuildPayload p2 ? p2.block() : null) : null;
```

**After:**

```java
case payloadType -> ((Object)this) instanceof Payloadc pay && !pay.payloads().isEmpty() ? pay.payloads().peek().content() : null;
```

The same change was made in `UnitComp.sense(Content)` (two near-identical counting blocks merged into `pay.payloads().count(p -> p.content() == content)`) and in `BuildingComp.senseObject()` (`getPayload() == null ? null : getPayload().content()`).

> Previously, `UnitComp` and `BuildingComp` downcasted `Payload` objects to `UnitPayload` or `BuildPayload` using `instanceof` chains just to extract the carried `UnitType` or `Block`. By delegating directly to `Payload.content()`, the responsibility of reporting what content a payload wraps lives with the `Payload` implementations that actually hold that data (the Information Experts). This removes duplicated type-checking logic across three methods in two classes and allows new `Payload` subclasses to work automatically with logic sensors.

---

## Part 5: GoF and GRASP

> GRASP principles act as diagnostic rules that ask *"who should be responsible for this data or behavior?"*, while GoF design patterns provide concrete, named structural templates to implement those responsibilities. In this project, applying GRASP exposed a clear violation of **Information Expert** and **Polymorphism** inside `UnitComp.sense()`: the unit entity was inspecting `Player` network connections, `Core.camera`, and concrete AI subclasses via `instanceof` to answer sensor queries it knew nothing about. Answering the GRASP question—*"who actually knows the controller's camera coordinates and control state?"*—pointed directly to the controllers themselves, which led to completing the GoF **Strategy** pattern on `UnitController` so each strategy encapsulates both its per-frame movement and its sensor state.

---

## Part 6: Presentation Notes (2 minutes)

- One pattern found: **GoF Strategy (`UnitController`)** — `UnitComp` delegates per-frame movement and targeting to interchangeable `UnitController` implementations (`GroundAI`, `FlyingAI`, `LogicAI`, `CommandAI`, `PlayerComp`), allowing units to swap between AI, logic processor, and player control at runtime. However, `UnitComp.sense()` bypassed the strategy with 10 `instanceof` checks.
- The change, shown as a diff: [Part 3 commit](https://github.com/jaywilliams9999-sudo/Mindustry/commit/b2e6f6a50385d391669866e08e646daca3db1a9b)
- One sentence on what is now easier to change: Adding a new unit controller or modifying how controller sensors work now requires overriding methods on `UnitController` in a single class rather than editing `instanceof` chains inside `UnitComp`.

