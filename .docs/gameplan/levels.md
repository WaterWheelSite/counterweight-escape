# Levels and Content — Counterweight Escape — The City That Pulled the Sky

Owner of: 24 room layouts `LVL-CC-RR`, chapter content structure, verified intended rigs and solutions, 3-tier hints, tutorial placement, difficulty/consequence pacing, data schema and the Final Choice content. Core rules (hub power, funding order, transfer halving, win condition) are owned by `mechanics.md`; story beats by `narrative.md`; reward schedule by `reward-map.md`; screens by `screens-and-ui.md`; architecture by `technical-plan.md`.

**Verification status:** every room's intended rig and action sequence is machine-verified against the deterministic `cw_core` simulator by breadth-first search over single rig edits (depth ≤5, ≤500,000 evaluated rigs per room; all 24 solved, 0 unsolved). This is **design-time rule verification only** — not a playtest. Player-facing difficulty, first-try targets and times are `ASM` (`OQ-004`, `OQ-005`) until Gate 4 prototype and playtests report real data.

---

## 1. Content structure

- **24 rooms** in **4 chapters of 6**: `LVL-01-01..LVL-01-06` (The Bottom Floor), `LVL-02-01..LVL-02-06` (The Hanging Districts), `LVL-03-01..LVL-03-06` (The Great Mechanism), `LVL-04-01..LVL-04-06` (The Final Counterweight).
- **Tier mix:** Tutorial 1 (`LVL-01-01`, tier Tutorial) while the chapter-opening tutorials `02-01`, `03-01`, `04-01` carry Easy/Medium tier with Type Tutorial; Easy 10 (`01-02..01-06`, `02-01`, `02-02`, `02-05`, `03-05`, `04-04`); Medium 7 (`02-03`, `02-04`, `02-06`, `03-01`, `03-02`, `03-03`, `04-01`); Hard 5 (`03-04`, `03-06`, `04-02`, `04-03`, `04-05`); Expert 1 (`04-06`). Tier label is presentation only; the rooms' actual learning curve follows §3.
- **Type mix:** Tutorial 4 (`01-01`, `02-01`, `03-01`, `04-01`), Standard 9 (`01-02`, `01-03`, `01-05`, `02-02`, `02-04`, `03-02`, `03-03`, `04-02`, `04-05`), Story 4 (`01-04`, `02-03`, `03-04`, `04-03`), Relief 3 (`02-05`, `03-05`, `04-04`), Finale 4 (`01-06`, `02-06`, `03-06`, `04-06`); every room's exact Type is in §5–§7.
- **Full sample rooms (9):** `LVL-01-01`, `LVL-01-03`, `LVL-01-04`, `LVL-01-06`, `LVL-02-03`, `LVL-02-06`, `LVL-03-03`, `LVL-04-03`, `LVL-04-06` — each has an ASCII map, full component table, verified intended solution trace and hint set below.
- **Compact rooms (15):** all remaining rooms appear with full hub/weight/pulley/structure parameters, initial rig, verified intended solution, hints and world-awake result in §6–§7 and in the JSON data files.
- **Machine-readable data:** `data/rooms/rooms_ch1_ch2.json` (Chapters 1–2, 12 rooms) and `data/rooms/rooms_ch3_ch4.json` (Chapters 3–4, 12 rooms) carry every room spec, `initialRig`, `intended` (actions, rig, editCount, evaluation) and `hints`. Schema in §9.
- **World landmarks `WR-001..024`:** one per room, in room order: `WR-001` Basement Work Lamp, `WR-002` Boiler Crane, `WR-003` Breakfast Walkway, `WR-004` Transfer Winch, `WR-005` Boiler Row Doors, `WR-006` Vault Furnace, `WR-007` Hanging Gate Bridge, `WR-008` Sky Rope Bridge, `WR-009` Flooded Laundry Row, `WR-010` Workshop Chimes, `WR-011` Kitchen Lane, `WR-012` Hanging Districts Lanterns, `WR-013` First Counterweight Shaft, `WR-014` Foundry Windows, `WR-015` Great Chain Gear, `WR-016` Keeper's Balcony, `WR-017` Steam Garden, `WR-018` Great Mechanism Core, `WR-019` Control Lift Shaft, `WR-020` Lantern Gallery, `WR-021` Great Chain Crown, `WR-022` Morning Terrace, `WR-023` Mechanism Heart, `WR-024` Control Spire Crown. Each completes with a permanent local world-awake vignette and a Tower Map region landmark at every chapter closer (02-06, 03-06, 04-06).
- **Final Choice content:** after `LVL-04-06` completes, the story's Final Choice overlay (`SCR-PLAY-06`) offers `OPEN THE CROWN` (STB-033 → epilogue `STB-034` *The City That Let the Sky In*) and `KEEP THE BALANCE` (STB-033 → epilogue `STB-035` *The City That Held the Sky*). Both are equal, untimed, re-readable from the journal/choice replay; the choice is never pressured, scored, or punished. Details in §8.

---

## 2. Reading the room notation

- Board: **20 columns × 12 rows** (0-based x 0..19, y 0..11 bottom-to-top; `(x,y)` in specs). The play board occupies the lower-middle band of the 1920×1080 frame; HUD, rig tray and ledger sit around it (see `screens-and-ui.md`).
- **Hub `Hn`**: fixed machine with `baskets` weight slots, `pulleys` pulley-kit slots, `ports` drive ports for structure ropes; always ratio base 1.
- **Counterweight `Wn`**: loose bag with integer `mass` (1–8); placed in any empty basket slot of any hub or kept in the tray.
- **Pulley kit `Kn`**: loose kit, each fills one pulley slot; each filled slot adds +1 to that hub's ratio (max two kits per hub because hubs have ≤2 pulley slots); loose kits listed by count.
- **Structure `Sn`**: rope-driven element with integer `demand`, `kind` (lift, bridge, garden, homes, gate, pump, workshop, signal), `required` flag and an optional `lockedHub` (fixed rope). Non-locked structures may be attached to any hub drive port or detached.
- **Transfer link `Hx → Hy`**: rope from Hx's Out port to Hy's In port; each hub max one Out and one In; no cycles or self-links; link passes `floor(surplus / 2)` to Hy after Hx funds its attached structures.
- **Initial rig:** `initialRig` holds weights/pulleys already placed, structures already roped, and links already made at room start. All required structures begin DOWN visually; the player's rig is evaluated fresh on each Engage Brake.
- **ASCII map legend:** `H` hub; digits `1..4` structure S1..S4 at its anchor cell; `K` Kip start; `X` exit at the top of the Lift's travel; `.` empty tower wall space. Maps show anchor cells only (not rope lines or raised offsets; see `upCells` in specs).

---

## 3. Mechanics introduction and difficulty pacing

| Room | Tier / Type | New mechanics / focus | Required structures | Edits |
|---|---|---|---|---|
| `LVL-01-01` First Haul | Tutorial / Tutorial | Baskets, counterweights, structure ropes and Engage Brake | 1 | 2 |
| `LVL-01-02` Give Me Leverage | Easy / Standard | Pulley Kit and mechanical advantage (power = weight x ratio) | 1 | 3 |
| `LVL-01-03` Bridge and Breakfast | Easy / Standard | Shared hub power, lightest-first funding and consequence | 2 | 3 |
| `LVL-01-04` The Transfer Line | Easy / Story | Transfer rope from Out port to In port; spare power halved | 1 | 2 |
| `LVL-01-05` Which Rope Where | Easy / Standard | Choosing which hub each structure rope plugs into | 2 | 2 |
| `LVL-01-06` The Basement Lock | Easy / Finale | Combining trade-off and transfer on one rig | 2 | 3 |
| `LVL-02-01` The Hanging Gate | Easy / Tutorial | Two-hub allocation with one pulley kit and two weights | 2 | 3 |
| `LVL-02-02` Counterflow | Easy / Standard | Counterflow: structure on H1, garden fed through the link | 2 | 3 |
| `LVL-02-03` The Flooded Row | Medium / Story | Flooded homes at stake alongside the Lift | 2 | 3 |
| `LVL-02-04` The Workshop Line | Medium / Standard | One hub carrying two structures; no structure on the donor hub | 2 | 3 |
| `LVL-02-05` A Light Load | Easy / Relief | Relief room: rebuild confidence with a two-hub rig | 2 | 2 |
| `LVL-02-06` The Hanging Districts | Medium / Finale | Three structures across one boosted hub and one plain hub | 3 | 3 |
| `LVL-03-01` The First Counterweight | Medium / Tutorial | Large weight times pulley feeding a drive-only hub | 1 | 4 |
| `LVL-03-02` Two Districts, One Weight | Medium / Standard | Matching weights to separate districts while using one kit | 2 | 3 |
| `LVL-03-03` The Chain | Medium / Standard | Three-hub chain; spare power halved at each link | 2 | 3 |
| `LVL-03-04` The Keeper's Counterweight | Hard / Story | Keeper's choice: pulley the small weight or link surplus | 2 | 3 |
| `LVL-03-05` A Steady Load | Easy / Relief | Relief room: one boosted hub and one plain hub | 2 | 3 |
| `LVL-03-06` The Great Mechanism | Hard / Finale | Three structures, one boosted two-port hub and one plain hub | 3 | 4 |
| `LVL-04-01` The Control Lift | Medium / Tutorial | Combined trade-off and pulley on one single hub | 2 | 3 |
| `LVL-04-02` Two Districts | Hard / Standard | Port limits: two-port hub for two small structures | 3 | 4 |
| `LVL-04-03` The Great Chain | Hard / Story | Required three-hub chain for the Great Chain story beat | 3 | 4 |
| `LVL-04-04` A Quiet Morning | Easy / Relief | Relief room before the final mechanism | 2 | 3 |
| `LVL-04-05` The Great Mechanism Stirs | Hard / Standard | Pulley plus transfer link to lift a heavy home | 2 | 4 |
| `LVL-04-06` The Final Counterweight | Expert / Finale | Expert finale: both pulley kits, a transfer link, three required structures and the Final Choice | 3 | 5 |

