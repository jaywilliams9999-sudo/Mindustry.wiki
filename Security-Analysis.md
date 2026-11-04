# Security Analysis

**Project:** Mindustry, fork at https://github.com/jaywilliams9999-sudo/Mindustry
**Builds on:** [Requirements and Use Cases](Requirements-and-Use-Cases) (use case diagram), [Logical Architecture](Logical-Architecture)
**Diagram source:** [`docs/`](https://github.com/jaywilliams9999-sudo/Mindustry/tree/master/docs) (`misuse-case-diagram.mmd`, `trust-boundary-diagram.mmd`), SBOM: [`docs/sbom.json`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/sbom.json)
**Commits:** [A5: Add security analysis and misuse cases (`21ccdabb`)](https://github.com/jaywilliams9999-sudo/Mindustry/commit/21ccdabbf3e3c642d0cb8133f4f00e95fc2a67ab) · [A5-Fix: Validate ping input in InputHandler (`b9da2d83`)](https://github.com/jaywilliams9999-sudo/Mindustry/commit/b9da2d83e80203ace6e202b5513fa3c732d815a1)

> Scope: this is a read-only analysis of the code, the issue tracker and the dependency metadata. Nothing was run against any public server or anyone else's deployment. Line numbers refer to my fork at commit `b7694bd9c1` unless stated otherwise.

---

## Part 1: Misuse Case Diagram

This extends the A1b use case diagram (UC1–UC4) with three attacker actors, four misuse cases and the controls that mitigate them. Dashed arrows are «threatens», thick arrows are «mitigates». Controls with a dashed border are proposed and not in the code today.

Source: [`docs/misuse-case-diagram.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/misuse-case-diagram.mmd)

```mermaid
---
title: "Mindustry Misuse Case Diagram (extends A1b use-case-diagram.puml)"
---
flowchart LR
    %% Normal actors (from A1b)
    player["🧍 Player<br/>«primary»"]
    github["🧍 GitHub<br/>«supporting»"]

    %% Attackers, outside the system boundary
    griefer["🦹 Malicious Player<br/>(modified client)"]
    eaves["🦹 Network Eavesdropper<br/>(same Wi-Fi / LAN / ISP path)"]
    badmod["🦹 Malicious Mod Author"]

    subgraph SYS["Mindustry (system boundary)"]
        direction TB

        subgraph UCS["Use cases (A1b)"]
            UC1(["UC1 Launch to Sector"])
            UC2(["UC2 Research Technology"])
            UC3(["UC3 Join Multiplayer Game"])
            UC4(["UC4 Install Mod from Browser"])
        end

        subgraph MCS["Misuse cases"]
            MC1(["MC1 Steal Admin Identity"])
            MC2(["MC2 Crash Server with Malformed Packet"])
            MC3(["MC3 Abuse Ping Broadcast"])
            MC4(["MC4 Distribute Malicious Mod"])
        end

        subgraph CTL["Controls"]
            C1(["Packet size and nesting caps<br/>TypeIO (in place, 4851440c)"])
            C2(["Server-side ping validation<br/>InputHandler.pingLocation (A5-Fix)"])
            C3(["Action filter + admin check<br/>Administration.allowAction (in place)"])
            C4(["Signed player identity<br/>(proposed, not in place)"])
            C5(["Verify mod jar hash / signature<br/>(proposed, not in place)"])
        end
    end

    player --- UC1
    player --- UC2
    player --- UC3
    player --- UC4
    UC3 --- github
    UC4 --- github

    eaves --- MC1
    griefer --- MC1
    griefer --- MC2
    griefer --- MC3
    badmod --- MC4

    MC1 -. "«threatens»" .-> UC3
    MC2 -. "«threatens»" .-> UC3
    MC3 -. "«threatens»" .-> UC3
    MC4 -. "«threatens»" .-> UC4

    C1 == "«mitigates»" ==> MC2
    C2 == "«mitigates»" ==> MC3
    C3 == "«mitigates»" ==> MC3
    C4 == "«mitigates»" ==> MC1
    C5 == "«mitigates»" ==> MC4

    classDef attacker fill:#fde2e2,stroke:#b42318,color:#7a1a12
    classDef misuse fill:#2b2b2b,stroke:#000,color:#fff
    classDef control fill:#e3f4e8,stroke:#1f7a3d,color:#124d27
    classDef proposed fill:#fff,stroke:#1f7a3d,stroke-dasharray:4 3,color:#124d27
    class griefer,eaves,badmod attacker
    class MC1,MC2,MC3,MC4 misuse
    class C1,C2,C3 control
    class C4,C5 proposed
```

| Misuse case | Attacker | Threatens | Mitigated by |
|---|---|---|---|
| MC1 Steal Admin Identity | Network Eavesdropper, Malicious Player | UC3 Join Multiplayer Game | Signed player identity (proposed) |
| MC2 Crash Server with Malformed Packet | Malicious Player | UC3 | TypeIO size and nesting caps (in place since `4851440c`) |
| MC3 Abuse Ping Broadcast | Malicious Player | UC3 | `allowAction` filter (in place) + server-side ping validation (my A5-Fix) |
| MC4 Distribute Malicious Mod | Malicious Mod Author | UC4 Install Mod from Browser | Verify mod jar hash or signature (proposed) |

---

## Part 2: Two Fully-Dressed Misuse Cases

### MC1: Steal Admin Identity

**Attacker:** Someone who wants admin powers on a server that would not otherwise have them. They just need to read the admin's settings file or see their network traffic.

**Preconditions** (evidence from the code):
- A player's identity is two random strings the client generates and stores in its settings: `uuid` (`core/Platform.java:89-98`) and a per-server `usid` (`core/NetClient.java:816-830`).
- The server decides someone is an admin with `info.admin && usid.equals(info.adminUsid)` (`net/Administration.java:412-415`). There is no challenge, signature or session token.
- Both strings are sent in the connect packet over `ArcNetProvider` (`net/ArcNetProvider.java:64,113`), plain TCP/UDP with no encryption.
- The victim is an admin on the server.
- The attacker can read the victim's settings file or see their network traffic.
- The victim must be offline during the attack.

**Attack scenario:**
1. Admin connects to the server. The connect packet carries uuid and usid in plain text.
2. The attacker captures that packet on a shared network, or copies the values from the admin's settings file.
3. The attacker puts the stolen uuid and usid into their client.
4. The attacker waits for the admin to log off, and connects with the stolen IDs.
5. The server looks up the player by these IDs, and isAdmin returns true.
6. The attacker uses admin commands.

**Intervention points:**
- In step 1 or 2, the connection could've been encrypted. 
- In step 5, the server could verify identity instead of just matching strings: it sends a random challenge, the client signs it with a private key that never leaves their computer, and the server checks the signature with the stored public key.
- In step 6, admin action log or alerts, so the real admin notices.

**Consequence:** 
- The attacker can kick or ban anyone except other admins, and switch teams.
- Trace shows other players' IP addresses, which is a privacy leak.
- Everything is logged under the real admin's identity, so the admin gets blamed.
- Players lose trust in the server.

### MC3: Abuse Ping Broadcast

**Attacker:** Someone running a modified client or a script. They want to essentially ruin all the other players' experiences.

**Preconditions** (evidence from the code):
- `pingLocation(Player, float x, float y, String text)` is a client-callable remote method with `forward = true` (`input/InputHandler.java:284-300`).
- The generated server handler calls the method and then forwards the **original** arguments to every other client: `PingLocationCallPacket.handleServer()` → `InputHandler.pingLocation(...)` then `Call.pingLocation__forward(con, player, x, y, text)`.
- On a dedicated server the method only runs the `allowAction` filter. The text is trimmed to `maxPingTextLength` (40, `Vars.java:111`) only by *receiving* clients (`InputHandler.java:297-298`). `x` and `y` are never checked.
- Compare `sendChatMessage` (`core/NetClient.java:~327-345`), which rate-limits and enforces `maxTextLength` on the server.
- The server runs no plugin that overrides allowAction. The default allows everything.

**Attack scenario:**
1. The attacker joins a public server.
2. The modified client calls pingLocation directly, skipping the UI's 40-character limit. It sends very long text and/or NaN or Infinity coordinates.
3. The server runs pingLocation, and allowAction passes.
4. The generated handler forwards the original arguments to every other connected client.
5. Each receiving client gets the oversized packet. The text is trimmed only when it is displayed, and only for same-team pings. The bad coordinates reach the client's ping-drawing code.
6. The attacker repeats this as fast as they like, because pings have no rate limit.

**Intervention points:**
- Step 3: server-side validation of length and finite coordinates. This is my A5-Fix (Part 7).
- Step 3: a plugin filter through allowAction. This already exists but is off by default.
- Step 6: a rate limit like the one chat has. This is missing.

**Consequence:** The server copies every ping the attacker sends to every other player, so one attacker's spam is multiplied by the number of players. This is going to result in quite a bit of lag, possibly resulting in players no longer playing on the server.

---

## Part 3: Trust Boundary Diagram

Source: [`docs/trust-boundary-diagram.mmd`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/trust-boundary-diagram.mmd)

```mermaid
---
title: "Mindustry Trust Boundary Diagram (numbered crossings = attack surface)"
---
flowchart LR
    %% ---------- Zone A: player's machine ----------
    subgraph ZA["Zone A · Player machine (trusted by its owner)"]
        direction TB
        disk[("Settings file<br/>uuid, usid-&lt;ip&gt;, saves")]
        tmp[("java.io.tmpdir<br/>(shared with other local users)")]
        subgraph ZA2["Zone A2 · Game core (Desktop client)"]
            client["Client game<br/>NetClient, UI, Menus"]
        end
        subgraph ZA3["Zone A3 · Mod code (third-party, same JVM)"]
            mods["Java mods (ModClassLoader)<br/>JS mods (Rhino)"]
        end
    end

    %% ---------- Zone B: untrusted network ----------
    subgraph ZB["Zone B · Internet (untrusted)"]
        direction TB
        others["Other players' clients<br/>(may be modified)"]
    end

    %% ---------- Zone C: dedicated server host ----------
    subgraph ZC["Zone C · Dedicated server host"]
        direction TB
        subgraph ZC1["C1 · Unauthenticated path"]
            connect["NetServer<br/>ConnectPacket handler"]
        end
        subgraph ZC2["C2 · Connected-player path"]
            handlers["@Remote handlers<br/>InputHandler, NetServer"]
            typeio["TypeIO + lz4 decompress<br/>ArcNetProvider"]
        end
        subgraph ZC3["C3 · Admin path"]
            admin["adminRequest<br/>Administration.isAdmin"]
        end
        console["Server console<br/>ServerControl (js command)"]
        sdata[("Admin DB / config<br/>PlayerInfo, bans")]
    end

    %% ---------- Zone D: third-party services ----------
    subgraph ZD["Zone D · Third-party services"]
        direction TB
        ghraw["raw.githubusercontent / jsDelivr<br/>server list, mod list, steam bans"]
        ghapi["GitHub API + Releases<br/>mod jars / zips"]
        jitpack["jitpack.io + Maven Central<br/>build dependencies"]
    end

    %% ---------- Zone E: build and release ----------
    subgraph ZE["Zone E · CI / release pipeline"]
        ci["GitHub Actions<br/>deployment.yml"]
        rel["Release artifacts<br/>Mindustry.jar, server-release.jar"]
    end

    %% ---------- Numbered crossings ----------
    client -- "① connect: name, uuid, usid, mods" --> connect
    client -- "② @Remote calls: ping, plans, commands" --> handlers
    client -- "③ raw packets: snapshots, plans" --> typeio
    client -- "④ admin action" --> admin
    others -- "⑤ other clients' @Remote calls (incl. ping text)" --> handlers
    handlers -. "⑥ server → client: forwarded pings, world data, rules, openURI" .-> client
    disk -- "⑦ credentials read at connect" --> client
    ghraw -- "⑧ server list / mod list JSON" --> client
    ghapi -- "⑨ mod jar download" --> mods
    mods -- "⑩ mod code calls game APIs" --> client
    tmp -- "⑪ lz4 native library loaded" --> client
    console -- "⑫ operator commands, js" --> sdata
    ghraw -- "⑬ steam bans list" --> sdata
    jitpack -- "⑭ dependency jars" --> ci
    ci -- "⑮ build + upload" --> rel
    rel -- "⑯ user downloads release" --> disk
    admin --> sdata

    classDef untrusted fill:#fde2e2,stroke:#b42318,color:#7a1a12
    classDef third fill:#fff4d6,stroke:#b54708,color:#7a3d06
    class others untrusted
    class ghraw,ghapi,jitpack third
```

Zones: **A** player machine (with **A2** game core and **A3** mod code as separate trust levels in the same JVM), **B** the internet, **C** dedicated server host (split into **C1** unauthenticated, **C2** connected-player and **C3** admin paths), **D** third-party services, **E** CI/release pipeline.

| # | Crossing | What is validated | Who validates (file:line) |
|---|---|---|---|
| ① | Client → server connect packet (name, uuid, usid, mods) | Bans (IP, subnet, ID, name), UUID-change limit, null uuid/usid, player limit, mod compatibility, whitelist; name trimmed to `maxNameLength` | `NetServer` ConnectPacket handler (`core/NetServer.java:~158-235`, `:1277`). **The identity itself is not verified** |
| ② | Client → server `@Remote` calls (ping, plans, commands) | Only `con.player != null && !con.kicked` in generated code; then per method. Most call `admins.allowAction(...)`, a plugin hook that allows by default | Generated `*CallPacket.handleServer()`; `InputHandler`, `NetServer` |
| ③ | Client → server raw packets (snapshots, build plans) | Array caps, no nested arrays, primitive-only plan configs; connection closed on handler error | `io/TypeIO.java`, `net/ArcNetProvider.java` (since `4851440c`) |
| ④ | Client → server admin action | `player.admin` (or local), cannot target another admin | `NetServer.adminRequest` (`core/NetServer.java:905-913`), relying on ① |
| ⑤ | Other clients → server (incl. ping text) | Same as ②. **Ping text length and coordinates: nothing on the server** | `InputHandler.pingLocation` (`input/InputHandler.java:285-300`) |
| ⑥ | Server → client (forwarded pings, world data, rules, `openURI`) | Rules/objectives JSON: class allow-list (`AllowSerialization`, commit `21ea978455`). Ping text trimmed on display. `openURI`: confirm dialog only, **no scheme check** | Arc `Json`; `InputHandler.java:297-298`; `ui/Menus.java:369-373` |
| ⑦ | Settings file → client (uuid, usid) | **Nothing**: plaintext, readable by anything running as the user | `Platform.getUUID`, `NetClient.getUsid` |
| ⑧ | GitHub / jsDelivr → client (server list, mod list JSON) | HTTPS transport only; **no signature** | `Vars.java:87-91`, `ui/dialogs/JoinDialog.java:702` |
| ⑨ | GitHub Releases → mod loader (mod jar) | HTTPS transport only; **no hash, no signature** | `ui/dialogs/ModsDialog.java:560-585` |
| ⑩ | Mod code → game | **Nothing**: Java mods load with full JVM access; JS mods see `Packages.*` | `mod/Mods.java:~1103-1150`, `mod/Scripts.java:23-31`, `assets/scripts/global.js:25,45` |
| ⑪ | Temp directory → client (lz4 native library) | **Nothing**: predictable path in shared `java.io.tmpdir` (see Part 6) | `net/ArcNetProvider.java:39-40` via lz4-java |
| ⑫ | Server operator → server (console, `js`) | OS-level access to the console only | `server/.../ServerControl.java:667` |
| ⑬ | GitHub / jsDelivr → server (steam bans list) | HTTPS transport only | `Vars.java:93` |
| ⑭ | jitpack / Maven Central → build | Gradle wrapper checksum only; **no dependency verification** | `.github/workflows/gradle-wrapper-validation.yml:9-10` |
| ⑮ | CI → release artifacts | Minimal workflow permissions; **no signing or attestation** | `.github/workflows/deployment.yml:8,63-90` |
| ⑯ | Release → user download | SHA-256 digest shown on GitHub; **no signature or provenance** | GitHub Releases |

**One place the project trusts something it should verify:**

> UUID and USID determine who a player is, and the server never asks for proof. This happens at crossings ① and ④, in Administration.isAdmin (net/Administration.java:412-415). In the settings file, they are stored as plain text. At connect, they are sent unencrypted. If that trust is misplaced, the server has no way of knowing a player is not who they say they are. Anyone who copies the two strings gets everything behind crossing ④: kicking, banning, and tracing other players' IPs. It should instead verify with some type of signature or session key. 

---

## Part 4: Threat Model

### Summary

| # | Risk | STRIDE | OWASP 2021 | Likelihood | Impact |
|---|---|---|---|---|---|
| T1 | Admin impersonation via stolen uuid/usid | S, E | A07 | Medium | High |
| T2 | Unverified mod code runs with full privileges | E, T | A08 | Low–Medium | High |
| T3 | Server crash via malformed packets (deserialization) | D | A04 | Medium–High | Medium–High |

### T1: Admin impersonation via stolen uuid/usid

- **Crossings:** ① connect, ④ admin action, ⑦ settings file
- **Asset:** server admin rights; other players' IPs (shown by trace) and their ability to stay unbanned
- **STRIDE:** Spoofing and Elevation of Privilege. The attacker pretends to be an admin and gains access to admin power.
- **OWASP:** A07 Identification and Authentication Failures. The server identifies players with 2 strings and never verifies who sent them.
- **Likelihood:** Medium. The attacker needs some way to get the 2 strings. This could be reading the file on the victim's pc, or pulling the packets because they are unencrypted.
- **Impact:** High. The attacker can kick and ban players, switch teams, and see other players' IP addresses.
- **Mitigation and where it goes:** In the identity check of the server. NetServer connect handler and Administration.isAdmin (net/Administration.java:412-415). We could replace comparing strings with sending a random challenge and the client would sign it. The private key would never leave the user's machine. 
- **Why there and not somewhere else:** The server makes the decision of who is an admin, so it should do the verification. Encryption of the network would stop someone from just pulling the packets but not someone with access to the settings file of the admin.

### T2: Unverified mod code runs with full privileges

- **Crossings:** ⑨ mod jar download, ⑩ mod code calls game APIs
- **Asset:** the player's computer, files and account
- **STRIDE:** Elevation of Privilege, because mod code runs with all the same permissions the player has. Also Tampering, because a mod's .jar file could be changed on GitHub without anyone knowing.
- **OWASP:** A08 Software and Data Integrity Failures. The game downloads and runs code without any way to verify the code is the same code that was published.
- **Likelihood:** Low to Medium. It needs a mod author with bad intentions or a compromised GitHub account. Players use the in-game click to install for mods, which leads to them rarely actually looking into the mod itself.
- **Impact:** High. Java mods run with complete access, so they could install malware or edit files on the user's machine.
- **Mitigation and where it goes:** In the same step that the mod is downloaded (ui/dialogs/ModsDialog.java:560-585). The community mod list would store a hash for each release, then the game could refuse to install a mod with a hash that does not match.
- **Why there and not somewhere else:** The code enters the player's computer during download. It is the first chance to stop it. A hash only proves the .jar is the official mod, not that it is 100% known to be safe. 

### T3: Server crash via malformed packets

- **Crossing:** ③ raw packets (snapshots, plans)
- **Asset:** server availability for every player on it
- **STRIDE:** Denial of Service. The goal is to crash the server essentially. 
- **OWASP:** A04 Insecure Design. The code that reads packets assumes that the packets are of the correct size and always from a legitimate game client.
- **Likelihood:** Medium to High. If you can join a server, you can send packets and this was already reported publicly in issue #11776.
- **Impact:** Medium to High. Disconnects all players, restart required. No data loss.
- **Mitigation and where it goes:** In io/TypeIO.java. We could use one shared reader with size limits, instead of adding caps for each method. 
- **Why there and not somewhere else:** Since the reader will have all packets going through it, any methods added in the future would also have this protection.

---

## Part 5: Security Bug History

Mindustry has no GitHub security advisories or CVEs on record (`gh api repos/Anuken/Mindustry/security-advisories` returns `[]`), so both issues come from the issue tracker. Both fixes are included in my fork.

### 5.1 Unauthenticated server crash via unbounded deserialization in TypeIO

- **Issue:** [#11776](https://github.com/Anuken/Mindustry/issues/11776) "Server crash via malicious ClientSnapshotCallPacket - unbounded deserialisation in TypeIO (OOM + StackOverflow)", opened 2026-03-22, closed the same day.
- **Fix:** [`4851440c`](https://github.com/Anuken/Mindustry/commit/4851440c101585176fad3bf02f44d3cb00b353d4) "Network serialization size limit fixes" (2026-03-21): `io/TypeIO.java` (+51/−7) and `net/ArcNetProvider.java`. It adds caps to `readPlansQueue`, bans nested arrays in `readObject`, adds a primitive-only reader for client plan configs and byte caps on rules and markers, and closes the connection on any handler exception.
- **Follow-ups:** [#11970](https://github.com/Anuken/Mindustry/issues/11970) led to `d095d526b2` (network build plans capped at 20); `54443b9517` then had to split network and save readers because the cap corrupted saves.
- **Note:** the reporter wrote that they could not reproduce it and labelled their repro steps an "AI suggestion". The maintainer's fix confirms the code paths.
- **Architectural root cause:** The code that reads packets (TypeIO) trusts the sizes the other side sends. The same reading code was used for save files, which the game wrote itself and can trust, and for network packets, which anyone can send. The design never separated trusted input from untrusted input, so a client could claim an array had billions of entries or nest arrays inside arrays until the server ran out of memory or stack.
- **Structural or narrow patch? Could it recur?** Mostly narrow. The fix added a size cap to individual methods, but every new method has to remember to add its own cap, and readIntSeq still reads a size with no cap. It has already needed follow-ups: #11970 added a build-plan cap, and that cap then broke loading saves, so the network and save readers had to be split (54443b9517). That split is a step toward a structural fix, but the limits still live in each method rather than in one place.
- **OWASP:** A04 Insecure Design, because the problem is the design assumption that every player is honest and has no ill intent. 

### 5.2 Ping authorization check never ran on the server

- **Issue:** [#11808](https://github.com/Anuken/Mindustry/issues/11808) "Location pings cannot be filtered and are not handled server-side", opened and closed 2026-03-30.
- **Fix:** [`41bfecbe`](https://github.com/Anuken/Mindustry/commit/41bfecbe1c276adf80f7a1962f26049279307a53) "Fixed #11808": `input/InputHandler.java` (+6/−8). The `allowAction` check had been nested inside `if(... Vars.player != null ...)`. `Vars.player` is null on a dedicated server, so the check never ran, and `forward = true` relayed the ping anyway. The fix moved the check to the top.
- **Architectural root cause:** The @Remote(forward = true) system runs the method and then automatically forwards the ping to every other player. That means security depends on each method author putting the check at the top. In this case the check was placed inside display code that only runs on a client (Vars.player != null), so on a dedicated server it never ran, and the framework forwarded the ping anyway. The framework fails open: if a method forgets to check, the message still goes through.
- **Structural or narrow patch? Could it recur?** Narrow. The fix moved one if statement to the top of one method. Thirteen methods use forward = true and all depend on the same "check first" habit, so the same mistake could happen in any of them or in a new one. A structural fix would be in the code generator: the generated handler would call a required validation step before forwarding, or refuse to forward when none exists.
- **OWASP:** A01 Broken Access Control, because the server was supposed to decide whether a player was allowed to ping, and that decision never ran on the server.

---

## Part 6: Supply Chain and Dependency Analysis

### SBOM

[`docs/sbom.json`](https://github.com/jaywilliams9999-sudo/Mindustry/blob/master/docs/sbom.json), CycloneDX 1.6, generated by the CycloneDX Gradle plugin 3.5.1 (applied with an init script so `build.gradle` is unchanged):

```
./gradlew --no-daemon -I cyclonedx-init.gradle cyclonedxBom
```

Syft 1.18.1 (`syft dir:.`) was tried first but found no Maven dependencies, because the repository has no lockfiles. The Gradle plugin resolves the real `runtimeClasspath`.

- **Declared directly:** about 9 external libraries in `build.gradle` (lz4-java 1.10.2, Anuken's Rhino fork, steamworks4j, jline 4.0.0, guava, javaparser, javapoet, JUnit, org.json) plus about 17 Arc modules from jitpack at `archash=f2398c03e5`.
- **In the SBOM:** 40 components (33 external, 7 internal subprojects).
- **The gap:** About 9 external libraries are declared in build.gradle, but 33 external components are listed by the SBOM. So most of these components were pulled in by other libraries.

### Known vulnerability (advisories opened and read)

`osv-scanner 2.0.2 scan --sbom` reported 7 findings (1 guava, 6 lz4-java).

**lz4-java: [GHSA-mcr4-qmvw-px4g](https://github.com/advisories/GHSA-mcr4-qmvw-px4g) / CVE-2026-106451 (High)**
- "Native library extraction to a shared temporary directory is vulnerable to file replacement by another local user."
- Affected `at.yawk.lz4:lz4-java <= 1.11.3`, fixed in 1.11.4. Mindustry uses **1.10.2** (`build.gradle:377`).
- Breaks: Mostly integrity: another user on the same machine can swap the native library file in the shared temp folder before Mindustry loads it, this means their code would run inside the game or server. Confidentiality and availability are lost once their code runs. The attack vector is local, so this mostly applies to shared machines.
- **Reachable?** Yes. `LZ4Factory.fastestInstance()` at `net/ArcNetProvider.java:39-40` tries the native library first, which extracts it to `java.io.tmpdir`. That runs when the network layer starts, on both client and dedicated server (`Platform.getNet()` → `new ArcNetProvider()`; `ClientLauncher.java:148`, `server/.../ServerLauncher.java:29`).

**Rhino: [GHSA-3w8q-xq97-5j7x](https://github.com/advisories/GHSA-3w8q-xq97-5j7x) / CVE-2025-66453 (Low)**
- `toFixed()` high CPU use / DoS. Affected `org.mozilla:rhino < 1.7.14.1`.
- Mindustry uses `com.github.Anuken:rhino@32395f94`, a fork that declares `version=1.7.13-SNAPSHOT`. The vulnerable `DToA` code path is still in the jar and the fix class is not. *This is an inference: the advisory names `org.mozilla:rhino`, not the fork.*
- osv-scanner **missed** this, because the fork's package name does not match the advisory database.
- Reachable through mod JavaScript (`mod/Scripts.java:100`) and the server console `js` command (`ServerControl.java:667`).

### Provenance

- **In place:** Gradle wrapper validation (`.github/workflows/gradle-wrapper-validation.yml:9-10`), minimal workflow permissions (`deployment.yml:8`, `push.yml:5`, `pr.yml:5-6`), SHA-256 digests on GitHub release assets, and commit-hash coordinates for the jitpack dependencies.
- **Missing:** no signing, cosign, Sigstore, SLSA or attestation step in any workflow; GitHub has no attestation for the release jar (`gh api` returns 404); no `gradle/verification-metadata.xml`; jitpack builds jars on demand, so the commit hash pins the *source*, not the binary; `deployment.yml:25-33` clones Arc `master` at release time.
- **Could a user prove a release was built from its commit?** No. They are not signed. The SHA-256 hash only proves the download is the same file that was uploaded, not which commit or build process made it. 

### OWASP mapping and recommendation

- **A06 Vulnerable and Outdated Components:** lz4-java 1.10.2 is older than the fixed version 1.11.4, and the Rhino fork is still based on 1.7.13. The scanner did not even detect the Rhino issue because the fork's package name does not match the advisory, so outdated components can be hidden.
- **A08 Software and Data Integrity Failures:** Almost nothing checks integrity: only the Gradle wrapper is verified. No dependency verification, no signing of releases, no hash check on mod jars.
- **One change to the build or release process, and what it costs the maintainers:** Add actions/attest-build-provenance to deployment.yml so each release jar gets a signed record of which commit and workflow built it. This costs very little, only a few lines of YAML. It also needs the `id-token: write` and `attestations: write` permissions, which loosens the minimal permissions a little, and it only helps users who run `gh attestation verify`.

---

## Part 7: Implemented Control

**Commit:** [A5-Fix: Validate ping input in InputHandler (`b9da2d83`)](https://github.com/jaywilliams9999-sudo/Mindustry/commit/b9da2d83e80203ace6e202b5513fa3c732d815a1)

**Control:** server-side validation of location pings in `core/src/mindustry/input/InputHandler.java`, method `pingLocation`.

**Before** (`InputHandler.java:285-300` at `b7694bd9c1`): after the `allowAction` filter, the server did nothing with the ping. The generated handler then forwarded the client's original `text`, `x` and `y` to every other client.

```java
@Remote(called = Loc.server, targets = Loc.both, forward = true)
public static void pingLocation(Player player, float x, float y, @Nullable String text){
    if(net.server() && !netServer.admins.allowAction(player, ActionType.pingLocation, event -> {
        event.pingX = x;
        event.pingY = y;
        event.pingText = text;
    })) throw new ValidateException(player, "Player was not allowed to ping a location.");

    if(player != null && Vars.player != null && player.team() == Vars.player.team()){
        // ... display only; text trimmed here, on the receiving client
    }
}
```

**After** (`InputHandler.java:293-302`, 10 lines added):

```java
    //validate on the server, before the ping is forwarded to every other client
    if(net.server()){
        if(text != null && text.length() > maxPingTextLength){
            throw new ValidateException(player, "Ping text is longer than " + maxPingTextLength + " characters.");
        }
        if(!Float.isFinite(x) || !Float.isFinite(y)){
            throw new ValidateException(player, "Ping position is not a finite number.");
        }
    }
```

A `ValidateException` makes the server drop the packet (`core/src/mindustry/net/Net.java:356-358`). The generated `PingLocationCallPacket.handleServer()` only calls `Call.pingLocation__forward(...)` after the method returns, so a rejected ping is never forwarded. The normal client UI already limits ping text to `maxPingTextLength` (`input/DesktopInput.java:493`), so honest players are not affected.

**Build and tests:** `gradlew core:compileJava desktop:compileJava server:compileJava` succeeds. `gradlew tests:test`: 213 tests, 212 pass. The one failure, `ModTestAllure`, also fails on the unchanged code: it downloads a third-party mod from a GitHub URL that returns HTTP 404.

**What it closes:** misuse case MC3 (Abuse Ping Broadcast); crossing ⑤ (other clients → server), which protects crossing ⑥ (server → every client).

**Why here and not somewhere else:** There are a total of three places this fix could go. The attacker has full control of the sending client, so that's out. Each receiving client could also do the check, but then every client would have to do it correctly and all be updated. The server is the only place every ping has to pass through, and it already has the authority. A bad ping is stopped before it ever reaches other clients and is multiplied. 

**What it does not fix:** No rate limit, so as long as the pings are 40 characters or fewer, they will still come through. There are 12 other `forward = true` methods that still rely on checking their own input. Coordinates outside of the maps area are still accepted, as long as they are finite numbers. Pings are still sent to players on other teams, where filtering is only done on their side, this concern was raised in #11808.

---

## Part 8: Presentation Notes (2 minutes)

- Misuse case diagram + one misuse case: Show MC3. One troll's ping gets copied by the server to every other player, so their spam is multiplied.
- First mitigation and where it goes: T1, admin impersonation. The fix belongs in the server's identity check (Administration.isAdmin), because the server is what decides who is an admin.
- Dependency risk and whether it is reachable: lz4-java 1.10.2 has a High advisory (GHSA-mcr4-qmvw-px4g). It is reachable because the native library loads when networking starts, on both client and server.
- The control and the crossing it defends: Server-side ping validation in InputHandler.pingLocation. It stops bad pings at crossing ⑤, before they fan out to every client at ⑥.




























## AI Use Log: Security Analysis

**Tool:** Claude Code (Anthropic, model Claude Opus 5.5), run in my terminal inside my Mindustry fork.
**Dates:** 2026-11-03 to 2026-11-04

| # | What I asked the AI to do | What it produced | How I used it / what I changed | How it was verified |
|---|---|---|---|---|
| 1 | Read the assignment and do code reconnaissance | Research notes listing the places where data crosses a trust boundary (connect packet, `@Remote` calls, packet deserialization, admin requests, mod downloads, mod code, lz4 native library, CI/release), each with file and line references, plus a spot-check of what each one validates. Flagged the uuid/usid identity check as the main "trusts what it should verify" finding | Used the notes as the evidence base for Parts 1–4 | The AI read each cited file (e.g. `Administration.isAdmin` at `net/Administration.java:412-415`, the generated `PingLocationCallPacket` forward). All work was reading code only: no server or deployment was attacked or tested |
| 2 | Find two real security bugs (Part 5) | Issues #11776 (unbounded deserialization in TypeIO) and #11808 (ping `allowAction` check never ran on the server), with fix commits `4851440c` and `41bfecbe` | Kept both | Opened both issues and fix commits with `gh`, and checked with `git merge-base` that both fixes are in my fork. Confirmed Mindustry has no GitHub security advisories (`gh api` returned `[]`) |
| 3 | Generate the SBOM and find a vulnerable dependency (Part 6) | `docs/sbom.json` (CycloneDX 1.6, 40 components) from the CycloneDX Gradle plugin through an init script, so `build.gradle` is unchanged. osv-scanner results (7 findings). Found that Syft found no Maven dependencies, and that osv-scanner missed the Rhino advisory because Mindustry uses a fork with a different package name | Used lz4-java and Rhino as the two examples | **Every advisory was opened and read**: GHSA-mcr4-qmvw-px4g (lz4-java, affected ≤ 1.11.3, Mindustry uses 1.10.2) and GHSA-3w8q-xq97-5j7x (Rhino). The Rhino match is marked in the page as an inference, because the advisory names `org.mozilla:rhino`, not the fork. Reachability checked by reading `ArcNetProvider.java:39-40` and the launcher code. Provenance checked with `gh api` (no attestation, 404) and by reading the workflows |
| 4 | Draw the misuse case and trust boundary diagrams | `docs/misuse-case-diagram.mmd` (extends my A1b use cases with 3 attackers, 4 misuse cases and 5 controls) and `docs/trust-boundary-diagram.mmd` (zones A–E, 16 numbered crossings) | Kept both. Mermaid instead of PlantUML, because running the downloaded PlantUML jar was blocked by the tool's safety check. GitHub's wiki renders Mermaid natively | Rendered both with mermaid-cli and looked at the images. Fixed one error: other players' pings were first drawn going straight to the client, but they actually go through the server and are forwarded |
| 5 | Implement the control (Part 7) | **The AI wrote the code**: 10 lines in `InputHandler.pingLocation` that reject, on the server, ping text longer than `maxPingTextLength` and non-finite coordinates, before the ping is forwarded | Kept the code. Commit `A5-Fix: Validate ping input in InputHandler` (b9da2d83) | Compiled `core`, `desktop`, `server` (rebuilt again right before committing). `gradlew tests:test`: 212/213 pass; the one failure, `ModTestAllure`, also fails on the unchanged code (third-party download returns HTTP 404). Checked that a `ValidateException` stops the generated forward (`Net.java:356-358`) and that the normal client UI already limits text to 40 characters |
| 6 | Set up the wiki page | `Security-Analysis.md` skeleton with both diagrams, the crossing/validation table, and the evidence for Parts 5–7, with TODO markers for the analysis | Filled in the TODOs (see below) | — |
| 7 | Help me write the analysis | Hints, then **draft sentences** for Part 2 (MC1, MC3), Part 4 (threat model), Part 5 (root cause, narrow vs structural, OWASP), Part 6 (gap, CIA, provenance, A06/A08, recommendation), Part 7 ("why here", "what it does not fix") and Part 8 | Wrote Part 3 and the MC1 attacker/steps/consequence myself, and rewrote most of the drafts in my own words (Part 4 T1, MC3 attacker and consequence, Part 5 OWASP reasons, Part 6, Part 7, Part 8). Some sentences, especially in Part 5 and Part 4 T2/T3, stayed close to the AI's draft | After each section the AI checked my text against the code and pointed out errors, which I fixed or asked it to fix: the server holds the *public* key, not the private one; "the check was never added" → "never ran on the server"; "the key only proves…" → the SHA-256 hash, which proves the file but not the build; and overstated A08 wording |
| 8 | Make the commits | Two commits: `A5: Add security analysis and misuse cases` (21ccdabb, diagrams + SBOM) and `A5-Fix: Validate ping input in InputHandler` (b9da2d83, code only), leaving out the build-generated `classids.properties`. Pushed to my fork only; no pull request to upstream | — | Checked `git status` and `git log` so each commit holds only its own files |

**What I did without AI:** rewrote the analysis, published the wiki, prepared the presentation.

**Reflection:**
The AI did a great job at finding things fast, but some of its explanations did not really make sense. Required some extra reading and understanding to write them in a way that makes sense in my opinion. 
