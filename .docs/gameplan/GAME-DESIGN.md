# GAME-DESIGN.md — Counterweight Escape — The City That Pulled the Sky

**Complete master design and build-plan document (Standard preset) — rebuilt from the full package on 2026-12-23.**

## Document control

| Field | Value |
|---|---|
| Game | Counterweight Escape — The City That Pulled the Sky |
| Org / repository | WaterWheelSite / `WaterWheelSite/counterweight-escape` (created 2026-12-23; HTTP 201) |
| Output root | `.docs/gameplan/` (full package, 32 files incl. 2 JSON data files and 8 register files) |
| Preset | Standard (`ASM-001`; one-go mode `DEC-001`, `DEC-021`) |
| Classification axes | Puzzle + story adventure · level session by chapter · 4×6 rooms · 2.5D soft-3D-look 2D sprites on layered vertical planes · side-view 20×12 board · rig configuration + Engage Brake · character-led linear story with one equal binary Final Choice · layered complexity · mobile landscape primary + desktop secondary (`ASM-002`) · premium one-off (`ASM-003`) |
| Engine / target | Unity 6 LTS URP 2D, C# IL2CPP, Android/iOS + Windows/macOS (`ASM-006`) — design only, no Unity project exists yet |
| Evidence status | Design-time checks executed: `cw_core` 24/24 rooms solved (total 14,102 evaluated rigs, max 10,770 on LVL-04-06), JSON/data/string/prompt/package validation (0 issues). No build, device, audio, legal, store or playtest evidence exists. |
| Gate status | Gate 1 PASS (design) · Gate 2 PASS · Gate 3 PASS (design) · Gate 4 **HOLD — awaiting prototype test results** (`OQ-013`) · Gate 5 PASS (design) · Gate 6 **HOLD — verification pending** · Build start (M0) **HOLD — awaiting user acceptance and explicit go-ahead** (`DEC-021`) |
| Open defaults | 18 assumptions `ASM-001..018`, 12 open questions `OQ-001..012` (all Open defaults), 13th `OQ-013` prototype HOLD; 14 risks Open; 0 user-confirmed defaults |

**How to read this document:** it is the single master summary. Each section names its owning file(s) for full detail; rule ownership is never duplicated. All counts are reconciled with `registers/id-registry.md` and the package validator.

---

## 1. Executive summary

**Counterweight Escape** is a handcrafted 2.5D puzzle adventure set in **the Spire**, a colossal vertical tower city hanging from ropes, pulleys and counterweights. **Kip**, a tiny brass-and-teal maintenance creature, wakes at the flooding Bottom Floor after **the Great Slackening** and climbs through four chapters — **The Bottom Floor**, **The Hanging Districts**, **The Great Mechanism**, **The Final Counterweight** — reactivating the counterweight system district by district. Every structure is connected: lifting one raises or lowers another. Every rescue has a consequence, made visible in the **Consequence Ledger** and in the permanent awakening of a landmark (`WR-001..024`). At the Control Spire, the kind Steward reveals the truth: the tower is a giant machine built as a refuge from the Wide and as a lock keeping the gentle colossus **the Cradled** asleep beneath its foundations. Kip makes an equal, untimed Final Choice: **OPEN THE CROWN** (release the Cradled; the tower rises into a clearing dawn) or **KEEP THE BALANCE** (hold the lock; the tower remains a safe lantern-lit refuge and the Cradled sleeps on). Both epilogues are hopeful.

**Core loop:** Read the hubs, weights, pulley kits, ropes, structures and demands → Rig (place weights/kits, rope structures to hub drive ports, link hubs Out→In) → **Engage Brake** → Watch hubs resolve in chain order and structures rise or stay down → Read COMPLETE or the Consequence Ledger's named downed structures → Adjust (rig kept) → World awakens. **No fail state, no timers, no lives, no ads/IAP.**

**Core identity (brief):** *"To rise in a world built on balance, something else must fall."*

**Experience Hypothesis (falsifiable):** For curious puzzle-adventure players aged 13+ who enjoy clever machines, cosy worlds and stories about interdependence, Counterweight Escape delivers the feeling of being Kip, a tiny maintenance creature who rigs interconnected hubs, counterweights, pulleys and ropes so that every lift, bridge, garden and home in a room rises together, through placing counterweights and pulley kits, roping structures to hub drive ports and linking hubs before pressing Engage Brake, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal and how a counterweight, pulley kit and rope raise a structure in the first two prototype rooms unaided, at least 4 of 5 can explain without prompting why raising one structure left another down and how their rig changed the outcome, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers.

---

## 2. Profile, classification and module activation

**Owning files:** `profile.md`, `module-activation.md`.

**Player Needs Profile:** Competence (visible hub arithmetic weight × ratio, exact diagnostics, Clean Rig), Autonomy (free rig edits, Undo ≥256, Rewind/Clear, no fail/timer, equal untimed Final Choice), Relatedness (Pim the lamplighter joins after `LVL-02-03`, Bram the garden-keeper after `LVL-03-02`; the Steward is kind; districts are lit homes), Curiosity (four mysteries `MYS-001..004`), Ownership (24 permanent world landmarks `WR-001..024`), Mastery (2–5 edit rooms, relief rooms, ease-in/out curve). Full Psych Rationale and evidence strengths in `profile.md` §4, `mechanics.md` §1 and `ethics-audit.md` `ETH-016`.

**One thing that must be fun:** the "aha + clunk" of finding the one rig where every required structure rises together. **Largest design risk:** rules feel like arithmetic or hints miscalibrate (`RSK-001`, `RSK-002`). **Largest technical risk:** C# port parity / mobile memory & GC (`RSK-003`, `RSK-004`). **Smallest prototype:** 4 rooms (`LVL-01-01`, `LVL-01-03`, `LVL-01-04`, `LVL-02-03`) with 5 target players (protocol in `test-notes.md` §3; not run yet — `HOLD`, `OQ-013`).