**Pacing notes:** Every chapter opens with a Tutorial and closes with a Finale; Chapters 2–4 place a Relief room just before the Finale, while Chapter 1 keeps its gentle `01-02` early as an ease-in. Relief rooms (`02-05`, `03-05`, `04-04`) lower demand after a Story or Hard room and never introduce a new rule. No room has a fail state, timer, or lives; the difficulty comes from finding the rig that keeps every required structure up at once. The consequence twist is present from `01-03` (Bridge and Breakfast) and becomes explicit in `02-03` and `02-06` (homes and garden lowered if the Lift hogs power). Intended edit counts stay 2–5, so a room is a small, readable puzzle rather than a long sequence.

---

## 4. Three-tier hint model (all 24 rooms)

- **Tier 1** — a one-line nudge pointing at the key idea (revealed on first Hint tap).
- **Tier 2** — a concrete steer naming the hub/weight/pulley/link (revealed on second Hint tap or after repeated Incomplete results).
- **Tier 3** — the next single edit from the current rig toward the nearest complete rig, generated from the verified BFS solver (`cw_core.Room.solve` from the current rig, cap 500,000 evaluated rigs, deterministic edit order). Tiers 1–2 below are authored; Tier 3 in this document is the full intended sequence from the initial rig (the first action is what Tier 3 shows at room start; later actions appear as the player progresses).

| Room | Tier 1 (nudge) | Tier 2 (steer) | Tier 3 next-step sequence (from initial rig, solver-verified) |
|---|---|---|---|
| `LVL-01-01` | The hub needs a pull and a rope. | Hang the 3-weight on Hub H1, then rope the Service Lift to it. | 1. Place counterweight W1 (mass 3) in Hub H1's basket slot 1. → 2. Rope the Service Lift (S1) to Hub H1's drive port. |
| `LVL-01-02` | Two units of pull will not lift four. | Place the Pulley Kit in H1's pulley slot to double the 2-weight's power to 4. | 1. Place counterweight W1 (mass 2) in Hub H1's basket slot 1. → 2. Place a Pulley Kit in Hub H1's pulley slot 1. → 3. Rope the Service Lift (S1) to Hub H1's drive port. |
| `LVL-01-03` | The garden is light; the bridge is heavy. | Add the Pulley Kit to H1 so the 3-weight gives 6 power, enough for both. | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Footbridge (S1) to Hub H1's drive port. → 3. Rope the Breakfast Garden (S2) to Hub H1's drive port. |
| `LVL-01-04` | H1 has no drive port of its own. | Place the 4-weight on H1, then link H1's Out port to H2's In port so H2 gets 2 power. | 1. Place counterweight W1 (mass 4) in Hub H1's basket slot 1. → 2. Link Hub H1's Out port to Hub H2's In port. |
| `LVL-01-05` | Match each structure to the weight already on a hub. | Rope the Service Lift to H2 (weight 5) and Boiler Homes to H1 (weight 2). | 1. Rope the Service Lift (S1) to Hub H2's drive port. → 2. Rope the Boiler Homes (S2) to Hub H1's drive port. |
| `LVL-01-06` | Bridge first, then pass what is spare. | Put the Pulley Kit on H1 (6 power): H1 raises the Bridge (4) and sends 1 to H2 for Homes (1). | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Boiler Homes (S2) to Hub H2's drive port. → 3. Link Hub H1's Out port to Hub H2's In port. |
| `LVL-02-01` | One hub has a pulley slot; the other has the light weight. | Put the Pulley Kit on H1 so the 3-weight gives 6 for the Lift; rope the Garden to H2's 2-weight. | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the District Gate Lift (S1) to Hub H1's drive port. → 3. Rope the Hanging Garden (S2) to Hub H2's drive port. |
| `LVL-02-02` | The bridge takes half of H1's boosted power. | Add the Pulley Kit to H1 (8 power), link H1 to H2, and rope the Garden to H2. | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Hanging Garden (S2) to Hub H2's drive port. → 3. Link Hub H1's Out port to Hub H2's In port. |
| `LVL-02-03` | The Lift needs doubled pull. | Place the Pulley Kit on H1 (3x2=6) and rope the Lift to H1; keep Homes on H2's 2-weight. | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Residential Lift (S1) to Hub H1's drive port. → 3. Rope the Flooded Homes (S2) to Hub H2's drive port. |
| `LVL-02-04` | Give H2 a transfer from H1. | Link H1 to H2 so H2 gets 3 power, then rope both Workshop Lift (2) and Workshop Chimes (1) to H2. | 1. Rope the Workshop Lift (S1) to Hub H2's drive port. → 2. Rope the Workshop Chimes (S2) to Hub H2's drive port. → 3. Link Hub H1's Out port to Hub H2's In port. |
| `LVL-02-05` | The garden is waiting for its own small weight. | Place the 1-weight on H2 and rope the District Lift to H1's 2-weight. | 1. Place counterweight W2 (mass 1) in Hub H2's basket slot 1. → 2. Rope the District Lift (S1) to Hub H1's drive port. |
| `LVL-02-06` | H1 must carry two structures; the 3-weight needs doubling. | Put the Pulley Kit on H1 (6 power) to raise Rooftop Garden (2) and Hanging Lift (4); rope Lantern Homes to H2 (3). | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Rooftop Garden (S2) to Hub H1's drive port. → 3. Rope the Lantern Homes (S3) to Hub H2's drive port. |
| `LVL-03-01` | No structure hangs on H1. | Place the 6-weight and Pulley Kit on H1 (12 power), link H1 to H2, and rope the Great Lift to H2. | 1. Place counterweight W1 (mass 6) in Hub H1's basket slot 1. → 2. Place a Pulley Kit in Hub H1's pulley slot 1. → 3. Rope the Great Lift (S1) to Hub H2's drive port. → 4. Link Hub H1's Out port to Hub H2's In port. |
| `LVL-03-02` | One hub has a pulley slot. | Put the Pulley Kit on H1 (5x2=10) for the Lift (6); rope Foundry Homes to H2's 3-weight. | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the District Lift (S1) to Hub H1's drive port. → 3. Rope the Foundry Homes (S2) to Hub H2's drive port. |
| `LVL-03-03` | H2 sits between H1 and H3 on the chain. | Rope Gear Garden to H2 and Upper Lift to H3, then link H2 to H3 so 2 spare power reaches H3. | 1. Rope the Gear Garden (S1) to Hub H2's drive port. → 2. Rope the Upper Lift (S2) to Hub H3's drive port. → 3. Link Hub H2's Out port to Hub H3's In port. |
| `LVL-03-04` | One weight already matches its structure; the small one needs help. | Place the Pulley Kit on H2 (2x2=4) for Foundry Homes; rope Keeper's Lift to H1's 7-weight. | 1. Place a Pulley Kit in Hub H2's pulley slot 1. → 2. Rope the Keeper's Lift (S1) to Hub H1's drive port. → 3. Rope the Foundry Homes (S2) to Hub H2's drive port. |
| `LVL-03-05` | The Lift needs 6 power; the 4-weight is half there. | Put the Pulley Kit on H1 (4x2=8) for the Lift; keep Steam Garden on H2's 2-weight. | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Gear Lift (S1) to Hub H1's drive port. → 3. Rope the Steam Garden (S2) to Hub H2's drive port. |
| `LVL-03-06` | H1 carries two structures; its power must cover both. | Place the Pulley Kit on H1 (4x2=8) and rope Garden (2) and Lift (6) to H1; rope Foundry Homes to H2 (3). | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Great Lift (S1) to Hub H1's drive port. → 3. Rope the Aqueduct Garden (S2) to Hub H1's drive port. → 4. Rope the Foundry Homes (S3) to Hub H2's drive port. |
| `LVL-04-01` | Six weight against eleven demand. | Place the Pulley Kit on H1 (6x2=12), then rope both Control Lift (7) and Crown Garden (4) to H1. | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Control Lift (S1) to Hub H1's drive port. → 3. Rope the Crown Garden (S2) to Hub H1's drive port. |
| `LVL-04-02` | H2 has two drive ports and 4 power. | Place the Pulley Kit on H1 (8 power) for the Lift; rope both 2-demand structures to H2's 4-weight. | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Lantern Homes (S2) to Hub H2's drive port. → 4. Rope the Roof Garden (S3) to Hub H2's drive port. |
| `LVL-04-03` | Direct H1 to H3 starves H2's homes; keep the chain. | Rope Lift to H1 and Homes to H2, link H2 to H3 (H2 passes 1), and rope Garden to H3. | 1. Rope the Crown Lift (S1) to Hub H1's drive port. → 2. Rope the Lantern Homes (S2) to Hub H2's drive port. → 3. Rope the Crown Garden (S3) to Hub H3's drive port. → 4. Link Hub H2's Out port to Hub H3's In port. |
| `LVL-04-04` | The garden needs the pulley; the lift does not. | Place the Pulley Kit on H2 (2x2=4) for Morning Garden; rope Crown Lift to H1's 3-weight. | 1. Place a Pulley Kit in Hub H2's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Morning Garden (S2) to Hub H2's drive port. |
| `LVL-04-05` | The 5-weight can feed two hubs. | Place the Pulley Kit on H1 (10 power), link H1 to H2 (2 sent), rope Lift to H1 and Homes to H2 (2+2=4). | 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Lantern Homes (S2) to Hub H2's drive port. → 4. Link Hub H1's Out port to Hub H2's In port. |
| `LVL-04-06` | H1 lifts the Lift; H2 must lift Homes and Garden together. | Place the spare Pulley Kit on H2 (2x2=4), link H1 to H2 (sends 2), and rope Lift to H1 plus Homes and Garden to H2. | 1. Place a Pulley Kit in Hub H2's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Lantern Homes (S2) to Hub H2's drive port. → 4. Rope the Crown Garden (S3) to Hub H2's drive port. → 5. Link Hub H1's Out port to Hub H2's In port. |

