# Counterweight Escape — The City That Pulled the Sky

**A 2.5D story-driven counterweight and pulley puzzle adventure.** You are Kip, a tiny maintenance creature who wakes at the flooding bottom of a colossal hanging tower city after a mechanical failure. Rig weights, pulleys, ropes and hub links so every lift, bridge, garden and home rises together — because in a city built on balance, **to rise, something else must fall.**

> **Repository status:** this repository contains the complete **design and build plan package** (Standard preset) under [`.docs/gameplan/`](.docs/gameplan/). There is **no Unity project or runnable build yet**. All design deliverables are complete and internally validated; build, device, legal, store and playtest verification are explicitly `HOLD` (see [PROGRESS.md](.docs/gameplan/PROGRESS.md)).

---

## At a glance

| Item | Summary |
|---|---|
| Studio / org | WaterWheelSite |
| Genre | Puzzle (interconnected counterweight/rope reasoning) + story adventure |
| Dimension / camera | 2.5D soft-3D-look 2D sprites on layered vertical tower planes; side-view 20×12 board |
| Chapters | 1 The Bottom Floor · 2 The Hanging Districts · 3 The Great Mechanism · 4 The Final Counterweight |
| Content | 24 handcrafted rooms (4×6), 35 story beats, 4 mysteries, 2 companions (Pim, Bram), 1 equal binary Final Choice with 2 hopeful epilogues, 24 permanent world landmarks |
| Rules | Hub power = weight × (1 + pulley kits) + incoming; structures funded lightest-first; spare power passes along links at half strength; complete iff every required structure is up; **no fail state, no timers** |
| Controls | Touch, mouse and keyboard/focus parity; 14 controls `CTRL-01..014` |
| Screens | 19 `SCR-*` screens |
| Art / audio plan | 132 AST asset IDs (228 generated visual outputs + 17 character sheets = 245 images), 138 animations, 78 SFX base IDs / 126 files, 16 music tracks/layers, 7 optional haptics — **387 standalone generation prompts**, 0 missing, 0 failures |
| Tests / traceability | 118 test cases (45 P0), 32 requirements, 172 traceability rows, 36-row ethics audit (0 FIX at design) |
| Verification done | Design-time only: `cw_core` integer simulator + BFS solver verified all 24 rooms (24/24 solved), JSON/data checks, string-length checks, asset-prompt coverage, package validator (0 issues) |
| Not verified yet | Unity build, prototype, playtests, device/performance, accessibility device passes, audio mix, legal/trademark/ratings, store submission — all `HOLD` |

---

## Read the design package

Start here:

1. **[GAME-DESIGN.md](.docs/gameplan/GAME-DESIGN.md)** — the complete master document (summaries, decisions, counts, gate status and self-check).
2. **[PROGRESS.md](.docs/gameplan/PROGRESS.md)** — gate checklist, batches, open counts and next actions.
3. **[profile.md](.docs/gameplan/profile.md)** — pitch, classification axes, Experience Hypothesis, Player Needs Profile.
4. **[mechanics.md](.docs/gameplan/mechanics.md)** — exact rig rules, controls, state machine, worked examples.
5. **[levels.md](.docs/gameplan/levels.md)** — 24 rooms, 9 full sample maps, verified intended rigs, 3-tier hints, Final Choice content, JSON schema.

### Full package map