| Module | Status | Reason / deliverables |
|---|---|---|
| Game understanding and profile | ACTIVE | Gate 1 profile, classification axes, falsifiable hypothesis, smallest prototype — `profile.md` |
| Mechanics and interaction | ACTIVE | 20×12 rig board, hubs/weights/pulleys/ropes/links, integer evaluation, 14 controls, 15 tutorial prompts, 3-tier solver hints — `mechanics.md` |
| UI and screens | ACTIVE | 19 screens, navigation, layout, 2.5D look, tokens, components, copy — `screens-and-ui.md` |
| Player experience | ACTIVE | Player Needs Profile, player promise, core loop, Psych Rationale — `profile.md; mechanics.md` |
| Prototype and validation | ACTIVE | Gate 4 5-player protocol, rounds, gate records — `test-notes.md; PROGRESS.md` |
| Reuse audit | ACTIVE | Org check 79 repos before creation; 11 repo trees inspected; 22-row register — `reuse-register.csv` |
| Technical architecture | ACTIVE | Unity 6 LTS URP 2D, pure C# RigEngine port, JSON rooms, BFS hint adapter, save, budgets, CI — `technical-plan.md` |
| Art and asset pipeline | ACTIVE | 2.5D vertical tower art, 4 chapter palettes, layered ENV, world-awake kits, 132 AST IDs — `art-assets.md` |
| QA and playtesting | ACTIVE | 118 test cases, prototype protocol, Round 1/2 plans — `test-notes.md` |
| Accessibility and localization | ACTIVE | ACC-01..18, 7 layout cases, reduced motion, sound-off, keyboard, screen reader, English launch — `accessibility-localization.md` |
| Ethics | ACTIVE | 36-row audit EQ-01..21, Thank-You test, final-choice neutrality, gentle consequences — `ethics-audit.md` |
| Game feel and reward | ACTIVE | 5-step ladder, pitch pairing, quiet dip, 24 DM rows — `reward-map.md` |
| Level and content design | ACTIVE | 4×6=24 rooms, 9 full + 15 compact, 2 JSON chunks, all BFS-verified — `levels.md; data/rooms/*.json` |
| Narrative and world | ACTIVE | The Spire, the Cradled, the Wide; 4 characters; 4 mysteries; 35 beats; Final Choice + epilogues — `narrative.md` |
| Animation and audio | ACTIVE | 138 ANM, 78 SFX base/126 files, 16 MUS, 7 HAP, mix and reduced motion — `animation-audio.md` |
| Analytics and privacy | ACTIVE | 30 consent-gated events, default-off consent, local queue, privacy outline — `analytics-privacy.md` |
| Release and legal | ACTIVE | Store copy, ratings/privacy prep, LIC-001..014, production and 90-day plan — `release-legal.md` |
| Asset prompts | ACTIVE | 387 standalone generation prompts, 121 procedural rows, 8 source-only; 0 missing, 0 failures — `asset-engine.md` |
| Progression and economy | NOT APPLICABLE | No currency, upgrades, shops or economy; linear room/chapter unlock and cosmetic stars owned by level/mechanics; story flags are not currency — `—` |
| Simulation and systems | NOT APPLICABLE | Deterministic rig rules owned by mechanics.md; no autonomous agents, resource flows, schedules or physics beyond authored integer rules — `—` |
| AI and procedural systems | NOT APPLICABLE | All 24 rooms handcrafted; BFS solver is a design-time/CI and hint tool, not game AI or procedural generation — `—` |
| Monetization and live ops | NOT APPLICABLE | Premium one-off assumed (ASM-003, OQ-002); no ads, IAP, events or live ops requested — `—` |
| Retention | NOT APPLICABLE | Story-driven premium adventure; no daily loop, streaks, events or notifications; closure owned by reward/mechanics; activate if user requests return hooks — `—` |

**Counts:** 18 ACTIVE · 5 NOT APPLICABLE · 0 BLOCKED. Every N/A reason is also recorded in `deliverable-manifest.md` and §3 below.

---

## 3. Reuse audit summary (Gate 2)

**Owning file:** `reuse-register.csv` (22 rows: **17 NEW / 2 REUSE / 1 CONFIGURE / 2 COMPOSE**). Evidence: GitHub org listing 2026-12-23 (79 repos before creation; no counterweight/pulley repo existed → created `counterweight-escape`, HTTP 201) and 11 org repo trees inspected via API (sibling design packages 30–32 files each with 0 runtime assets; `glowcatch` 1 `.cs`; `game-dev-unity-skills` 458 files incl. 50 web-portal `.cs`; `unity-publishing-pipeline` 163 files incl. 33 `.py`/19 `.asset`).

- **REUSE (2):** `CW-SKILLS-01` engineering/Unity conventions reference; `CW-FONTS-01` Fredoka + Nunito Sans under SIL OFL 1.1 (licence files to download/verify at M0).
- **CONFIGURE (1):** `CW-PIPE-01` `unity-publishing-pipeline` orchestrator/release gates for this project's targets (configure at M0/M4).
- **COMPOSE (2):** `CW-RIGGUIDE-01` How to Play/Rig Guide + tutorial coach; `CW-FEEL-01` game-feel reward ladder + tween/pooled VFX.
- **NEW (17):** rig domains/evaluator, room data, solver/hint adapter, Unity scaffold, save, UI kit, AST art (UI/MAP/characters/ENV/SFX/music/FX), analytics+consent, accessibility, localization, store kit, design-time verification harness.

---

## 4. Core mechanics (`mechanics.md`)