---

## 5. Full sample rooms (9)

### LVL-01-01 — First Haul

- **Chapter:** CHP-01 The Bottom Floor · **Order:** 1 · **Tier/Type:** Tutorial / Tutorial · **Landmark:** `WR-001` Basement Work Lamp · **Story beat:** STB-003 · **Music:** MUS-003
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Baskets, counterweights, structure ropes and Engage Brake.
- **Tutorial prompts:** `TUT-001` "Tap a counterweight, then tap a hub basket to hang it.", `TUT-002` "Tap a structure, then tap a hub port to attach its rope.", `TUT-003` "Tap Engage Brake to release the counterweights.".
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
.................1..
....................
....................
....................
.....H..............
....................
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [5, 6] | 1 | 0 | 1 |

**Loose items:** W1 mass 3; no loose Pulley Kits.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Service Lift | lift | 3 | Yes | [17, 10] | 2 | — |

**Initial rig:** {"weightsAt": {"H1": [null]}, "pulleysAt": {"H1": []}, "structureHub": {"S1": null}, "links": []} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (2 edits from initial rig; BFS evaluated 4 rigs, visited 4):

1. Place counterweight W1 (mass 3) in Hub H1's basket slot 1.
2. Rope the Service Lift (S1) to Hub H1's drive port.

**Final rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {"H1": []}, "structureHub": {"S1": "H1"}, "links": []}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 3 | 0 | 1 | 0 | 3 | S1 | S1 | — | 0 | — |

**Result:** COMPLETE — all required structures UP (Service Lift). Optional: none.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the Lift). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “The hub needs a pull and a rope.” · T2 “Hang the 3-weight on Hub H1, then rope the Service Lift to it.” · T3 step 1 at room start: “Place counterweight W1 (mass 3) in Hub H1's basket slot 1.”.

**World-awake vignette:** on first COMPLETE, `WR-001` Basement Work Lamp transforms: the caged Basement Work Lamp warms to amber and lights the vault around the hub. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

### LVL-01-03 — Bridge and Breakfast

- **Chapter:** CHP-01 The Bottom Floor · **Order:** 3 · **Tier/Type:** Easy / Standard · **Landmark:** `WR-003` Breakfast Walkway · **Story beat:** STB-005 · **Music:** MUS-003
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Shared hub power, lightest-first funding and consequence.
- **Tutorial prompts:** `TUT-005` "A hub raises the lightest loads first; lift both to keep everyone safe.".
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
....................
....................
....................
....................
.....H........1.2...
....................
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [5, 6] | 1 | 1 | 2 |

**Loose items:** W1 mass 3; Pulley Kits: 1 loose.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Footbridge | bridge | 3 | Yes | [14, 6] | 1 | — |
| S2 | Breakfast Garden | garden | 2 | Yes | [16, 6] | 1 | — |

**Initial rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {"H1": [null]}, "structureHub": {"S1": null, "S2": null}, "links": []} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (3 edits from initial rig; BFS evaluated 15 rigs, visited 15):

1. Place a Pulley Kit in Hub H1's pulley slot 1.
2. Rope the Footbridge (S1) to Hub H1's drive port.
3. Rope the Breakfast Garden (S2) to Hub H1's drive port.

**Final rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {"H1": ["K"]}, "structureHub": {"S1": "H1", "S2": "H1"}, "links": []}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 3 | 1 | 2 | 0 | 6 | S2, S1 | S2, S1 | — | 1 | — |

**Result:** COMPLETE — all required structures UP (Footbridge, Breakfast Garden). Optional: none.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the heavier Footbridge). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “The garden is light; the bridge is heavy.” · T2 “Add the Pulley Kit to H1 so the 3-weight gives 6 power, enough for both.” · T3 step 1 at room start: “Place a Pulley Kit in Hub H1's pulley slot 1.”.

**World-awake vignette:** on first COMPLETE, `WR-003` Breakfast Walkway transforms: the Breakfast Walkway planks snap into place and the window boxes green up. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

### LVL-01-04 — The Transfer Line

- **Chapter:** CHP-01 The Bottom Floor · **Order:** 4 · **Tier/Type:** Easy / Story · **Landmark:** `WR-004` Transfer Winch · **Story beat:** STB-006 · **Music:** MUS-003
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Transfer rope from Out port to In port; spare power halved.
- **Tutorial prompts:** `TUT-006` "Link a hub's gold Out port to a cyan In port to share spare power.".
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
.................1..
....................
....................
....H......H........
....................
....................
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [4, 7] | 1 | 0 | 0 |
| H2 | [11, 7] | 0 | 0 | 1 |

**Loose items:** W1 mass 4; no loose Pulley Kits.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Service Lift | lift | 2 | Yes | [17, 10] | 2 | — |

**Initial rig:** {"weightsAt": {"H1": [null], "H2": []}, "pulleysAt": {"H1": [], "H2": []}, "structureHub": {"S1": "H2"}, "links": []} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (2 edits from initial rig; BFS evaluated 7 rigs, visited 7):

1. Place counterweight W1 (mass 4) in Hub H1's basket slot 1.
2. Link Hub H1's Out port to Hub H2's In port.

**Final rig:** {"weightsAt": {"H1": ["W1"], "H2": []}, "pulleysAt": {"H1": [], "H2": []}, "structureHub": {"S1": "H2"}, "links": [["H1", "H2"]]}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 4 | 0 | 1 | 0 | 4 | — | — | — | 4 | H1→H2 (2) |
| H2 | 0 | 0 | 1 | 2 | 2 | S1 | S1 | — | 0 | — |

**Result:** COMPLETE — all required structures UP (Service Lift). Optional: none.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the Lift). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “H1 has no drive port of its own.” · T2 “Place the 4-weight on H1, then link H1's Out port to H2's In port so H2 gets 2 power.” · T3 step 1 at room start: “Place counterweight W1 (mass 4) in Hub H1's basket slot 1.”.

**World-awake vignette:** on first COMPLETE, `WR-004` Transfer Winch transforms: the Transfer Winch winds its glowing rope taut and the lift gate rises. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

### LVL-01-06 — The Basement Lock

- **Chapter:** CHP-01 The Bottom Floor · **Order:** 6 · **Tier/Type:** Easy / Finale · **Landmark:** `WR-006` Vault Furnace · **Story beat:** STB-008 · **Music:** MUS-003
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Combining trade-off and transfer on one rig.
- **Tutorial prompts:** `TUT-008` "Spare power flows on at half strength through each link.".
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
....................
....................
....................
....H.......H.......
..............1.....
............2.......
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [4, 7] | 1 | 1 | 1 |
| H2 | [12, 7] | 0 | 0 | 1 |

**Loose items:** W1 mass 3; Pulley Kits: 1 loose.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Vault Bridge | bridge | 4 | Yes | [14, 6] | 1 | — |
| S2 | Boiler Homes | homes | 1 | Yes | [12, 5] | 1 | — |

**Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": []}, "pulleysAt": {"H1": [null], "H2": []}, "structureHub": {"S1": "H1", "S2": null}, "links": []} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (3 edits from initial rig; BFS evaluated 50 rigs, visited 50):

1. Place a Pulley Kit in Hub H1's pulley slot 1.
2. Rope the Boiler Homes (S2) to Hub H2's drive port.
3. Link Hub H1's Out port to Hub H2's In port.

**Final rig:** {"weightsAt": {"H1": ["W1"], "H2": []}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": [["H1", "H2"]]}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 3 | 1 | 2 | 0 | 6 | S1 | S1 | — | 2 | H1→H2 (1) |
| H2 | 0 | 0 | 1 | 1 | 1 | S2 | S2 | — | 0 | — |

**Result:** COMPLETE — all required structures UP (Vault Bridge, Boiler Homes). Optional: none.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the heavier Vault Bridge). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “Bridge first, then pass what is spare.” · T2 “Put the Pulley Kit on H1 (6 power): H1 raises the Bridge (4) and sends 1 to H2 for Homes (1).” · T3 step 1 at room start: “Place a Pulley Kit in Hub H1's pulley slot 1.”.

**World-awake vignette:** on first COMPLETE, `WR-006` Vault Furnace transforms: the Vault Furnace relights and the basement lock bridge lowers into a safe walkway. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

### LVL-02-03 — The Flooded Row

- **Chapter:** CHP-02 The Hanging Districts · **Order:** 9 · **Tier/Type:** Medium / Story · **Landmark:** `WR-009` Flooded Laundry Row · **Story beat:** STB-013 · **Music:** MUS-005
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Flooded homes at stake alongside the Lift.
- **Tutorial prompts:** `TUT-011` "Homes and gardens count as surely as lifts: keep every required structure up.".
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
.................1..
....................
....................
....H......H........
....................
............2.......
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [4, 7] | 1 | 1 | 1 |
| H2 | [11, 7] | 1 | 0 | 1 |