| File | What it owns |
|---|---|
| [GAME-DESIGN.md](.docs/gameplan/GAME-DESIGN.md) | Master document rebuilt from the whole package; gate status; final self-check |
| [PROGRESS.md](.docs/gameplan/PROGRESS.md) | Gate/batch checklist, counts, next actions |
| [profile.md](.docs/gameplan/profile.md) | Game Profile, classification, Experience Hypothesis, smallest prototype |
| [module-activation.md](.docs/gameplan/module-activation.md) | 18 ACTIVE / 5 NOT APPLICABLE / 0 BLOCKED modules with reasons |
| [reuse-register.csv](.docs/gameplan/reuse-register.csv) | Gate 2 org reuse audit (22 rows: 17 NEW / 2 REUSE / 1 CONFIGURE / 2 COMPOSE) |
| [mechanics.md](.docs/gameplan/mechanics.md) | Rig rules, evaluation, controls `CTRL-01..014`, state machine, determinism |
| [reward-map.md](.docs/gameplan/reward-map.md) | 5-step colour-combo ladder and 24 reward rows `DM-001..024` |
| [ethics-audit.md](.docs/gameplan/ethics-audit.md) | 36-row audit against `EQ-01..EQ-21` and Thank-You test |
| [narrative.md](.docs/gameplan/narrative.md) | World, 4 characters, 4 mysteries, 35 beats `STB-001..035`, Final Choice & epilogues |
| [levels.md](.docs/gameplan/levels.md) | 24 rooms, sample maps, verified solutions, hints, data schema |
| [data/rooms/rooms_ch1_ch2.json](.docs/gameplan/data/rooms/rooms_ch1_ch2.json) | Chapters 1–2 room data (12 rooms, intended rigs, hints) |
| [data/rooms/rooms_ch3_ch4.json](.docs/gameplan/data/rooms/rooms_ch3_ch4.json) | Chapters 3–4 room data (12 rooms, intended rigs, hints) |
| [screens-and-ui.md](.docs/gameplan/screens-and-ui.md) | 19 screens, navigation, layout, 2.5D look table, tokens, components, copy |
| [art-assets.md](.docs/gameplan/art-assets.md) | Art direction, asset contract, complete `AST-*` register, atlases/budgets, placeholders |
| [animation-audio.md](.docs/gameplan/animation-audio.md) | 138 animations, SFX/music/haptics registers, mix and reduced-motion rules |
| [analytics-privacy.md](.docs/gameplan/analytics-privacy.md) | 30 consent-gated events, privacy model and policy outline |
| [technical-plan.md](.docs/gameplan/technical-plan.md) | Unity architecture, deterministic C# port, budgets, CI, M0–M5 plan |
| [accessibility-localization.md](.docs/gameplan/accessibility-localization.md) | 18 measurable accessibility requirements, localization readiness |
| [test-notes.md](.docs/gameplan/test-notes.md) | 118 test cases, Gate 4 prototype protocol, playtest plans, gate records |
| [release-legal.md](.docs/gameplan/release-legal.md) | Store copy, ratings/privacy prep, licences `LIC-001..014`, production & 90-day plan |
| [asset-engine.md](.docs/gameplan/asset-engine.md) | Mandatory prompt pack: 387 standalone prompts + procedural/source-only tables + coverage audit |
| [registers/](.docs/gameplan/registers/) | Requirements, assumptions, decisions, open questions, risks, policies, ID registry, traceability |
| [deliverable-manifest.md](.docs/gameplan/deliverable-manifest.md) | Every required deliverable with status (`Written` / `N/A — reason`) |

---

## Honest status (as of 2026-12-23)

- **Gate 1 — Understand:** PASS (design).
- **Gate 2 — Reuse audit:** PASS (design).
- **Gate 3 — Design:** PASS (design) — all 18 active modules delivered; design-time data/rule/string/prompt checks passed; package validator 0 issues.
- **Gate 4 — Prototype result:** `HOLD — awaiting prototype test results` (`OQ-013`). No prototype build or playtest has been run.
- **Gate 5 — Production plan & traceability:** PASS (design).
- **Gate 6 — Release readiness:** `HOLD — verification pending`.
- **Build start (M0):** `HOLD — awaiting explicit user acceptance and go-ahead`; the one-go instruction is recorded as permission to finish the design, not as sign-off for open defaults (`DEC-021`).

Open defaults to confirm before build: `ASM-001..018` / `OQ-001..012` (preset, platform priority, business model, age band, visual style, names/tone, audio direction, accessibility/localization scope, team/timing).

---

## Verification at design stage

The design rules and all 24 rooms were authored and checked with a pure-Python deterministic simulator and BFS solver (`cw_core.py` / `rooms_cw.py`, host tooling outside this repo):

- 24/24 rooms solved from their `initialRig`; intended edit counts 2–5; total 14,102 evaluated rigs; 0 unsolved.
- Every intended rig evaluates COMPLETE with all required structures UP; `final_choice` equal-dignity rules specified.
- Story beats (35 × 2 lines ≤120 chars), tutorial prompts (15 ≤80 chars), asset manifests (132 AST IDs, 138 ANM, 78 SFX base/126 files, 16 MUS), prompt pack (387 prompts, 0 missing, 0 failures) and traceability (172 rows) validated.
- **This is design-time verification only** — it does not claim a Unity build, player test, device run, audio mix, legal clearance or store acceptance.

---

## Fonts and licences

Fredoka and Nunito Sans are planned under the SIL Open Font License 1.1 (licence files to be downloaded and archived at M0; `LIC-001`, `LIC-002`). All other art, music and sound are planned as original project-owned assets (see [release-legal.md](.docs/gameplan/release-legal.md) §5). No font binaries or generated art/audio are included in this design-only repository yet.

© WaterWheelSite