**Board:** vertical 20×12 cell slice; hubs `H1..H4` (max 3 in authored rooms), baskets 0–2, pulley slots 0–2, player drive ports 0–2, one Out and one In link port. Counterweights loose, mass 1–8. Pulley Kits loose, identical, each filled slot adds +1 ratio (ratio 1–3). Structures: `lift`, `bridge`, `garden`, `homes`, `gate`, `pump`, `workshop`, `signal`; each has integer demand 1–9, `required` flag, optional `lockedHub`. Each structure has one rope pluggable into a hub drive port (attach/redirect/detach).

**Evaluation (integer only, deterministic):**

1. `W_h` = sum of counterweight masses in hub h's baskets. `R_h` = 1 + pulley kits in hub h's pulley slots.
2. Links form disjoint acyclic chains (Out ≤1, In ≤1, no self-link, no cycle). Process heads → tails; incoming starts 0.
3. `Available_h = W_h × R_h + Incoming_h`.
4. Attached structures sorted by `(demand asc, structure id asc)`; walk with remainder = Available; fund each while remainder ≥ demand, then stop at the first unfunded structure (all later demands are ≥). Funded → UP, remaining → DOWN.
5. Surplus = remainder; if h has an outgoing link `h→t`, then `Incoming_t = floor(surplus / 2)`.
6. **COMPLETE iff every `required: true` structure is UP.** Optional structures never block but consume power if roped; a hub with attached optional structures can push required demands down.

**Worked examples (all verified in `cw_core`):** (a) `LVL-01-03`: H1 W1 mass 3 + kit (power 6), Garden 2 and Bridge 3 attached → sorted [Garden 2, Bridge 3]: 6→4→1, both UP. Without the kit (power 3): Garden 2 UP, Bridge 3 DOWN (ledger names Footbridge). (b) `LVL-01-06`: H1 mass 3 + kit = 6 funds Bridge 4, surplus 2 → link sends 1 → H2 funds Homes 1. (c) `LVL-03-03`: H1 mass 8 + kit = 16 → link to H2 sends 8; H2 funds Garden 3, surplus 5 → link to H3 sends 2; H3 funds Lift 2. (d) `LVL-04-03`: H1 16 funds Lift 8, surplus 8 → link sends 4 to H2; H2 (W 4 + incoming 4 = 8) funds Homes 5, surplus 3 → sends 1 to H3; H3 Garden 1. Direct H1→H3 would starve Homes and fail.

**Controls `CTRL-01..014`:** 01 pick/place counterweight; 02 pick/place pulley kit; 03 select structure/rope; 04 attach or redirect rope; 05 detach rope; 06 create transfer link / select link; 07 delete selected link; 08 Engage Brake; 09 Speed ×1/×2/×4 & skip; 10 Rewind structures (keep rig); 11 Undo (≥256); 12 Clear rig; 13 Hint (T1→T2→T3); 14 Pause / Back / cancel selection. Pointer tap-to-target + full keyboard-focus parity (no drag-only, timing or double-tap; 96×96 px targets; Esc cancels selection then pauses; 200 ms debounce).

**State flow:** `RoomIntro` → `Editing` ↔ `Resolving` → `Result` (COMPLETE → world-awake vignette → `RoomComplete`; INCOMPLETE → chip 1.6 s → auto-return to Editing with rig kept) with `Paused`, `Story`, `CompanionCard`, `FinalChoice`, `Epilogue` overlays. Resolve timeline normal speed ≤2.4 s (brake pull 160 ms, hub 180 ms, flow 360 ms, structures 480–520 ms staggered 90 ms); speed/skip/reduced motion never alter outcomes.

**Forgiveness & stars:** no fail/timer/lives/luck; Rewind keeps rig; Clear removes loose items/ropes/links but keeps locked ropes; Reset/Replay restores `initialRig` ≤1 s; stars cosmetic — 3★ Clean Rig (0 hints, 0 Clears, 1 Engage), 2★ ≤1 hint or ≤1 Clear, 1★ complete; best kept; stars never gate.

**Hints & auto-assist:** Tier 1 idea, Tier 2 concrete steer (authored), Tier 3 = next single edit from the current rig by deterministic BFS (`cw_core.Room.solve`, cap 500,000, highlight 2.5 s, never auto-applied). Auto-assist: Hint bulb pulse after 120 s idle (max once/5 min); Tier-1 offer after 3 consecutive INCOMPLETE results; nudges toggleable. All hints free/unlimited.

**Determinism:** no random numbers; pure integer evaluation; design-time `cw_core` verified all 24 rooms (24/24 solved; total 14,102 rig evaluations; max 10,770 on LVL-04-06; 0 unsolved). Runtime C# parity is `HOLD` until M1.

---

## 5. Levels and content (`levels.md`, `data/rooms/*.json`)

**24 rooms in 4 chapters × 6**, all with BFS-verified intended solutions and hints. JSON chunks: `data/rooms/rooms_ch1_ch2.json` (12 rooms) and `data/rooms/rooms_ch3_ch4.json` (12 rooms), schema `schemaVersion:1`, `engineRules:"cw_v1"`, with `hubs`, `weights`, `pulleys`, `structures`, `initialRig`, `intended` (actions, rig, editCount, evaluation, verifiedWith) and `hints` (tier1, tier2, tier3 list).