**Loose items:** W1 mass 3, W2 mass 2; Pulley Kits: 1 loose.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Residential Lift | lift | 6 | Yes | [17, 10] | 2 | — |
| S2 | Flooded Homes | homes | 2 | Yes | [12, 5] | 1 | — |

**Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": [null], "H2": []}, "structureHub": {"S1": null, "S2": null}, "links": []} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (3 edits from initial rig; BFS evaluated 98 rigs, visited 98):

1. Place a Pulley Kit in Hub H1's pulley slot 1.
2. Rope the Residential Lift (S1) to Hub H1's drive port.
3. Rope the Flooded Homes (S2) to Hub H2's drive port.

**Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": []}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 3 | 1 | 2 | 0 | 6 | S1 | S1 | — | 0 | — |
| H2 | 2 | 0 | 1 | 0 | 2 | S2 | S2 | — | 0 | — |

**Result:** COMPLETE — all required structures UP (Residential Lift, Flooded Homes). Optional: none.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the heavier Residential Lift). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “The Lift needs doubled pull.” · T2 “Place the Pulley Kit on H1 (3x2=6) and rope the Lift to H1; keep Homes on H2's 2-weight.” · T3 step 1 at room start: “Place a Pulley Kit in Hub H1's pulley slot 1.”.

**World-awake vignette:** on first COMPLETE, `WR-009` Flooded Laundry Row transforms: the Flooded Laundry Row drains along its channel and warm windows return. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

### LVL-02-06 — The Hanging Districts

- **Chapter:** CHP-02 The Hanging Districts · **Order:** 12 · **Tier/Type:** Medium / Finale · **Landmark:** `WR-012` Hanging Districts Lanterns · **Story beat:** STB-016 · **Music:** MUS-005
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Three structures across one boosted hub and one plain hub.
- **Tutorial prompts:** none (hints only).
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
.................1..
....................
....................
....H.......H.......
................2...
............3.......
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [4, 7] | 1 | 1 | 2 |
| H2 | [12, 7] | 1 | 0 | 1 |

**Loose items:** W1 mass 3, W2 mass 3; Pulley Kits: 1 loose.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Hanging Lift | lift | 4 | Yes | [17, 10] | 2 | — |
| S2 | Rooftop Garden | garden | 2 | Yes | [16, 6] | 1 | — |
| S3 | Lantern Homes | homes | 3 | Yes | [12, 5] | 1 | — |

**Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": [null], "H2": []}, "structureHub": {"S1": "H1", "S2": null, "S3": null}, "links": []} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (3 edits from initial rig; BFS evaluated 156 rigs, visited 156):

1. Place a Pulley Kit in Hub H1's pulley slot 1.
2. Rope the Rooftop Garden (S2) to Hub H1's drive port.
3. Rope the Lantern Homes (S3) to Hub H2's drive port.

**Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H1", "S3": "H2"}, "links": []}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 3 | 1 | 2 | 0 | 6 | S2, S1 | S2, S1 | — | 0 | — |
| H2 | 3 | 0 | 1 | 0 | 3 | S3 | S3 | — | 0 | — |

**Result:** COMPLETE — all required structures UP (Hanging Lift, Rooftop Garden, Lantern Homes). Optional: none.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the heavier Hanging Lift). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “H1 must carry two structures; the 3-weight needs doubling.” · T2 “Put the Pulley Kit on H1 (6 power) to raise Rooftop Garden (2) and Hanging Lift (4); rope Lantern Homes to H2 (3).” · T3 step 1 at room start: “Place a Pulley Kit in Hub H1's pulley slot 1.”.

**World-awake vignette:** on first COMPLETE, `WR-012` Hanging Districts Lanterns transforms: lantern strings light along the Hanging Districts and the crooked street bridge mends. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

### LVL-03-03 — The Chain

- **Chapter:** CHP-03 The Great Mechanism · **Order:** 15 · **Tier/Type:** Medium / Standard · **Landmark:** `WR-015` Great Chain Gear · **Story beat:** STB-021 · **Music:** MUS-007
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Three-hub chain; spare power halved at each link.
- **Tutorial prompts:** `TUT-014` "Chains halve spare power at every link; plan the order.".
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
.................2..
....................
...H.....H..........
...............H....
................1...
....................
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [3, 8] | 1 | 1 | 0 |
| H2 | [9, 8] | 0 | 0 | 1 |
| H3 | [15, 7] | 0 | 0 | 1 |

**Loose items:** W1 mass 8; Pulley Kits: 1 loose.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Gear Garden | garden | 3 | Yes | [16, 6] | 1 | — |
| S2 | Upper Lift | lift | 2 | Yes | [17, 10] | 2 | — |

**Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": [], "H3": []}, "pulleysAt": {"H1": ["K"], "H2": [], "H3": []}, "structureHub": {"S1": null, "S2": null}, "links": [["H1", "H2"]]} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (3 edits from initial rig; BFS evaluated 111 rigs, visited 111):

1. Rope the Gear Garden (S1) to Hub H2's drive port.
2. Rope the Upper Lift (S2) to Hub H3's drive port.
3. Link Hub H2's Out port to Hub H3's In port.

**Final rig:** {"weightsAt": {"H1": ["W1"], "H2": [], "H3": []}, "pulleysAt": {"H1": ["K"], "H2": [], "H3": []}, "structureHub": {"S1": "H2", "S2": "H3"}, "links": [["H1", "H2"], ["H2", "H3"]]}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 8 | 1 | 2 | 0 | 16 | — | — | — | 16 | H1→H2 (8) |
| H2 | 0 | 0 | 1 | 8 | 8 | S1 | S1 | — | 5 | H2→H3 (2) |
| H3 | 0 | 0 | 1 | 2 | 2 | S2 | S2 | — | 0 | — |

**Result:** COMPLETE — all required structures UP (Gear Garden, Upper Lift). Optional: none.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the heavier Gear Garden). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “H2 sits between H1 and H3 on the chain.” · T2 “Rope Gear Garden to H2 and Upper Lift to H3, then link H2 to H3 so 2 spare power reaches H3.” · T3 step 1 at room start: “Rope the Gear Garden (S1) to Hub H2's drive port.”.

**World-awake vignette:** on first COMPLETE, `WR-015` Great Chain Gear transforms: the Great Chain Gear turns, taut golden links glowing with teal power. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

### LVL-04-03 — The Great Chain

- **Chapter:** CHP-04 The Final Counterweight · **Order:** 21 · **Tier/Type:** Hard / Story · **Landmark:** `WR-021` Great Chain Crown · **Story beat:** STB-029 · **Music:** MUS-009
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Required three-hub chain for the Great Chain story beat.
- **Tutorial prompts:** none (hints only).
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
.................1..
....................
...H.....H..........
...............H....
................3...
............2.......
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [3, 8] | 1 | 1 | 1 |
| H2 | [9, 8] | 1 | 0 | 1 |
| H3 | [15, 7] | 0 | 0 | 1 |

**Loose items:** W1 mass 8, W2 mass 4; Pulley Kits: 1 loose.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Crown Lift | lift | 8 | Yes | [17, 10] | 2 | — |
| S2 | Lantern Homes | homes | 5 | Yes | [12, 5] | 1 | — |
| S3 | Crown Garden | garden | 1 | Yes | [16, 6] | 1 | — |

**Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"], "H3": []}, "pulleysAt": {"H1": ["K"], "H2": [], "H3": []}, "structureHub": {"S1": null, "S2": null, "S3": null}, "links": [["H1", "H2"]]} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (4 edits from initial rig; BFS evaluated 1262 rigs, visited 1262):

1. Rope the Crown Lift (S1) to Hub H1's drive port.
2. Rope the Lantern Homes (S2) to Hub H2's drive port.
3. Rope the Crown Garden (S3) to Hub H3's drive port.
4. Link Hub H2's Out port to Hub H3's In port.

**Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"], "H3": []}, "pulleysAt": {"H1": ["K"], "H2": [], "H3": []}, "structureHub": {"S1": "H1", "S2": "H2", "S3": "H3"}, "links": [["H1", "H2"], ["H2", "H3"]]}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 8 | 1 | 2 | 0 | 16 | S1 | S1 | — | 8 | H1→H2 (4) |
| H2 | 4 | 0 | 1 | 4 | 8 | S2 | S2 | — | 3 | H2→H3 (1) |
| H3 | 0 | 0 | 1 | 1 | 1 | S3 | S3 | — | 0 | — |

**Result:** COMPLETE — all required structures UP (Crown Lift, Lantern Homes, Crown Garden). Optional: none.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the heavier Crown Lift). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “Direct H1 to H3 starves H2's homes; keep the chain.” · T2 “Rope Lift to H1 and Homes to H2, link H2 to H3 (H2 passes 1), and rope Garden to H3.” · T3 step 1 at room start: “Rope the Crown Lift (S1) to Hub H1's drive port.”.

**World-awake vignette:** on first COMPLETE, `WR-021` Great Chain Crown transforms: the Great Chain Crown tightens into a steady golden ring above the Control Spire lift. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

### LVL-04-06 — The Final Counterweight

- **Chapter:** CHP-04 The Final Counterweight · **Order:** 24 · **Tier/Type:** Expert / Finale · **Landmark:** `WR-024` Control Spire Crown · **Story beat:** STB-032 · **Music:** MUS-009
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **Goal:** raise every required structure; Kip rides the Lift to the exit at the top.
- **New mechanic / focus:** Expert finale: both pulley kits, a transfer link, three required structures and the Final Choice.
- **Tutorial prompts:** none (hints only).
- **Accessibility variant:** standard room; see `accessibility-localization.md` for global modes (colour-blind palette, high contrast, large text, reduced motion, hint auto-assist).

