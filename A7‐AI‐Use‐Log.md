## AI Use Log: Automated Testing

**Tool:** Claude Code (Anthropic, model Claude Opus 5.5), run in my terminal inside my Mindustry fork.
**Dates:** 2026-11-12 to 2026-11-13

| # | What I asked the AI to do | What it produced | How I used it / what I changed | How it was verified |
|---|---|---|---|---|
| 1 | Read the assignment and measure coverage (Part 1) | A JaCoCo init script (`docs/jacoco-init.gradle`, so `build.gradle` is unchanged) and the baseline report in `docs/coverage-before`: 27.0% line, 9.7% branch. Pointed out classes "covered" with no assertions (`LAccess` 100%, `LogicOp` 98%) | Kept it. Left out the 40 MB per-line HTML pages and kept the CSV and summary pages | Ran the full suite (213 tests, 212 pass, `ModTestAllure` HTTP 404) and computed the totals from the CSV |
| 2 | Choose and characterize three components (Part 2) | Recommended `Administration`, `Schematics` and `TypeIO` from the coverage report. **The AI wrote the 50 tests** (`AdministrationTests`, `SchematicsTests`, `TypeIOObjectTests`) | Accepted the three components. Commit `A7-Tests` (ee0bbe97) | **Two of its first tests were wrong**: it assumed `Schematics.rotate` keeps width and height (it swaps them on lines it had not read), and it trusted a stale Javadoc saying base64 starts with `bXNjaAB`. Both failed on the first run and were corrected to match the code. All 50 then passed |
| 3 | Find a defect and run Red/Green/Refactor (Part 3) | Found the `searchNames` case bug while reading `Administration`; checked the upstream issue tracker for a reproducible open bug first and found none that fit. Wrote the red test, the one-line fix and the refactor | Commits `A7-Red` (f38a78ed), `A7-Green` (f604f1da), `A7-Refactor` (11b68f66) | Red failed for the right reason (`expected: <1> but was: <0>` on the capital search only). Green and Refactor each ran the whole suite: 264 tests, 263 pass, `ModTestAllure` 404 confirmed from the report. Git confirmed the test files were unchanged by the refactor. The AI's first refactor plan would have removed a double `stripColors` that might change behavior, so it was dropped |
| 4 | Re-measure coverage and draft Part 4 | `docs/coverage-after` (27.3% line, 10.0% branch; `Administration` 11% → 62%) and a table of testability obstacles with GRASP principles | Kept the coverage report; reviewed the testability table and kept it | Line numbers in the table checked against the code after the refactor (two were off by 7 and fixed) |
| 5 | Set up the wiki page | `A7-Automated-Testing.md` with facts, links and TODOs for my answers | Wrote the Part 5 answers, the coverage reading, the upstream decision and the Testing Evolution section myself | — |

**What I did without AI:** Wrote the Part 1 and Part 4 answers, the Part 5 write-up and the Testing Evolution section; published the wiki.

**Reflection:**
The AI was fast at writing tests, but two of its first tests were wrong because it guessed how `rotate` worked and trusted an out-of-date comment instead of reading the code. That taught me that characterization tests have to be based on what happens when running the code. Comments, or assumptions on system behavior can often be wrong, especially on a project worked on by so many people.