| Order | Room | Chapter | Tier / Type | Required structures | Intended edits | Landmark | Beat |
|---|---|---|---|---|---|---|---|
| 1 | `LVL-01-01` First Haul | CHP-01 | Tutorial / Tutorial | 1 (0 optional) | 2 | `WR-001` | `STB-003` |
| 2 | `LVL-01-02` Give Me Leverage | CHP-01 | Easy / Standard | 1 (0 optional) | 3 | `WR-002` | `STB-004` |
| 3 | `LVL-01-03` Bridge and Breakfast | CHP-01 | Easy / Standard | 2 (0 optional) | 3 | `WR-003` | `STB-005` |
| 4 | `LVL-01-04` The Transfer Line | CHP-01 | Easy / Story | 1 (0 optional) | 2 | `WR-004` | `STB-006` |
| 5 | `LVL-01-05` Which Rope Where | CHP-01 | Easy / Standard | 2 (0 optional) | 2 | `WR-005` | `STB-007` |
| 6 | `LVL-01-06` The Basement Lock | CHP-01 | Easy / Finale | 2 (0 optional) | 3 | `WR-006` | `STB-008` |
| 7 | `LVL-02-01` The Hanging Gate | CHP-02 | Easy / Tutorial | 2 (0 optional) | 3 | `WR-007` | `STB-011` |
| 8 | `LVL-02-02` Counterflow | CHP-02 | Easy / Standard | 2 (0 optional) | 3 | `WR-008` | `STB-012` |
| 9 | `LVL-02-03` The Flooded Row | CHP-02 | Medium / Story | 2 (0 optional) | 3 | `WR-009` | `STB-013` |
| 10 | `LVL-02-04` The Workshop Line | CHP-02 | Medium / Standard | 2 (0 optional) | 3 | `WR-010` | `STB-014` |
| 11 | `LVL-02-05` A Light Load | CHP-02 | Easy / Relief | 2 (0 optional) | 2 | `WR-011` | `STB-015` |
| 12 | `LVL-02-06` The Hanging Districts | CHP-02 | Medium / Finale | 3 (0 optional) | 3 | `WR-012` | `STB-016` |
| 13 | `LVL-03-01` The First Counterweight | CHP-03 | Medium / Tutorial | 1 (0 optional) | 4 | `WR-013` | `STB-019` |
| 14 | `LVL-03-02` Two Districts, One Weight | CHP-03 | Medium / Standard | 2 (0 optional) | 3 | `WR-014` | `STB-020` |
| 15 | `LVL-03-03` The Chain | CHP-03 | Medium / Standard | 2 (0 optional) | 3 | `WR-015` | `STB-021` |
| 16 | `LVL-03-04` The Keeper's Counterweight | CHP-03 | Hard / Story | 2 (0 optional) | 3 | `WR-016` | `STB-022` |
| 17 | `LVL-03-05` A Steady Load | CHP-03 | Easy / Relief | 2 (0 optional) | 3 | `WR-017` | `STB-023` |
| 18 | `LVL-03-06` The Great Mechanism | CHP-03 | Hard / Finale | 3 (0 optional) | 4 | `WR-018` | `STB-024` |
| 19 | `LVL-04-01` The Control Lift | CHP-04 | Medium / Tutorial | 2 (0 optional) | 3 | `WR-019` | `STB-027` |
| 20 | `LVL-04-02` Two Districts | CHP-04 | Hard / Standard | 3 (0 optional) | 4 | `WR-020` | `STB-028` |
| 21 | `LVL-04-03` The Great Chain | CHP-04 | Hard / Story | 3 (0 optional) | 4 | `WR-021` | `STB-029` |
| 22 | `LVL-04-04` A Quiet Morning | CHP-04 | Easy / Relief | 2 (0 optional) | 3 | `WR-022` | `STB-030` |
| 23 | `LVL-04-05` The Great Mechanism Stirs | CHP-04 | Hard / Standard | 2 (0 optional) | 4 | `WR-023` | `STB-031` |
| 24 | `LVL-04-06` The Final Counterweight | CHP-04 | Expert / Finale | 3 (1 optional) | 5 | `WR-024` | `STB-032` |

**Tier counts:** Tutorial 1 (LVL-01-01; chapter-opening tutorials 02-01/03-01/04-01 are Easy/Medium tier, Type Tutorial), Easy 10, Medium 7, Hard 5, Expert 1. **Type counts:** Tutorial 4, Standard 9, Story 4, Relief 3, Finale 4. **Verified intended edits:** 2 (×7), 3 (×12), 4 (×4), 5 (×1: LVL-04-06). **Pacing:** every chapter opens Tutorial, closes Finale; Relief rooms `02-05`, `03-05`, `04-04` precede finales; LVL-01-06, 02-06, 03-06, 04-06 are finales; `LVL-04-06` includes Final Choice and optional `S4 Crown Signal`.

**Room data map snapshot (all 24 rooms; full ASCII maps for 9 sample rooms — LVL-01-01, 01-03, 01-04, 01-06, 02-03, 02-06, 03-03, 04-03, 04-06 — in `levels.md` §5):** every room has Kip marker `(2,1)`, exit `(17,11)`, 1–3 hubs, 1–2 weights (masses 1–8), 0–2 pulley kits, 2–4 structures with at least one required structure (a required `lift` is present in 21 rooms; LVL-01-03, LVL-01-06 and LVL-02-02 complete via bridge/garden/homes route structures), and a mapped landmark `WR-001..024`.

---

## 6. Narrative and world (`narrative.md`)

**Setting:** the Spire tower city; the Great Slackening; the Great Mechanism's counterweights keep the tower balanced and sealed while pinning the Cradled asleep beneath the foundations; the Wide is the storm-swept outside world. **Tone:** warm storybook-industrial; gentle, hopeful; no gore/scary imagery; the Steward is kind and reconcilable; the Cradled is never a monster; lowered homes/gardens are dim/sagging, never destroyed. **Audience:** 13+ design target (`ASM-004`).

**Characters `CH-01..04`:** `CH-01` **Kip** (tiny brass-and-teal maintenance creature; they/them; curious, practical; learns every pull has a counterpull); `CH-02` **Pim** (lamplighter of the Hanging Districts; they/them; warm, chatty; joins after LVL-02-03); `CH-03` **Bram** (mossy-boiler garden tortoise; they/them; patient, kind; joins after LVL-03-02); `CH-04` **The Steward** (tall iron-coated keeper of the Control Spire; they/them; kind, tired, honest; confesses at STB-032 and steps aside at the Final Choice; not a companion card). **The Cradled:** colossal gentle sleeping sky-leviathan beneath the foundation (lore only).