**ASCII map (anchor cells; bottom row first in source, shown top-down here):**

```text
.................X..
.................1..
....................
...H.....H........4.
...............H....
................3...
............2.......
....................
....................
....................
..K.................
....................
```

**Hubs:**

| Hub | Cell | Basket slots | Pulley slots | Drive ports (player) |
|---|---|---|---|---|
| H1 | [3, 8] | 1 | 1 | 1 |
| H2 | [9, 8] | 1 | 1 | 2 |
| H3 | [15, 7] | 0 | 0 | 1 |

**Loose items:** W1 mass 5, W2 mass 2; Pulley Kits: 2 loose.

**Structures:**

| Structure | Name | Kind | Demand | Required | Anchor cell | Up cells | Locked hub |
|---|---|---|---|---|---|---|---|
| S1 | Crown Lift | lift | 5 | Yes | [17, 10] | 2 | — |
| S2 | Lantern Homes | homes | 3 | Yes | [12, 5] | 1 | — |
| S3 | Crown Garden | garden | 2 | Yes | [16, 6] | 1 | — |
| S4 | Crown Signal | signal | 1 | No (optional) | [18, 8] | 1 | — |

**Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"], "H3": []}, "pulleysAt": {"H1": ["K"], "H2": [null], "H3": []}, "structureHub": {"S1": null, "S2": null, "S3": null, "S4": null}, "links": []} (loose items not listed are in the tray; structures not listed are detached).

**Verified intended solution** (5 edits from initial rig; BFS evaluated 10770 rigs, visited 10770):

1. Place a Pulley Kit in Hub H2's pulley slot 1.
2. Rope the Crown Lift (S1) to Hub H1's drive port.
3. Rope the Lantern Homes (S2) to Hub H2's drive port.
4. Rope the Crown Garden (S3) to Hub H2's drive port.
5. Link Hub H1's Out port to Hub H2's In port.

**Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"], "H3": []}, "pulleysAt": {"H1": ["K"], "H2": ["K"], "H3": []}, "structureHub": {"S1": "H1", "S2": "H2", "S3": "H2", "S4": null}, "links": [["H1", "H2"]]}.

**Evaluation trace after Engage (funding order: demand ascending, then structure ID):**

| Hub | Weight sum | Kits | Ratio | Incoming | Available | Attached (ordered) | Funded (up) | Left down | Surplus | Transfer out |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 5 | 1 | 2 | 0 | 10 | S1 | S1 | — | 5 | H1→H2 (2) |
| H2 | 2 | 1 | 2 | 2 | 6 | S3, S2 | S3, S2 | — | 1 | — |
| H3 | 0 | 0 | 1 | 0 | 0 | — | — | — | 0 | — |

**Result:** COMPLETE — all required structures UP (Crown Lift, Lantern Homes, Crown Garden). Optional: Crown Signal — down.

**Consequence if short:** a hub funds the lightest attached demands first, so any attempt that leaves too little power names the downed required structure in the Consequence Ledger (for example the heavier Crown Lift). The player is never scolded; they simply adjust and Engage again.

**Hints:** T1 “H1 lifts the Lift; H2 must lift Homes and Garden together.” · T2 “Place the spare Pulley Kit on H2 (2x2=4), link H1 to H2 (sends 2), and rope Lift to H1 plus Homes and Garden to H2.” · T3 step 1 at room start: “Place a Pulley Kit in Hub H2's pulley slot 1.”.

**World-awake vignette:** on first COMPLETE, `WR-024` Control Spire Crown transforms: the Control Spire Crown parts its brass petals with warm dawn light and the compass floor glows. Kip cheers, the result chip shows COMPLETE with hint count, and Next Room unlocks.

---

## 6. Compact rooms — Chapters 1 and 2

### LVL-01-02 — Give Me Leverage

- **Chapter:** CHP-01 The Bottom Floor · **Order:** 2 · **Tier/Type:** Easy / Standard · **Landmark:** `WR-002` Boiler Crane · **Story beat:** STB-004 · **Music:** MUS-003
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Pulley Kit and mechanical advantage (power = weight x ratio).
- **Tutorial prompts:** `TUT-004` "A Pulley Kit multiplies a hub's lifting power.".
- **Hubs:** H1 at [5, 6] (baskets 1, pulley slots 1, ports 1).
- **Loose items:** W1 mass 2; Pulley Kits 1 loose.
- **Structures:** S1 Service Lift (lift, demand 4, required, cell [17, 10], up 2).
- **Initial rig:** {"weightsAt": {}, "pulleysAt": {}, "structureHub": {"S1": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 8):** 1. Place counterweight W1 (mass 2) in Hub H1's basket slot 1. → 2. Place a Pulley Kit in Hub H1's pulley slot 1. → 3. Rope the Service Lift (S1) to Hub H1's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {"H1": ["K"]}, "structureHub": {"S1": "H1"}, "links": []}.
- **Evaluation:** H1: W 2 × ratio 2 + incoming 0 = 4, funds [S1]; all required UP → COMPLETE.
- **Hints:** T1 “Two units of pull will not lift four.” · T2 “Place the Pulley Kit in H1's pulley slot to double the 2-weight's power to 4.” · T3: 1. Place counterweight W1 (mass 2) in Hub H1's basket slot 1. → 2. Place a Pulley Kit in Hub H1's pulley slot 1. → 3. Rope the Service Lift (S1) to Hub H1's drive port..
- **World-awake:** `WR-002` Boiler Crane transforms for LVL-01-02; optional structures: none. The room is untimed and has no fail state.

---
### LVL-01-05 — Which Rope Where

- **Chapter:** CHP-01 The Bottom Floor · **Order:** 5 · **Tier/Type:** Easy / Standard · **Landmark:** `WR-005` Boiler Row Doors · **Story beat:** STB-007 · **Music:** MUS-003
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Choosing which hub each structure rope plugs into.
- **Tutorial prompts:** `TUT-007` "Tap a structure to move its rope to a different hub.".
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 0, ports 1); H2 at [11, 7] (baskets 1, pulley slots 0, ports 1).
- **Loose items:** W1 mass 5, W2 mass 2; no Pulley Kits.
- **Structures:** S1 Service Lift (lift, demand 5, required, cell [17, 10], up 2); S2 Boiler Homes (homes, demand 2, required, cell [12, 5], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W2"], "H2": ["W1"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (2 edits; BFS evaluated 28):** 1. Rope the Service Lift (S1) to Hub H2's drive port. → 2. Rope the Boiler Homes (S2) to Hub H1's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W2"], "H2": ["W1"]}, "pulleysAt": {"H1": [], "H2": []}, "structureHub": {"S1": "H2", "S2": "H1"}, "links": []}.
- **Evaluation:** H1: W 2 × ratio 1 + incoming 0 = 2, funds [S2]; H2: W 5 × ratio 1 + incoming 0 = 5, funds [S1]; all required UP → COMPLETE.
- **Hints:** T1 “Match each structure to the weight already on a hub.” · T2 “Rope the Service Lift to H2 (weight 5) and Boiler Homes to H1 (weight 2).” · T3: 1. Rope the Service Lift (S1) to Hub H2's drive port. → 2. Rope the Boiler Homes (S2) to Hub H1's drive port..
- **World-awake:** `WR-005` Boiler Row Doors transforms for LVL-01-05; optional structures: none. The room is untimed and has no fail state.

---
### LVL-02-01 — The Hanging Gate

- **Chapter:** CHP-02 The Hanging Districts · **Order:** 7 · **Tier/Type:** Easy / Tutorial · **Landmark:** `WR-007` Hanging Gate Bridge · **Story beat:** STB-011 · **Music:** MUS-005
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Two-hub allocation with one pulley kit and two weights.
- **Tutorial prompts:** `TUT-009` "Weights and kits can be moved between hubs any time before Engage.".
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 1, ports 1); H2 at [11, 7] (baskets 1, pulley slots 0, ports 1).
- **Loose items:** W1 mass 2, W2 mass 3; Pulley Kits 1 loose.
- **Structures:** S1 District Gate Lift (lift, demand 4, required, cell [17, 10], up 2); S2 Hanging Garden (garden, demand 2, required, cell [16, 6], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W2"], "H2": ["W1"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 98):** 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the District Gate Lift (S1) to Hub H1's drive port. → 3. Rope the Hanging Garden (S2) to Hub H2's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W2"], "H2": ["W1"]}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": []}.
- **Evaluation:** H1: W 3 × ratio 2 + incoming 0 = 6, funds [S1]; H2: W 2 × ratio 1 + incoming 0 = 2, funds [S2]; all required UP → COMPLETE.
- **Hints:** T1 “One hub has a pulley slot; the other has the light weight.” · T2 “Put the Pulley Kit on H1 so the 3-weight gives 6 for the Lift; rope the Garden to H2's 2-weight.” · T3: 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the District Gate Lift (S1) to Hub H1's drive port. → 3. Rope the Hanging Garden (S2) to Hub H2's drive port..
- **World-awake:** `WR-007` Hanging Gate Bridge transforms for LVL-02-01; optional structures: none. The room is untimed and has no fail state.

---
### LVL-02-02 — Counterflow

