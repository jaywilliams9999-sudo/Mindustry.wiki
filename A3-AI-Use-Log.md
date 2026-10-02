## AI Use Log: Logical Architecture and Interaction Diagrams

**Tool:** Claude Code (Anthropic, model Claude Opus 5.5), run in my terminal inside my Mindustry fork.
**Dates:** 2026-10-01

| # | What I asked the AI to do | What it produced | How I used it / what I changed | How it was verified |
|---|---|---|---|---|
| 1 | Read the assignment and work out the architectural style from the code | A script that counts `import mindustry.<pkg>` lines between every pair of packages in `core/src/mindustry`, plus Gradle module dependencies from `build.gradle`. Result: hybrid (layered modules, loosely layered core, client-server, event-driven, `Vars` service locator) | Kept the style paragraph as drafted | Counts come from the script's output (`world → ui` = 53 files, `Vars.*` in 339 of 823). The AI cited the lines it used (`Block.java:27,31`, `build.gradle:255-261`) |
| 2 | Draw the logical architecture diagram | `docs/logical-architecture.mmd`: 5 layers plus Arc, real package and class names, red dashed arrows for the upward imports | Kept the diagram. Layers were assigned by measured import direction, not by package name | Rendered with mermaid-cli (pointed at Edge because puppeteer's Chrome was missing) |
| 3 | Draw two interaction diagrams, one expanding an SSD event | `docs/sd-research-technology.mmd` (expands `research(technologyId)` from SSD 2) and `docs/sd-confirm-launch.mmd` (expands `confirmLaunch(loadoutId)` from SSD 1) | Kept both diagrams. The AI picked `confirmLaunch` as the second operation because it crosses more layers (ui → game → core → world) | Every participant is a class I can open. Each message traced to a line (table under Diagram 1, code list under Diagram 2). Rendered both |
| 4 | Find an architectural concern and GRASP examples | Concern: `world/Block.java` imports `mindustry.ui` and builds `Bar`/`Fonts` widgets. GRASP: Information Expert (`UnlockableContent.unlock`), Protected Variations (`Net.NetProvider`), violation of Information Expert (`ResearchDialog.View.spend`) | Kept the concern and the three GRASP findings. Wrote the Part 4 "What it costs" paragraph myself | The AI re-checked its cited line numbers with `sed -n` and fixed three wrong ones (`ResearchDialog.java:582`, `248-292`, `Block.java:714`) |

**What I did without AI:** Wrote the Part 4 "What it costs" paragraph. Published wiki updates. Made a small presentation because I will miss presenting day. 

**Reflection:**
Pointing out a dependency is a straightforward mechanical task, like simply noting that Block.java imports UI elements. Explaining the cost is much harder because it requires translating that mechanical fact into real-world engineering pain, such as the inability to run unit tests without a graphics context.