**Mysteries `MYS-001..004`:** `MYS-001` why the system failed now (ages-old lock wearing thin as the Cradled stirs; revealed STB-032); `MYS-002` who left chalk maintenance notes (the Steward; STB-022/026/032); `MYS-003` what beats beneath the foundation (the Cradled; STB-017/031/032/033); `MYS-004` what lies outside and why the tower was built (the Wide; refuge + lock; STB-026/030/032 and both epilogues).

**Story beats `STB-001..035`** (each exactly ≤2 lines, each line ≤120 characters, validated; titles below; full source text in `narrative.md` §4): Ch1 — STB-001 The Great Slackening · 002 Chapter 1 — The Bottom Floor · 003 First Haul · 004 Give Me Leverage · 005 Bridge and Breakfast · 006 The Transfer Line · 007 Which Rope Where · 008 The Basement Lock · 009 Chapter 1 closer — Warm Floors; Ch2 — 010 Chapter 2 — The Hanging Districts · 011 The Hanging Gate · 012 Counterflow · 013 The Flooded Row · 014 Workshop Line · 015 A Light Load · 016 The Hanging Districts · 017 Chapter 2 closer — Lanterns Rising; Ch3 — 018 Chapter 3 — The Great Mechanism · 019 The First Counterweight · 020 Two Districts, One Weight · 021 The Chain · 022 The Keeper's Counterweight · 023 A Steady Load · 024 The Great Mechanism · 025 Chapter 3 closer — The Keeper's Voice; Ch4 — 026 Chapter 4 — The Final Counterweight · 027 The Control Lift · 028 Two Districts · 029 The Great Chain · 030 A Quiet Morning · 031 The Great Mechanism Stirs · 032 The Final Counterweight · 033 Final Choice — To Rise, Something Falls · 034 Epilogue — The City That Let the Sky In (OPEN) · 035 Epilogue — The City That Held the Sky (HOLD).

**Final Choice (`STB-033`, `SCR-PLAY-06`):** two identical card frames (`AST-UI-028-open` / `-hold`), equal geometry/typography/brightness, no default highlight, no timer, no score/reward difference, two-step select-then-Confirm, "Not yet" returns to the completed board, choices saved as `finalChoice` for journal display only, both epilogues hopeful and equally complete, "View the other ending" returns to the choice with both options open. OPEN THE CROWN → STB-034, `MUS-015`, `AST-VFX-013`; KEEP THE BALANCE → STB-035, `MUS-016`, `AST-VFX-014`.

---

## 7. Rewards, game feel and ethics (`reward-map.md`, `ethics-audit.md`)

**Colour-combo ladder (5 steps):** 1 **Tick** amber `#FFB454`→`#FFE3B0`, 4 motes, 140 ms, G4, `SFX-VFX-001`; 2 **Spark** gold `#FFC857`→`#FFE9B0`, 8 particles, 220 ms, A4, `SFX-VFX-002`; 3 **Chain** gold→teal, 14 particles/gear ring, 360 ms, C5, `SFX-VFX-003`; 4 **Payoff** `#FFE066`→`#FFFFFF` core ≤25 % screen, bloom+sweep+24 particles, 900 ms, D5, `SFX-VFX-004`; 5 **Milestone** teal→amber, bloom+confetti 18, 2400 ms, E5, `SFX-VFX-005`. 200 ms quiet dip (`ANM-VFX-006`) before payoffs (`DM-018/019`, `DM-023`, `DM-024`); static reduced-motion alternative for every step.

**24 reward rows `DM-001..024`:** tray select/pick, weight place, pulley install, invalid nudge, rope attach, hub power, structure rise, transfer flow, consequence named, chain resolve, rewind/undo, three-up, multi-hub engage, Clean Rig, link removal, gauge arithmetic, first complete, world-awake vignette + Room Complete, companion cards Pim/Bram, journal stamp, hint pulse/Tier-3, chapter milestone, Final Choice + epilogue. Every row has expectation, skill-based surprise, visual/sound/haptic IDs, timing, level, cap, need served with evidence strength and reduced-motion version.

**Ethics audit `ETH-001..036`:** full Standard audit against `EQ-01..EQ-21`; all 21 questions covered; N/A-compliant rows `EQ-07/10/11/12/13/14/17` (no streaks, purchases, ads, fail state or notifications exist); **all rows PASS at design; 0 open FIX**; build/device/playtest/legal re-audit `HOLD`. Thank-You Test answered yes by design, to be confirmed in playtests. Key facts: no randomized/paid rewards, no ads/IAP, no fake urgency, consent default off, all hints free, final choice equal and untimed, gentle consequence copy, accessible colour/glyph/label backups.

---

## 8. Screens and UI (`screens-and-ui.md`)

**19 screens:** `SCR-BOOT-01` Boot/Splash · `SCR-MENU-01` Main Menu · `SCR-MENU-02` Tower Map · `SCR-MENU-03` Journal & Friends · `SCR-PLAY-01` Room Intro Card · `SCR-PLAY-02` Rig Board (HUD, power step track, board, rig tray, Consequence Ledger, controls) · `SCR-PLAY-03` Story Overlay · `SCR-PLAY-04` Room Complete · `SCR-PLAY-05` Companion Card · `SCR-PLAY-06` Final Choice · `SCR-PLAY-07` Epilogue · `SCR-PLAY-08` Chapter Card (intro/complete) · `SCR-TUT-01` Tutorial Coach Layer · `SCR-SYS-01` Pause · `SCR-SYS-02` Settings — Audio & Haptics · `SCR-SYS-03` Settings — Accessibility & Motion (incl. privacy consent) · `SCR-SYS-05` Confirm & System Dialogs · `SCR-SYS-06` How to Play & Rig Guide · `SCR-SYS-07` Credits, Licences & Privacy.