- **Chapter:** CHP-02 The Hanging Districts · **Order:** 8 · **Tier/Type:** Easy / Standard · **Landmark:** `WR-008` Sky Rope Bridge · **Story beat:** STB-012 · **Music:** MUS-005
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Counterflow: structure on H1, garden fed through the link.
- **Tutorial prompts:** `TUT-010` "A hub with two ropes raises the lighter load; add power for both.".
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 1, ports 1); H2 at [12, 7] (baskets 0, pulley slots 0, ports 1).
- **Loose items:** W1 mass 4; Pulley Kits 1 loose.
- **Structures:** S1 Sky Bridge (bridge, demand 4, required, cell [14, 6], up 1); S2 Hanging Garden (garden, demand 2, required, cell [16, 6], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {}, "structureHub": {"S1": "H1", "S2": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 50):** 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Hanging Garden (S2) to Hub H2's drive port. → 3. Link Hub H1's Out port to Hub H2's In port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": []}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": [["H1", "H2"]]}.
- **Evaluation:** H1: W 4 × ratio 2 + incoming 0 = 8, funds [S1], passes 2; H2: W 0 × ratio 1 + incoming 2 = 2, funds [S2]; all required UP → COMPLETE.
- **Hints:** T1 “The bridge takes half of H1's boosted power.” · T2 “Add the Pulley Kit to H1 (8 power), link H1 to H2, and rope the Garden to H2.” · T3: 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Hanging Garden (S2) to Hub H2's drive port. → 3. Link Hub H1's Out port to Hub H2's In port..
- **World-awake:** `WR-008` Sky Rope Bridge transforms for LVL-02-02; optional structures: none. The room is untimed and has no fail state.

---
### LVL-02-04 — The Workshop Line

- **Chapter:** CHP-02 The Hanging Districts · **Order:** 10 · **Tier/Type:** Medium / Standard · **Landmark:** `WR-010` Workshop Chimes · **Story beat:** STB-014 · **Music:** MUS-005
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** One hub carrying two structures; no structure on the donor hub.
- **Tutorial prompts:** `TUT-012` "Watch the Consequence Ledger: downed residents are named there.".
- **Hubs:** H1 at [4, 8] (baskets 1, pulley slots 0, ports 0); H2 at [11, 7] (baskets 0, pulley slots 0, ports 2).
- **Loose items:** W1 mass 6; no Pulley Kits.
- **Structures:** S1 Workshop Lift (lift, demand 2, required, cell [17, 10], up 2); S2 Workshop Chimes (garden, demand 1, required, cell [16, 6], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 21):** 1. Rope the Workshop Lift (S1) to Hub H2's drive port. → 2. Rope the Workshop Chimes (S2) to Hub H2's drive port. → 3. Link Hub H1's Out port to Hub H2's In port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": []}, "pulleysAt": {"H1": [], "H2": []}, "structureHub": {"S1": "H2", "S2": "H2"}, "links": [["H1", "H2"]]}.
- **Evaluation:** H1: W 6 × ratio 1 + incoming 0 = 6, funds [—], passes 3; H2: W 0 × ratio 1 + incoming 3 = 3, funds [S2, S1]; all required UP → COMPLETE.
- **Hints:** T1 “Give H2 a transfer from H1.” · T2 “Link H1 to H2 so H2 gets 3 power, then rope both Workshop Lift (2) and Workshop Chimes (1) to H2.” · T3: 1. Rope the Workshop Lift (S1) to Hub H2's drive port. → 2. Rope the Workshop Chimes (S2) to Hub H2's drive port. → 3. Link Hub H1's Out port to Hub H2's In port..
- **World-awake:** `WR-010` Workshop Chimes transforms for LVL-02-04; optional structures: none. The room is untimed and has no fail state.

---
### LVL-02-05 — A Light Load

- **Chapter:** CHP-02 The Hanging Districts · **Order:** 11 · **Tier/Type:** Easy / Relief · **Landmark:** `WR-011` Kitchen Lane · **Story beat:** STB-015 · **Music:** MUS-005
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Relief room: rebuild confidence with a two-hub rig.
- **Tutorial prompts:** none (hints only).
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 0, ports 1); H2 at [11, 7] (baskets 1, pulley slots 0, ports 1).
- **Loose items:** W1 mass 2, W2 mass 1; no Pulley Kits.
- **Structures:** S1 District Lift (lift, demand 2, required, cell [17, 10], up 2); S2 Kitchen Garden (garden, demand 1, required, cell [16, 6], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": "H2"}, "links": []}.
- **Verified intended solution (2 edits; BFS evaluated 23):** 1. Place counterweight W2 (mass 1) in Hub H2's basket slot 1. → 2. Rope the District Lift (S1) to Hub H1's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": [], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": []}.
- **Evaluation:** H1: W 2 × ratio 1 + incoming 0 = 2, funds [S1]; H2: W 1 × ratio 1 + incoming 0 = 1, funds [S2]; all required UP → COMPLETE.
- **Hints:** T1 “The garden is waiting for its own small weight.” · T2 “Place the 1-weight on H2 and rope the District Lift to H1's 2-weight.” · T3: 1. Place counterweight W2 (mass 1) in Hub H2's basket slot 1. → 2. Rope the District Lift (S1) to Hub H1's drive port..
- **World-awake:** `WR-011` Kitchen Lane transforms for LVL-02-05; optional structures: none. The room is untimed and has no fail state.

---
## 7. Compact rooms — Chapters 3 and 4

### LVL-03-01 — The First Counterweight

- **Chapter:** CHP-03 The Great Mechanism · **Order:** 13 · **Tier/Type:** Medium / Tutorial · **Landmark:** `WR-013` First Counterweight Shaft · **Story beat:** STB-019 · **Music:** MUS-007
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Large weight times pulley feeding a drive-only hub.
- **Tutorial prompts:** `TUT-013` "A heavy counterweight and a Pulley Kit can feed a whole second hub.".
- **Hubs:** H1 at [4, 8] (baskets 1, pulley slots 1, ports 0); H2 at [12, 7] (baskets 0, pulley slots 0, ports 1).
- **Loose items:** W1 mass 6; Pulley Kits 1 loose.
- **Structures:** S1 Great Lift (lift, demand 6, required, cell [17, 10], up 2).
- **Initial rig:** {"weightsAt": {}, "pulleysAt": {}, "structureHub": {"S1": null}, "links": []}.
- **Verified intended solution (4 edits; BFS evaluated 23):** 1. Place counterweight W1 (mass 6) in Hub H1's basket slot 1. → 2. Place a Pulley Kit in Hub H1's pulley slot 1. → 3. Rope the Great Lift (S1) to Hub H2's drive port. → 4. Link Hub H1's Out port to Hub H2's In port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": []}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H2"}, "links": [["H1", "H2"]]}.
- **Evaluation:** H1: W 6 × ratio 2 + incoming 0 = 12, funds [—], passes 6; H2: W 0 × ratio 1 + incoming 6 = 6, funds [S1]; all required UP → COMPLETE.
- **Hints:** T1 “No structure hangs on H1.” · T2 “Place the 6-weight and Pulley Kit on H1 (12 power), link H1 to H2, and rope the Great Lift to H2.” · T3: 1. Place counterweight W1 (mass 6) in Hub H1's basket slot 1. → 2. Place a Pulley Kit in Hub H1's pulley slot 1. → 3. Rope the Great Lift (S1) to Hub H2's drive port. → 4. Link Hub H1's Out port to Hub H2's In port..
- **World-awake:** `WR-013` First Counterweight Shaft transforms for LVL-03-01; optional structures: none. The room is untimed and has no fail state.

---
### LVL-03-02 — Two Districts, One Weight

- **Chapter:** CHP-03 The Great Mechanism · **Order:** 14 · **Tier/Type:** Medium / Standard · **Landmark:** `WR-014` Foundry Windows · **Story beat:** STB-020 · **Music:** MUS-007
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Matching weights to separate districts while using one kit.
- **Tutorial prompts:** none (hints only).
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 1, ports 1); H2 at [11, 7] (baskets 1, pulley slots 0, ports 1).
- **Loose items:** W1 mass 5, W2 mass 3; Pulley Kits 1 loose.
- **Structures:** S1 District Lift (lift, demand 6, required, cell [17, 10], up 2); S2 Foundry Homes (homes, demand 3, required, cell [12, 5], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 98):** 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the District Lift (S1) to Hub H1's drive port. → 3. Rope the Foundry Homes (S2) to Hub H2's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": []}.
- **Evaluation:** H1: W 5 × ratio 2 + incoming 0 = 10, funds [S1]; H2: W 3 × ratio 1 + incoming 0 = 3, funds [S2]; all required UP → COMPLETE.
- **Hints:** T1 “One hub has a pulley slot.” · T2 “Put the Pulley Kit on H1 (5x2=10) for the Lift (6); rope Foundry Homes to H2's 3-weight.” · T3: 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the District Lift (S1) to Hub H1's drive port. → 3. Rope the Foundry Homes (S2) to Hub H2's drive port..
- **World-awake:** `WR-014` Foundry Windows transforms for LVL-03-02; optional structures: none. The room is untimed and has no fail state.

---
### LVL-03-04 — The Keeper's Counterweight

