# Game Profile — Counterweight Escape — The City That Pulled the Sky

- **Game:** *Counterweight Escape — The City That Pulled the Sky*
- **Repository:** `WaterWheelSite/counterweight-escape` (created 2026-12-23; org had 79 other repos, none matched counterweight/pulley; clone local `C:\Work\counterweight-escape`)
- **Output root:** `C:\Work\counterweight-escape\.docs\gameplan\`
- **Preset:** **Standard** (`ASM-001`; user did not name a preset and instructed one-go completion with no approvals — `DEC-001`, `DEC-021`; confirm in `OQ-003`)
- **Date:** 2026-12-23 · **Status:** Gate 1 PASS (design) · Gate 2 PASS · Gate 3 PASS (design) · Gate 5 PASS (design) · Gate 4 `HOLD — awaiting prototype test results` (`OQ-013`) · Gate 6 `HOLD — verification pending`
- **Evidence labels:** `FACT-USER` = user brief; `FACT-PROJECT` = verified repo/org files; `ASM` = starting assumption to validate; `DEC` = recorded decision; `OQ`/`RSK` as registered.

---

## 1. One-line promise and player fantasy

**Player fantasy:** *You are Kip, a tiny maintenance creature in a colossal tower-city that hangs from ropes, pulleys and counterweights. You can read the whole beautiful machine — and with the right weights, pulleys and knots, you can lift a bridge, a garden and a home together.* Every choice pulls on something else; every rescue leaves a visible mark on the tower.

**Player promise:** "Every room is a small, fair, handcrafted machine puzzle: read the rig, rearrange weights and pulleys, attach and redirect ropes, and release the brake to raise every required structure at once — with warm consequences you can see and fix."

**Core identity (verbatim from brief):** *"To rise in a world built on balance, something else must fall."*

**Experience Hypothesis (falsifiable):**
> For curious puzzle-adventure players aged 13+ who enjoy clever machines, cosy worlds and stories about interdependence, **Counterweight Escape** delivers the feeling of being Kip, a tiny maintenance creature who rigs interconnected hubs, counterweights, pulleys and ropes so that every lift, bridge, garden and home in a room rises together, through placing counterweights and pulley kits, roping structures to hub drive ports and linking hubs before pressing Engage Brake, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal and how a counterweight, pulley kit and rope raise a structure in the first two prototype rooms unaided, at least 4 of 5 can explain without prompting why raising one structure left another down and how their rig changed the outcome, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers.

**One thing that must be fun:** the "aha + clunk" of finding the one rig where every required structure rises together, then watching the linked machinery answer in order and the district visibly wake. **Largest design risk:** the rig rules read as arithmetic/checklist rather than aha insight, or hints/visuals give away too much or too little (`RSK-001`, `RSK-002`). **Largest technical risk:** Unity port of the evaluator/undo/clear/solver-hint path plus pooled animation and memory budgets (`RSK-003`, `RSK-004`). **Smallest prototype that tests both:** 4 prototype rooms (LVL-01-01, LVL-01-03, LVL-01-04, LVL-02-03) on one 1080p landscape build with placeholder art, real rig evaluation, Engage, Consequence Ledger, 3-tier hints, and a 5-player moderated playtest (`test-notes.md` §3).

---

## 2. Game Profile

| Field | Value | Source / label |
|---|---|---|
| Title | Counterweight Escape — The City That Pulled the Sky | `FACT-USER` |
| Studio / org | WaterWheelSite | `FACT-USER` / `FACT-PROJECT` |
| Genre (primary → secondary) | Puzzle (interconnected counterweight/rope reasoning) → story-driven adventure | `FACT-USER` + classification |
| Player fantasy | Tiny maintenance creature Kip reads and rigs a colossal hanging tower machine so districts rise with everyone aboard | `FACT-USER` |
| Player promise | Every room is a fair, handcrafted machine puzzle with visible consequences; to rise, something else must fall | `FACT-USER` |
| Core action | Reconfigure a rig — place counterweights and pulley kits, attach/redirect structure ropes, link hubs — then Engage Brake to evaluate | `DEC-005` |
| Core rule | Hub power = weight × (1 + pulley kits) + incoming; structures funded lightest-first; surplus passes as `floor(surplus / 2)`; COMPLETE iff all required structures rise | `DEC-005` |
| Core loop | Read → Rig → Engage → Watch → Read result/Consequence Ledger → Adjust → World changes | `mechanics.md` §1 |
| Win condition | Every `required: true` structure in the room is UP after Engage (24 rooms, then Final Choice) | `mechanics.md` §3, §5 |
| Fail condition | **None.** No fail state, lives, timer or loss; incomplete rigs return structures down with things kept, lead to adjustment, and give diagnostic text | `mechanics.md` §5 |
| Session length | 45–240 s per room (`ASM`), 8–15 min per chapter, 1.5–2.5 h first completion of all 24 rooms, 2.5–4 h completionist (`ASM`) | `levels.md` data |
| Content structure | 4 chapters × 6 handcrafted rooms = 24 rooms; 35 story beats; 4 mysteries; 2 companions; 1 equal binary Final Choice with 2 hopeful epilogues | `levels.md`, `narrative.md` |
| Chapters | 1 The Bottom Floor · 2 The Hanging Districts · 3 The Great Mechanism · 4 The Final Counterweight (names verbatim from brief) | `FACT-USER` |
| Audience | Puzzle-adventure players 13+; cosy/mechanical/whimsical taste; no child-directed claim | `ASM-004`, `OQ-008` |
| Platform | Mobile landscape (Android, iOS) primary; desktop (Windows/macOS, Steam) secondary | `ASM-002`, `OQ-001` |
| Input | Touch + mouse + keyboard focus navigation (gamepad focus optional stretch not required) | `ASM-016`, `mechanics.md` §4 |
| Dimension / camera | **2.5D** — soft-3D-look 2D sprites on layered painted vertical tower planes; side-view orthographic board 20×12 | `FACT-USER` ("2.5D side-scrolling", 3D-looking protagonist, cinematic mechanical animations), `ASM-015` |
| Art style | Vertical, intricate, warm, whimsical, atmospheric; soft-2.5D storybook-industrial; brass/teal/amber over slate/indigo shadow | `art-assets.md` §1 |
| Business model | Premium one-off purchase (assumed; no ads/IAP/live ops) | `ASM-003`, `OQ-002` |
| Team | Lean 2–3 people (1 designer/producer, 1 Unity programmer/tech artist, 1 2D artist/animator, shared QA/audio outsource) | `ASM-017` |
| Reuse | Org audit 2026-12-23: 79 repos checked; no runtime assets for this game; reuse fonts + build-script patterns + engineering skills conventions; 22 reuse-register rows (17 NEW / 2 REUSE / 1 CONFIGURE / 2 COMPOSE — see `reuse-register.csv`) | `FACT-PROJECT` |

---

## 3. Classification axes (separate choices)

| Axis | Value | Why / label |
|---|---|---|
| Genre | Puzzle (primary) + narrative adventure (secondary) | Brief: "2.5D story-driven puzzle adventure" `FACT-USER` |
| Session model | Level session grouped by chapter; pick-up/save-anytime, untimed | `DEC-005` |
| Content scale | 4 chapters × 6 rooms (24 rooms) + Final Choice; one story thread | `DEC-005` |
| Dimension | 2.5D (2D sprites with soft 3D-like rendering, layered side view) | Brief visual direction `FACT-USER`; `ASM-015` |
| Camera | Side-scrolling side view (fixed per room + gentle push-in during payoffs; no free camera/gameplay zoom) | Brief + `mechanics.md` |
| Art style | Soft-2.5D storybook-industrial; warm brass/teal/amber; tall vertical tower environments | Brief + `art-assets.md` |
| Interaction | Touch/mouse tap-to-place + rope attaching; keyboard/focus parity; no action/timing input | `ASM-016` |
| Narrative mode | Character-led linear story (35 short text beats) with one equal binary final choice and two hopeful epilogues | Brief + `narrative.md` |
| Difficulty model | Fixed handcrafted curve; Tutorial → teaching → Story → Relief → Finale per chapter; 3-tier hints; stars cosmetic only | `levels.md` §3 |
| Platform | Mobile landscape + desktop secondary | `ASM-002` |
| Business model | Premium one-off | `ASM-003` |
| Online/social | None — no accounts, no network, no UGC, no leaderboards | `DEC-005` |

---

## 4. Player Needs Profile

| Need | How Counterweight Escape serves it | Evidence strength |
|---|---|---|
| **Competence** | Fair deterministic rules; hub gauge shows weight × ratio; visible funding order; INCOMPLETE names exactly which required structures are down; 3-tier hints never auto-solve; Clean Rig badge | Heuristic (self-determination theory; scaffolding) |
| **Autonomy** | Free rig editing; Undo stack ≥256 per room; Rewind keeps rig; Clear Rig reversible; no fail, no timer, no forced hint; Final Choice untimed and both options equal | Research (autonomy support) + Heuristic |
| **Relatedness** | Pim and Bram join as friends who speak for the homes and gardens; districts are populated places with lit windows; Kip cares for structures and residents; The Steward is kind and reconcilable | Limited (narrative transportation) + Heuristic |
| **Curiosity / discovery** | Four mysteries (`MYS-001..004`); mechanical "what does this rope do?" discovery; Tower Map regions waking; world truth revealed on-screen | Heuristic (curiosity / information gap) |
| **Ownership / permanence** | 24 world-change landmarks `WR-001..024` stay awake on the Tower Map and in Journal; rig rescues permanently repair the district | Heuristic (ownership; peak-end) |
| **Mastery / flow** | Rooms ramp from 2 to 5 edits with clearer goals each time; ×1/×2/×4 speed and skip; relief rooms; no punishment for experiments | Heuristic (flow channel; `ASM` until playtest) |

**Emotional arc target (per room):** curiosity (read the machine) → tinkering calm (place items/ropes) → focus (Engage) → a small lift or a gentle "not yet, these are still down" → insight (re-rig) → happy mechanical clunk + warmth (world awakens) → quiet closure (Room Complete). **Per chapter:** a new hanging layer, a friend who makes the stakes personal, a grander machine, and a closer that lifts the camera to the next truth. **Whole game:** from "fix the lift in front of me" to "decide how a whole city balances its sky."

---

## 5. Risks, open assumptions and smallest prototype

| Risk | Type | First mitigation (full register in `registers/risk-register.md`) |
|---|---|---|
| Rules read as arithmetic / rooms too easy or too opaque | Design (`RSK-001`, `RSK-002`) | Prototype rooms test understanding + aha; tune hints/visual gauge; `OQ-004`, `OQ-005`, `OQ-013` |
| Unity evaluator/undo/solver-hint mismatch vs design model | Technical (`RSK-003`) | Port `cw_core` rules 1:1 with ported unit tests; deterministic tests `TC-GP-001..024` |
| Mobile memory/GC from 245 images + 17 sheets + 387 audio assets | Technical (`RSK-004`) | Chapter atlases, pools, budgets in `art-assets.md` §5 / `technical-plan.md` |
| 2.5D art production volume beyond a tiny team | Production (`RSK-005`) | Prompt pack ready (`asset-engine.md`); placeholders mapped; slice first |
| Final Choice read as one "right" answer | Narrative/ethics (`RSK-006`) | Equal frames, symmetric copy/music, test `TC-PRG-003/004` |
| Difficulty targets `ASM` wrong | Design (`RSK-007`) | Playtest rounds 1–2; telemetry only after consent |
| Localization/accessibility debt | Compliance (`RSK-008`) | Tokens/guidelines from day 1; 7 layout cases; tests `TC-A11Y-*` |
| Store/legal/licence verification | Release (`RSK-009`–`RSK-014`) | Policy register re-check at build; OFL records; privacy policy before submit |

**Smallest prototype that tests the fun + top two risks:** 4 rooms — `LVL-01-01 First Haul` (weight + rope + Engage), `LVL-01-03 Bridge and Breakfast` (shared hub trade-off + pulley kit), `LVL-01-04 The Transfer Line` (transfer link), `LVL-02-03 The Flooded Row` (homes at stake + pulley) — one level, placeholder art, real evaluator, ledger, hints, Undo/Clear/Rewind. **Protocol:** 5 target players (ages 13+), think-aloud, no help from moderator unless stuck ≥3 min; measures in `test-notes.md` §3. **Pass thresholds:** `OQ-013`; outcome recorded there and in `PROGRESS.md`; not run yet → **HOLD — awaiting prototype test results**.

---

## 6. Scope and exclusions

- **In scope:** 24 rooms, 35 beats, 4 chapters, 2 companions, 4 mysteries, Final Choice + 2 epilogues, Tower Map, Journal, Settings (audio/haptics, accessibility/motion, language), How to Play, Credits/Privacy, 19 screens, 17 character sheets, 245 generated visual outputs, 126 SFX files, 16 music tracks/layers.
- **Excluded (N/A with reasons in `module-activation.md`):** progression/economy (no currency/shop), simulation/systems (deterministic rig rules only), AI/procedural (handcrafted rooms; design-time solver is tooling), monetization/live ops (premium), retention (no daily/streak/push), multiplayer/network/social/accounts/UGC, voice-over, cloud saves, level editor.
- **Unverified:** Unity build, playtests, device performance, store review, legal/trademark clearance, final audio loudness, photosensitivity frame-by-frame review — all `HOLD` until evidence exists.

---

## 7. Acceptance checklist (Gate 1 — Profile)

- [x] Game Profile completed with player fantasy, promise, core action/rule/loop, win/fail, session, content structure, audience, platforms, input, business model, team, reuse.
- [x] Genre, session model, dimension, camera, art style, platform, business model and scale recorded as separate axes.
- [x] One falsifiable Experience Hypothesis written with population, promise, mechanic, measurable outcomes and prototype size.
- [x] Player Needs Profile and needs served with evidence strength; one thing that must be fun, largest design and technical risks, smallest prototype named.
- [x] All assumptions labeled `ASM`; open questions linked; no user confirmation or playtest result invented.
- [x] Repo existence verified/created under WaterWheelSite (`counterweight-escape`); output root recorded in `PROGRESS.md`.