**UI tokens (computed contrast on 2026-12-23):** bg-deep `#14100E` (text-primary `#F8F1E4` 16.84:1; focus `#9FE8FF` 13.93:1), bg-panel `#201B19` (text-primary 15.17:1; secondary `#D0C4B4` 9.93:1), surface `#2C2623` (text-primary 13.27:1), raised `#3A322D` (text-primary 11.17:1), border `#8A7A6A` (4.12:1 on panel / 3.60:1 on surface / 3.03:1 on raised), amber `#FFB454` (9.66:1 on panel), brass `#FFC857` (11.08:1), teal `#4FD8C4` (9.70:1), coral `#FF8A73` (7.41:1), success `#6EE7A8` (11.08:1), pressed `#C77A2E` (dark text 5.63:1). Colour-blind-safe toggle: amber→`#F0E442`, teal→`#56B4E9`, coral→`#D55E00`, success→`#009E73`, selected→`#FFF2B2`. High Contrast: white `#FFFFFF` on black `#000000` flat panels, 3 px white borders, 6 px outlines. Chapter palettes: CHP-01 `#1E1B2E/#332B4A/#3E3557` + amber; CHP-02 `#222631/#3A4356/#48546B` + teal/lantern amber; CHP-03 `#141A30/#2C3A5C/#3C4F7A` + gold; CHP-04 `#1D2040/#343A72/#4A4C8F` + coral/dawn gold.

**Fonts/type:** Fredoka (`AST-FONT-001`, OFL 1.1) display & tabular numerals; Nunito Sans (`AST-FONT-002`, OFL 1.1) body; 100/125/150 % text; 7 layout cases at 150 % across 3 resolutions; essential text ≥18 px base; targets ≥96×96 px (48 dp). **2.5D look table:** soft-3D-look 2D sprites, key light top-left 45°, `#FFF4DE` highlight / `#120E0A` shade, 4 px outline, 3–4 layers, bevels 10/8 px, E0–E3 shadows, depth layers far→mid→near→board→foreground→HUD, no runtime 3D meshes.

**Tutorial prompts `TUT-001..015`** (exact ≤80-char text in `screens-and-ui.md` §8): 001–003 LVL-01-01 (counterweight/basket, structure/port, Engage); 004 LVL-01-02 Pulley Kit multiplies power; 005 LVL-01-03 lightest-first & lift both; 006 LVL-01-04 gold Out → cyan In; 007 LVL-01-05 tap structure to move its rope; 008 LVL-01-06 spare power at half strength; 009 LVL-02-01 weights/kits movable between hubs; 010 LVL-02-02 two ropes raises lighter load; 011 LVL-02-03 homes/gardens count as surely as lifts; 012 LVL-02-04 watch the Consequence Ledger; 013 LVL-03-01 heavy counterweight + kit feeds second hub; 014 LVL-03-03 chains halve spare power; 015 LVL-04-01 every required structure up at brake release.

---

## 9. Art, animation and audio (`art-assets.md`, `animation-audio.md`, `asset-engine.md`)

**Art direction:** five adjectives **vertical, intricate, warm, whimsical, atmospheric**; visual pillars (a city hanging by ropes; machinery you can read; every rescue has a consequence; warm lamps in a tall dark; worlds that visibly settle); 2.5D soft-3D-look 2D sprites, no runtime 3D meshes; chapter palettes as above; chapter awakening kits (furnace relit, bridge mended, gardens bloom, flood drained, great gear turns, crown opens).

**Canonical manifests (verified unique IDs, all refs resolve):**
- **AST (132 IDs):** UI 33 (93 outputs), MAP 9 (19), CHAR 4 (4), ENV 24 (24), OBJ 36 (64), VFX 16 (16), TUT 3 (3), STORE 5 (5), FONT 2 (source-only) = **228 generated visual outputs** + **17 character animation sheets** = **245 image outputs**; 6 captured store screenshots `AST-STORE-011..016` source-only.
- **ANM (138 rows):** UI 30, MAP 8, OBJ 35, CHAR 17 generated sheets (Kip 6, Pim 3, Bram 4, Steward 4), VFX 15, PLAY 7, TUT 6, AMB 16, CAM 4 = **17 sheets + 121 procedural rows**.
- **SFX (78 base IDs / 126 variant files):** UI 15/21, MAP 3/4, OBJ 30/57, CHAR 16/24, VFX 12/18, TUT 2/2.
- **MUS (16):** `MUS-001` main theme, `MUS-002` Tower Map, per-chapter base + melody layers `MUS-003..010` (same BPM/key/length; melody fades in 900 ms on chapter progress), `MUS-011` World Awake, `MUS-012` Room Complete, `MUS-013` Chapter Complete, `MUS-014` Final Choice, `MUS-015` Epilogue OPEN, `MUS-016` Epilogue HOLD.
- **HAP (7):** patterns default off, independent toggle, never sole feedback.
- **Mix/loudness:** −16 LUFS integrated, true peak < −1 dBTP, SFX pre-master peaks ≤ −3 dBFS, 24-voice limit, P1 priority, pause duck −6 dB, 200 ms quiet dip, focus/background lifecycle, sound-off fully playable.

**Asset engine coverage:** `asset-engine.md` has one standalone prompt per generated output — **387 generated prompts** (228 AST visual + 17 sheets + 126 SFX variants + 16 MUS) + **121 procedural animation rows** + **8 source-only rows** (2 fonts + 6 captured screenshots) = 516 rows; **0 missing, 0 failures** at generation; TEMP-ASSET-001..020 mapped to final IDs and excluded from release.

---

## 10. Analytics and privacy (`analytics-privacy.md`)