- **Chapter:** CHP-03 The Great Mechanism · **Order:** 16 · **Tier/Type:** Hard / Story · **Landmark:** `WR-016` Keeper's Balcony · **Story beat:** STB-022 · **Music:** MUS-007
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Keeper's choice: pulley the small weight or link surplus.
- **Tutorial prompts:** none (hints only).
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 1, ports 1); H2 at [11, 7] (baskets 1, pulley slots 1, ports 1).
- **Loose items:** W1 mass 7, W2 mass 2; Pulley Kits 1 loose.
- **Structures:** S1 Keeper's Lift (lift, demand 7, required, cell [17, 10], up 2); S2 Foundry Homes (homes, demand 4, required, cell [12, 5], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 132):** 1. Place a Pulley Kit in Hub H2's pulley slot 1. → 2. Rope the Keeper's Lift (S1) to Hub H1's drive port. → 3. Rope the Foundry Homes (S2) to Hub H2's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": [null], "H2": ["K"]}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": []}.
- **Evaluation:** H1: W 7 × ratio 1 + incoming 0 = 7, funds [S1]; H2: W 2 × ratio 2 + incoming 0 = 4, funds [S2]; all required UP → COMPLETE.
- **Hints:** T1 “One weight already matches its structure; the small one needs help.” · T2 “Place the Pulley Kit on H2 (2x2=4) for Foundry Homes; rope Keeper's Lift to H1's 7-weight.” · T3: 1. Place a Pulley Kit in Hub H2's pulley slot 1. → 2. Rope the Keeper's Lift (S1) to Hub H1's drive port. → 3. Rope the Foundry Homes (S2) to Hub H2's drive port..
- **World-awake:** `WR-016` Keeper's Balcony transforms for LVL-03-04; optional structures: none. The room is untimed and has no fail state.

---
### LVL-03-05 — A Steady Load

- **Chapter:** CHP-03 The Great Mechanism · **Order:** 17 · **Tier/Type:** Easy / Relief · **Landmark:** `WR-017` Steam Garden · **Story beat:** STB-023 · **Music:** MUS-007
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Relief room: one boosted hub and one plain hub.
- **Tutorial prompts:** none (hints only).
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 1, ports 1); H2 at [11, 7] (baskets 1, pulley slots 0, ports 1).
- **Loose items:** W1 mass 4, W2 mass 2; Pulley Kits 1 loose.
- **Structures:** S1 Gear Lift (lift, demand 6, required, cell [17, 10], up 2); S2 Steam Garden (garden, demand 2, required, cell [16, 6], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 98):** 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Gear Lift (S1) to Hub H1's drive port. → 3. Rope the Steam Garden (S2) to Hub H2's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": []}.
- **Evaluation:** H1: W 4 × ratio 2 + incoming 0 = 8, funds [S1]; H2: W 2 × ratio 1 + incoming 0 = 2, funds [S2]; all required UP → COMPLETE.
- **Hints:** T1 “The Lift needs 6 power; the 4-weight is half there.” · T2 “Put the Pulley Kit on H1 (4x2=8) for the Lift; keep Steam Garden on H2's 2-weight.” · T3: 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Gear Lift (S1) to Hub H1's drive port. → 3. Rope the Steam Garden (S2) to Hub H2's drive port..
- **World-awake:** `WR-017` Steam Garden transforms for LVL-03-05; optional structures: none. The room is untimed and has no fail state.

---
### LVL-03-06 — The Great Mechanism

- **Chapter:** CHP-03 The Great Mechanism · **Order:** 18 · **Tier/Type:** Hard / Finale · **Landmark:** `WR-018` Great Mechanism Core · **Story beat:** STB-024 · **Music:** MUS-007
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Three structures, one boosted two-port hub and one plain hub.
- **Tutorial prompts:** none (hints only).
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 1, ports 2); H2 at [12, 7] (baskets 1, pulley slots 0, ports 1).
- **Loose items:** W1 mass 4, W2 mass 3; Pulley Kits 1 loose.
- **Structures:** S1 Great Lift (lift, demand 6, required, cell [17, 10], up 2); S2 Aqueduct Garden (garden, demand 2, required, cell [16, 6], up 1); S3 Foundry Homes (homes, demand 3, required, cell [12, 5], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null, "S3": null}, "links": []}.
- **Verified intended solution (4 edits; BFS evaluated 371):** 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Great Lift (S1) to Hub H1's drive port. → 3. Rope the Aqueduct Garden (S2) to Hub H1's drive port. → 4. Rope the Foundry Homes (S3) to Hub H2's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H1", "S3": "H2"}, "links": []}.
- **Evaluation:** H1: W 4 × ratio 2 + incoming 0 = 8, funds [S2, S1]; H2: W 3 × ratio 1 + incoming 0 = 3, funds [S3]; all required UP → COMPLETE.
- **Hints:** T1 “H1 carries two structures; its power must cover both.” · T2 “Place the Pulley Kit on H1 (4x2=8) and rope Garden (2) and Lift (6) to H1; rope Foundry Homes to H2 (3).” · T3: 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Great Lift (S1) to Hub H1's drive port. → 3. Rope the Aqueduct Garden (S2) to Hub H1's drive port. → 4. Rope the Foundry Homes (S3) to Hub H2's drive port..
- **World-awake:** `WR-018` Great Mechanism Core transforms for LVL-03-06; optional structures: none. The room is untimed and has no fail state.

---
### LVL-04-01 — The Control Lift

- **Chapter:** CHP-04 The Final Counterweight · **Order:** 19 · **Tier/Type:** Medium / Tutorial · **Landmark:** `WR-019` Control Lift Shaft · **Story beat:** STB-027 · **Music:** MUS-009
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Combined trade-off and pulley on one single hub.
- **Tutorial prompts:** `TUT-015` "Every required structure must be up when the brake releases.".
- **Hubs:** H1 at [5, 7] (baskets 1, pulley slots 1, ports 2).
- **Loose items:** W1 mass 6; Pulley Kits 1 loose.
- **Structures:** S1 Control Lift (lift, demand 7, required, cell [17, 10], up 2); S2 Crown Garden (garden, demand 4, required, cell [16, 6], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 15):** 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Control Lift (S1) to Hub H1's drive port. → 3. Rope the Crown Garden (S2) to Hub H1's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {"H1": ["K"]}, "structureHub": {"S1": "H1", "S2": "H1"}, "links": []}.
- **Evaluation:** H1: W 6 × ratio 2 + incoming 0 = 12, funds [S2, S1]; all required UP → COMPLETE.
- **Hints:** T1 “Six weight against eleven demand.” · T2 “Place the Pulley Kit on H1 (6x2=12), then rope both Control Lift (7) and Crown Garden (4) to H1.” · T3: 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Control Lift (S1) to Hub H1's drive port. → 3. Rope the Crown Garden (S2) to Hub H1's drive port..
- **World-awake:** `WR-019` Control Lift Shaft transforms for LVL-04-01; optional structures: none. The room is untimed and has no fail state.

---
### LVL-04-02 — Two Districts

- **Chapter:** CHP-04 The Final Counterweight · **Order:** 20 · **Tier/Type:** Hard / Standard · **Landmark:** `WR-020` Lantern Gallery · **Story beat:** STB-028 · **Music:** MUS-009
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Port limits: two-port hub for two small structures.
- **Tutorial prompts:** none (hints only).
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 1, ports 1); H2 at [11, 7] (baskets 1, pulley slots 0, ports 2).
- **Loose items:** W1 mass 4, W2 mass 4; Pulley Kits 1 loose.
- **Structures:** S1 Crown Lift (lift, demand 5, required, cell [17, 10], up 2); S2 Lantern Homes (homes, demand 2, required, cell [12, 5], up 1); S3 Roof Garden (garden, demand 2, required, cell [16, 6], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null, "S3": null}, "links": []}.
- **Verified intended solution (4 edits; BFS evaluated 371):** 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Lantern Homes (S2) to Hub H2's drive port. → 4. Rope the Roof Garden (S3) to Hub H2's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2", "S3": "H2"}, "links": []}.
- **Evaluation:** H1: W 4 × ratio 2 + incoming 0 = 8, funds [S1]; H2: W 4 × ratio 1 + incoming 0 = 4, funds [S2, S3]; all required UP → COMPLETE.
- **Hints:** T1 “H2 has two drive ports and 4 power.” · T2 “Place the Pulley Kit on H1 (8 power) for the Lift; rope both 2-demand structures to H2's 4-weight.” · T3: 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Lantern Homes (S2) to Hub H2's drive port. → 4. Rope the Roof Garden (S3) to Hub H2's drive port..
- **World-awake:** `WR-020` Lantern Gallery transforms for LVL-04-02; optional structures: none. The room is untimed and has no fail state.

---
### LVL-04-04 — A Quiet Morning

- **Chapter:** CHP-04 The Final Counterweight · **Order:** 22 · **Tier/Type:** Easy / Relief · **Landmark:** `WR-022` Morning Terrace · **Story beat:** STB-030 · **Music:** MUS-009
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Relief room before the final mechanism.
- **Tutorial prompts:** none (hints only).
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 0, ports 1); H2 at [11, 7] (baskets 1, pulley slots 1, ports 1).
- **Loose items:** W1 mass 3, W2 mass 2; Pulley Kits 1 loose.
- **Structures:** S1 Crown Lift (lift, demand 3, required, cell [17, 10], up 2); S2 Morning Garden (garden, demand 4, required, cell [16, 6], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (3 edits; BFS evaluated 98):** 1. Place a Pulley Kit in Hub H2's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Morning Garden (S2) to Hub H2's drive port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": [], "H2": ["K"]}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": []}.
- **Evaluation:** H1: W 3 × ratio 1 + incoming 0 = 3, funds [S1]; H2: W 2 × ratio 2 + incoming 0 = 4, funds [S2]; all required UP → COMPLETE.
- **Hints:** T1 “The garden needs the pulley; the lift does not.” · T2 “Place the Pulley Kit on H2 (2x2=4) for Morning Garden; rope Crown Lift to H1's 3-weight.” · T3: 1. Place a Pulley Kit in Hub H2's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Morning Garden (S2) to Hub H2's drive port..
- **World-awake:** `WR-022` Morning Terrace transforms for LVL-04-04; optional structures: none. The room is untimed and has no fail state.