Consent **default off**; zero events before consent; **30 `snake_case` events `ANL-001..030`** with enum/number/bucket allowlists only; no PII, free text, ad ID, accounts, contacts, location or cross-app tracking; random pseudonymous install key created only on consent; local queue ≤200 FIFO, offline retry/backoff/drop after 7 days, silent failure; one-tap withdrawal deletes queue and key with no effect on progress; raw retention 13 months, aggregates 24 months; privacy policy outline with controller/processor/rights/children/security; store data-safety drafts in `release-legal.md` §4.2. KPI definitions (first-try vs ASM targets, attempts, time, consequence comprehension, hint effectiveness, invalid edits, auto-assist, story skip, final choice reach, accessibility adoption, error rate) are `ASM` and not measured yet.

---

## 11. Technical plan (`technical-plan.md`)

**Stack:** Unity 6 LTS URP 2D, C# IL2CPP, Input System, TextMeshPro/uGUI, JSON room data, Unity Test Framework, optional local analytics transport; Android/iOS/Windows/macOS; offline-complete. **Layers:** `CW.Domain` pure C# (RigEngine, RoomDef, RigState, Solver — no UnityEngine), `CW.Data`, `CW.App` (AppFlow state machine, InputRouter, FocusStack, CommandController), `CW.Presentation` (board/tray/ledger views, TweenRunner, ParticlePool), `CW.UI`, `CW.Audio`, `CW.Services` (SaveService, AnalyticsService, AccessibilityService, LocalizationService).

**Deterministic port:** canonical `RigState` (weightsAt, pulleysAt booleans, structureHub, sorted links); integer `Evaluate` pseudocode matches `mechanics.md` §3; typed `EditOp` + reason codes; C# BFS solver with precomputed lookup-table fallback if needed; CI parity fixtures from `cw_core` (24 rooms + edge rules) required at M1.

**Save (REQ-024):** `cw_save_v1.json` + `.bak`, atomic temp+replace, checkpoints at room boundaries, fields for progress/bestStars/cleanRig, story flags `seenBeats`, `companions`, `mysteriesAnswered`, `finalChoice`, `epiloguesSeen`, settings, tutorial seen, analytics enabled/installKey, lastRoom; corrupt fallback dialog `SCR-SYS-05`; newer schema refused; reset two-step confirm.

**Budgets (`ASM`, device matrix M1/M4):** 60 FPS target / 30 FPS floor; RSS ≤220 MB low-tier / ≤420 MB high; texture memory ≤96 MB / ≤150 MB; audio memory ≤24 MB; boot ≤6 s low / ≤3 s desktop; room transition ≤1 s; resolve ≤2.4 s; 0 B/frame GC steady-state; draw calls ≤150 low-tier / ≤120 desktop; 30-min soak 0 crash/leak/stuck; Android AAB download ≤220 MB, iOS ≤260 MB.

**Milestones (`ASM` 16 weeks):** M0 Setup (1 wk) → M1 Vertical slice/prototype (wks 2–4, Gate 4) → M2 Systems complete (wks 5–8) → M3 Content complete + Round 2 (wks 9–12) → M4 Polish/beta/device/legal/store (wks 13–15) → M5 Launch + 90 days (week 16+). Team 2–3 core + contract audio (`ASM-015`).

---

## 12. Accessibility and localization (`accessibility-localization.md`)

**18 measurable requirements `ACC-01..18`:** contrast ≥4.5:1 text / ≥3:1 boundaries; colour-blind-safe palette; High Contrast; 100/125/150 % text + 7 reflow cases; ≥96×96 px targets; keyboard-only full flow with 3 px focus ring; no timing requirements; photosensitivity (≤3 flashes/s, no full-screen white, step-4 white ≤25 % screen and ≤2/s); Reduced Motion removing all listed motion with identical logic; haptics default off; sound-off full playthrough; captions/on-screen text; screen-reader labels + live regions; free hints/auto-assist; plain language & consistent navigation; gentle camera; audio controls/loudness; disclosure & support. **Localization:** English launch only, externalized string IDs, 150 % pseudo-localization + 120 % layout tests, OFL fonts Latin Extended + tabular numerals, no baked text (except logo/wordmark), invariant numbers/`mm:ss`; RTL/CJK deferred with requirements.

---

## 13. QA, playtests and release (`test-notes.md`, `release-legal.md`)

**Test register:** **118 cases (45 P0, 73 P1)** — GP 24, DAT 6, UI 14, INP 5, TUT 4, SAV 6, PRG 4, AUD 12, ANI 8, A11Y 15, LOC 7, ANL 6, BLD 3, PL 4; every `REQ-001..032` referenced. Design-time PASS recorded for `TC-DAT-001/002/003/004/006` (cw_core/script checks); all runtime/device/audio/a11y/playtest rows remain HOLD. **Prototype (Gate 4):** 4 rooms (LVL-01-01, 01-03, 01-04, 02-03), 5 target players, 45-min sessions, thresholds 4/5 unaided rooms 1–2, 4/5 causal+consequence explanation, 4/5 want next room, medians ≥4/5 enjoyment/fairness, 0 crashes/P0; not run → HOLD (`OQ-013`). **Rounds 1 & 2:** 5–8 players comprehension (M2→M3), 15–20 players full game (M3) with consent, no PII; targets updated via DEC.

**Release & legal:** store copy truthful (short description 60 chars; subtitle 26; promo 170; keywords 77; full description; what's new); store assets 5 generated `AST-STORE-001..005` + 6 real-build screenshots `AST-STORE-011..016`; IARC/ESRB/PEGI questionnaire answers prepared (no rating claimed until issued); Google Play Data Safety + Apple App Privacy drafts; privacy policy outline; **licences `LIC-001..014`** (OFL fonts, Unity packages, original art/music/SFX chain-of-custody, OFL text, notices audit); risk summary `RSK-001..014`; production plan with RACI; closed-beta criteria; 90-day post-launch plan (stabilise, accessibility/clarity patch, care & evaluation; no ads/IAP/live-ops). **Policy register `POL-001..010`:** all 10 URLs HTTP 200 on 2026-12-23; re-check M4/M5; legal review pending. Release checklist `R-01..R-12` statuses: R-09 draft ready, R-10 verified reachable, others Not started/HOLD. **Gate 6 HOLD — verification pending.**

---

## 14. Registers snapshot

| Register | Count | Status summary |
|---|---|---|
| Requirements `REQ-001..032` | 32 (21 P0, 11 P1) | Design complete; 0 Verified (runtime evidence pending) |
| Assumptions `ASM-001..018` | 18 | All Open defaults; 0 user-confirmed |
| Decisions `DEC-001..021` | 21 | Recorded (DEC-001/021 one-go mode, not sign-off) |
| Open questions `OQ-001..013` | 13 | 12 Open defaults; OQ-013 HOLD awaiting prototype test results |
| Risks `RSK-001..014` | 14 | All Open |
| Policies `POL-001..010` | 10 | 10/10 reachable HTTP 200 on 2026-12-23; content review HOLD |
| Licences `LIC-001..014` | 14 | Source identified; verification files/pipeline HOLD |
| Ethics `ETH-001..036` | 36 | PASS at design; 0 open FIX; build re-audit HOLD |
| Traceability `TR-001..172` | 172 | Complete (REQ → design/system → asset/data → tests) |
| ID registry | all families | 132 AST, 138 ANM, 78 SFX base/126 files, 16 MUS, 7 HAP, 24 rooms, 35 STB, 15 TUT, 19 SCR, 14 CTRL, 118 TC, 172 TR |

**Key unresolved user decisions (`OQ-001..012`):** platform priority, business model, preset/scope confirmation, difficulty/first-try targets, times/session lengths, visual style sign-off, story names/tone, age band/rating approach, character names/pronouns, Final Choice framing/titles, audio direction, accessibility/localization scope. **Hard HOLD:** `OQ-013` Gate 4 prototype result; Gate 6 evidence; build-start go-ahead.

---

## 15. Deliverable manifest summary

| DEL group | Files | Status |
|---|---|---|
| Core design | DEL-001..004, 006..008 | Written |
| Data | DEL-009, DEL-010, DEL-023 | Written |
| Presentation | DEL-005, DEL-011..013 | Written |
| Operations | DEL-014 | Written |
| Technical/quality/release | DEL-015..018 | Written |
| Prompts | DEL-019 | Written (387 prompts, 0 missing, 0 failures) |
| Registers/master | DEL-020..027 | Written |
| Inactive modules | DEL-028 | N/A — reason recorded (economy, simulation, AI/procedural, monetization, retention) |

Full 28-row manifest in `deliverable-manifest.md`. All required files exist; no placeholder files.

---

## 16. Gate status and honest limitations

| Gate | Status |
|---|---|
| Gate 1 — Understand | PASS (design) |
| Gate 2 — Reuse audit | PASS (design) |
| Gate 3 — Design | PASS (design) |
| Gate 4 — Prototype result | **HOLD — awaiting prototype test results (`OQ-013`)** |
| Gate 5 — Production plan & traceability | PASS (design) |
| Gate 6 — Release readiness | **HOLD — verification pending** |
| Build start (M0) | **HOLD — awaiting user acceptance and explicit go-ahead** |

**What is NOT done or verified:** Unity project/domain port, 3D/2.5D art production (245 outputs), 17 sheets, 126 SFX files, 16 music tracks, device performance/soak, audio mix/loudness, photosensitivity frame review, 150 %/pseudo-localization layout tests, screen-reader/keyboard/sound-off device passes, prototype and playtest rounds, save fault injection, store/legal/trademark/rating review, privacy policy publication, store asset captures, build pipeline configuration, launch. These are all scheduled with owners in `PROGRESS.md` and `release-legal.md`, and none is claimed as complete.

---

## 17. Final self-check

- [x] Title, four chapter names, 2.5D story-driven puzzle-adventure premise, Kip, hanging tower city, connected structures, consequence twist, trapped-below reveal, protective-tower reveal and core identity all match the user brief; no prior-game names leak into content (Kip/Pim/Bram/Steward/Cradled/Wide are new).
- [x] Complete Standard package: 32 files (24 documents/registers + 2 JSON data files + CSV files + README/.gitignore) and registers; all DEL-001..027 Written, DEL-028 N/A with reason.
- [x] Deterministic rules fully specified with worked examples; 24/24 rooms machine-verified in `cw_core` (total 14,102 rig evaluations, max 10,770, 0 unsolved); intended rigs COMPLETE; room JSON parses and matches.
- [x] Exactly 35 story beats (≤2 lines, each line ≤120 chars) and 15 tutorial prompts (≤80 chars) validated; 4 mysteries planted/answered; 2 hopeful equal epilogues defined.
- [x] 19 screens, 14 controls, 132 AST IDs / 245 visual outputs, 138 ANM rows, 78 SFX base/126 files, 16 MUS, 7 HAP; 387 generated prompts, 0 missing, 0 failures; TEMP-ASSET 001..020 mapped.
- [x] 118 test cases (45 P0), 32 requirements all referenced, 172 traceability rows, 36 ethics rows all PASS at design with 0 FIX, 10 policies verified reachable (HTTP 200, 2026-12-23), 14 licences registered, 14 risks recorded, 18 assumptions / 13 open questions / 21 decisions.
- [x] No fabricated build, test, playtest, device, audio, legal, rating, store or user sign-off claims; Gate 4 and Gate 6 explicitly HOLD; build start HOLD; one-go instruction not treated as approval (`DEC-021`).
- [x] No unresolved placeholders or unfinished markers in design content; contact/privacy URLs, generated assets, fonts and legal confirmations are explicitly assigned as release/M0–M5 tasks with owners.
- [x] Consistency scan (artifact words, duplicate IDs, unresolved cross-references, register counts) passes with 0 issues in the package validator.