---
### LVL-04-05 — The Great Mechanism Stirs

- **Chapter:** CHP-04 The Final Counterweight · **Order:** 23 · **Tier/Type:** Hard / Standard · **Landmark:** `WR-023` Mechanism Heart · **Story beat:** STB-031 · **Music:** MUS-009
- **Difficulty targets (`ASM`):** target intensity {s['targetIntensity']}/5, first-try target {s['firstTryTargetPct']}%, expected time {s['expectedTimeSec']} s.
- **New mechanic / focus:** Pulley plus transfer link to lift a heavy home.
- **Tutorial prompts:** none (hints only).
- **Hubs:** H1 at [4, 7] (baskets 1, pulley slots 1, ports 1); H2 at [12, 7] (baskets 1, pulley slots 0, ports 1).
- **Loose items:** W1 mass 5, W2 mass 2; Pulley Kits 1 loose.
- **Structures:** S1 Crown Lift (lift, demand 6, required, cell [17, 10], up 2); S2 Lantern Homes (homes, demand 4, required, cell [12, 5], up 1).
- **Initial rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {}, "structureHub": {"S1": null, "S2": null}, "links": []}.
- **Verified intended solution (4 edits; BFS evaluated 195):** 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Lantern Homes (S2) to Hub H2's drive port. → 4. Link Hub H1's Out port to Hub H2's In port..
- **Final rig:** {"weightsAt": {"H1": ["W1"], "H2": ["W2"]}, "pulleysAt": {"H1": ["K"], "H2": []}, "structureHub": {"S1": "H1", "S2": "H2"}, "links": [["H1", "H2"]]}.
- **Evaluation:** H1: W 5 × ratio 2 + incoming 0 = 10, funds [S1], passes 2; H2: W 2 × ratio 1 + incoming 2 = 4, funds [S2]; all required UP → COMPLETE.
- **Hints:** T1 “The 5-weight can feed two hubs.” · T2 “Place the Pulley Kit on H1 (10 power), link H1 to H2 (2 sent), rope Lift to H1 and Homes to H2 (2+2=4).” · T3: 1. Place a Pulley Kit in Hub H1's pulley slot 1. → 2. Rope the Crown Lift (S1) to Hub H1's drive port. → 3. Rope the Lantern Homes (S2) to Hub H2's drive port. → 4. Link Hub H1's Out port to Hub H2's In port..
- **World-awake:** `WR-023` Mechanism Heart transforms for LVL-04-05; optional structures: none. The room is untimed and has no fail state.

---
## 8. Final room and Final Choice content (`LVL-04-06`)

- After `LVL-04-06` COMPLETE and the Control Spire Crown world-awake vignette, the story flows into `STB-032` / `STB-033` and opens the Final Choice overlay (`SCR-PLAY-06`). The player has just raised Crown Lift, Lantern Homes and Crown Garden using both pulley kits and a transfer link; the Steward has stepped aside and the Cradled's slow heartbeat can be heard through the floor.
- **Option A — OPEN THE CROWN (release the Cradled):** Kip unlocks the Great Mechanism so the Crown opens, the Cradled rises gently, and the tower's districts ride its quiet new balance up into a clearing dawn. Epilogue `STB-034` *The City That Let the Sky In* (`MUS-015`, `WR-024` crown open). Hopeful outcome: the inhabitants are no longer sealed away from the sky, and the trapped Cradled is free without the tower falling.
- **Option B — KEEP THE BALANCE (hold the lock):** Kip re-balances the Great Mechanism so the Cradled sleeps safely beneath the foundations and the tower remains a protected, sealed city with its districts held in repaired equilibrium. Epilogue `STB-035` *The City That Held the Sky* (`MUS-016`, `WR-024` crown calm/steady). Hopeful outcome: the inhabitants keep their safe haven, the Cradled rests undisturbed, and the repaired districts stay lit and balanced.
- **Equal dignity rules:** both cards use identical geometry, size, wording length and brightness (`AST-UI-028` open/hold, `ANM-UI-029` equal hover lift); no option is pre-highlighted, no timer or countdown is shown, no reward/currency/score/achievement is attached to either, no option is framed as good/bad, and the player may stay on the screen as long as they wish. After confirming (two-step confirm on `SCR-PLAY-06`), the chosen epilogue plays. From the epilogue they may choose `Continue` (goes to the Tower Map/menu) or `View the other ending` (replays the Final Choice from `SCR-PLAY-06` with both options equally open; no default remembered as "right"). The choice is saved as `final_choice = OPEN | HOLD` for journal/epilogue display only; one slot is kept so the player can revisit; analytics record only `final_choice_made` with `{choice}` after consent (never required to complete).
- **No "correct" answer:** QA test cases verify symmetric wording, equal visual weight, no timer, no forced choice, both epilogues reachable, both epilogues complete without requiring 100% stars, and identical star/reward totals for both options (`TC-PRG-003`, `TC-PRG-004`).
- **Story lead-in:** `STB-032` records the Steward's confession and the Cradled reveal; `STB-033` is the Final Choice prompt. Full text is owned by `narrative.md` §3 (no duplicated beats here).

---

## 9. Data schema and validation

Each JSON chunk file has the shape:

```json
{
  "schemaVersion": 1,
  "game": "counterweight-escape",
  "chunk": "rooms_ch1_ch2",
  "engineRules": "cw_v1",
  "rooms": [
    {
      "id": "LVL-01-01", "chapter": "CHP-01", "order": 1, "title": "First Haul",
      "tier": "Tutorial", "type": "Tutorial", "targetIntensity": 2, "firstTryTargetPct": 96, "expectedTimeSec": 45,
      "storyBeat": "STB-003", "music": "MUS-003", "tutorial": ["TUT-001"],
      "kip": [2, 1], "exit": [17, 11], "landmark": "WR-001",
      "hubs": [{"id": "H1", "cell": [5, 6], "baskets": 1, "pulleys": 0, "ports": 1}],
      "weights": [{"id": "W1", "mass": 3}], "pulleys": [],
      "structures": [{"id": "S1", "name": "Service Lift", "kind": "lift", "demand": 3, "required": true, "cell": [17, 10], "upCells": 2}],
      "initialRig": {"weightsAt": {}, "pulleysAt": {}, "structureHub": {}, "links": []},
      "intended": {"actions": [["place_weight", "W1", "H1", 0], ["attach_structure", "S1", "H1"]], "rig": {"weightsAt": {"H1": ["W1"]}, "pulleysAt": {"H1": []}, "structureHub": {"S1": "H1"}, "links": []}, "editCount": 2, "evaluation": {"states": {"S1": true}, "downedRequired": [], "hubs": {}}, "verifiedWith": "cw_core BFS (design-time)"},
      "hints": {"tier1": "…", "tier2": "…", "tier3": ["…", "…"]}
    }
  ]
}
```

- `weightsAt` maps hub ID → slot array of weight IDs or `null` (length = baskets); `pulleysAt` → slot array of booleans (length = pulley slots); `structureHub` maps every non-locked structure ID → hub ID or `null`; locked structures keep their `lockedHub`; `links` is a list of `[fromHub, toHub]` pairs with max one Out and one In per hub and no cycles.
- `initialRig` uses the same rig object; missing keys are treated as empty. `intended.actions` use the edit ops: `place_weight(W,hub,slot)`, `remove_weight(W)`, `move_weight(W,hub,slot)`, `place_pulley(hub,slot)`, `remove_pulley(hub,slot)`, `move_pulley(fromHub,fromSlot,toHub,toSlot)`, `attach_structure(S,hub)`, `detach_structure(S)`, `set_link(fromHub,toHub)`, `remove_link(fromHub)`.
- **Design-time validation performed (2026-12-23, `cw_core.py` + `rooms_cw.py`):** all 24 rooms load; all `initialRig` references are valid; every room's BFS from `initialRig` finds a complete rig with the exact action list in `intended`; every intended rig evaluates COMPLETE with all required structures UP and no invalid links; total BFS evaluations 14,102 across 24 rooms (max 10,770 for `LVL-04-06`), total run time 0.3 s. These are rule checks on the design model, not Unity runtime or player tests.

---

## 10. Acceptance checklist (Level and Content Design module)

- [x] 24 rooms across 4 chapters, 6 per chapter, IDs `LVL-01-01..LVL-04-06`; chapter names match the brief exactly.
- [x] 9 full sample rooms (map + components + solution + hints) and 15 compact rooms (complete specs + verified solution + hints); two JSON data files with schema and all room specs.
- [x] Every room has a machine-verified intended rig and action list via BFS (0 unsolved); every rule needed to replay it is specified in `mechanics.md`.
- [x] Every room has 3-tier hints (T1/T2 authored; T3 generated from solver) and tutorial placement covering the first 10 rooms (15 TUT prompts).
- [x] Difficulty curve, relief rooms, mechanic introduction order and world-awake landmark per room (`WR-001..024`) defined.
- [x] Final room and Final Choice content specified with two equal, untimed, deferrable, hopeful endings; no biased framing; both epilogues complete.
- [x] Player-facing targets (first-try %, times, intensity) labeled `ASM`; no claim of playtest evidence; Gate 4 `HOLD — awaiting prototype test results` (`OQ-013`).
- [x] No fail state, no timers, no lives, no paid advantage, no random outcomes; all consequence feedback is informational and gentle.

**Compliance note:** This file owns room content, solutions, hints and Final Choice content. Core evaluator rules belong to `mechanics.md`; world/story beats to `narrative.md`; reward tiers to `reward-map.md`; UI for choosing rooms/epilogues to `screens-and-ui.md`.
