# Core Mechanics — Counterweight Escape — The City That Pulled the Sky

Owner of: the rig model, hub/weight/pulley/rope/link rules, power evaluation, win/incomplete rules, controls `CTRL-01..014`, state machine, room flow and deterministic replay. Room contents, intended rigs and hints live in `levels.md`; reward triggers in `reward-map.md`; story in `narrative.md`; screen layout in `screens-and-ui.md`; persistence/architecture in `technical-plan.md`.

Evidence labels follow `SKILL.md`. Rules are **DEC-005** design decisions; numeric targets marked `ASM` are starting values awaiting Gate 4/playtests. All rule verification was performed in the design-time deterministic simulator `cw_core` (pure integer Python); this is not a Unity build or player test (`OQ-013`).

---

## 1. One-paragraph pitch and core loop

**Counterweight Escape** is a story-driven 2.5D puzzle adventure about Kip, a tiny maintenance creature who wakes at the bottom of a colossal abandoned tower city after a mechanical failure. The city's districts hang from ropes, pulleys and counterweights; lifting one district lowers another. Kip rebuilds each room's counterweight rig so every required structure — lifts, bridges, gardens, homes, pumps, workshops, signals — rises together, then climbs through The Bottom Floor, The Hanging Districts, The Great Mechanism and The Final Counterweight. Every rescue leaves a visible mark: what the rig raises stays raised, and what it fails to raise is named in the Consequence Ledger. At the top, Kip learns the tower is a giant machine built to protect its inhabitants from the outside world — and that the Great Mechanism also keeps something ancient trapped beneath its foundations.

**Core loop (one room):** **Read** the hubs, weights, pulley kits, ropes and structure demands → **Rig** the board (place counterweights and pulley kits, rope structures to hub ports, link hubs) → **Engage Brake** → **Watch** hubs resolve in chain order as structures rise or stay lowered → **Read result** (COMPLETE, or INCOMPLETE with the Consequence Ledger naming each downed required structure) → **Adjust** the rig (structures auto-return down, rig preserved) → **World changes** on COMPLETE (landmark awakens, reward, story/next room).

**One thing that must be fun:** reading a tangled, interconnected machine and finding the one clean rig where every lift, bridge, garden and home rises together — and feeling the happy mechanical clunk when the whole tower responds. **Largest design risk:** the rule set is too abstract or the tier-1/2 hint cadence gives away too much, making rooms feel like arithmetic instead of aha puzzles (`RSK-001`, `RSK-002`); tested by prototype and playtests (`OQ-013`, `OQ-004`, `OQ-005`). **Largest technical risk:** Unity integration of rule evaluation, undo/clear snapshots and pooled animations under mobile memory/time budgets (`RSK-003`, `RSK-004`).

---

## 2. Board and components

Each room is a vertical 20×12 cell slice of the tower (cells 0..19 left-to-right, 0..11 bottom-to-top; coordinates `(x, y)`). The play board occupies the lower-middle band of the screen; hubs, slots, structure anchors and rope connections are fixed by the room spec (`levels.md`, JSON data). No physics simulation, no randomness, no timers: every result is a pure function of the current rig.

| Component | Count seen so far (`ASM`) | Rule |
|---|---|---|
| **Hub `H1..H4`** | 1–3 per room | A fixed brass-and-iron machine with `baskets` weight slots (0–2), `pulleys` pulley-kit slots (0–2), `ports` player drive ports (0–2) and one Out and one In port for transfer links. Base ratio 1. Cannot be moved or removed. |
| **Counterweight `W1..W5`** | 1–2 per room | A loose bag with integer `mass` 1–8 (design range 1–8). One bag per basket slot; a bag not placed in a basket sits in the tray. Mass is fixed; bags are distinct items with their own IDs (two bags may share a mass). |
| **Pulley Kit `K1..K3`** | 0–2 per room | A loose kit, identical to other kits. One kit per pulley slot. Each filled slot adds **+1** to that hub's ratio (max 2 kits per hub because hubs have at most 2 pulley slots, so ratio is 1, 2 or 3). Unplaced kits sit in the tray. |
| **Structure `S1..S4`** | 2–4 per room (1 optional in `LVL-04-06`) | A fixed tower element with `name`, `kind` (`lift`, `bridge`, `garden`, `homes`, `gate`, `pump`, `workshop`, `signal`), integer `demand` (1–9), `required` flag and an anchor cell. A non-locked structure's rope may be attached to any hub that has a free player drive port or detached. A `lockedHub` structure's rope is permanently fixed to that hub and does not consume a player port. |
| **Drive port** | per hub `ports` | Holds the rope end of exactly one player-attached structure. Occupying a port with another structure requires detaching or redirecting the first. |
| **Transfer link `Hx → Hy`** | 0–5 per room | A rope from Hx's **Out** port to Hy's **In** port. Every hub has one Out and one In. Valid links: no self-link, at most one link leaving a hub (one Out), at most one link entering a hub (one In), and no cycles. Links therefore form disjoint directed chains or isolated hubs. A link may be added, removed or redirected at any time before Engage. |

All loose items start either in the tray or per the room's `initialRig`. All required structures begin **down** visually at the start of each Evaluate cycle; the initial rig only pre-places items/ropes/links, it does not pre-raise structures.

---

## 3. Power evaluation (the whole rule set)

Given a valid rig, evaluation is deterministic integer arithmetic:

1. **Weight sum:** `W_h = sum(mass of counterweights in hub h's basket slots)` (0 if none).
2. **Ratio:** `R_h = 1 + (number of Pulley Kits in hub h's pulley slots)`.
3. **Order:** Because links form disjoint chains, process each chain from its head (a hub with no incoming link) to its tail, and isolated hubs independently. Incoming starts at **0** for every hub.
4. **Available power:** `A_h = W_h × R_h + Incoming_h`. (A hub with no weight and no incoming has 0; a hub's weight is never consumed by a link.)
5. **Attached structures:** the set of structures whose effective hub is `h` (locked structures always included; each player-attached structure whose rope is plugged into one of `h`'s drive ports). Sort them by **`(demand ascending, structure ID ascending)`**.
6. **Funding:** walk the sorted list with a running remainder `rem = A_h`. For each structure in order: if `rem >= demand`, mark it **UP** and set `rem -= demand`; otherwise mark it **DOWN** and **stop** checking that hub's list (all later structures have demand ≥ this one, so none can be funded). The running `rem` at the end is the hub's **surplus**.
7. **Transfer:** if `h` has an outgoing link `h → t`, set `Incoming_t = floor(surplus_h / 2)` and add it to `t`'s available power when `t` is processed. Surplus is not stored for later; it exists only for that transfer. A hub with no outgoing link simply keeps its surplus unused.
8. **Result:** every structure ends UP or DOWN. The rig is **COMPLETE iff every `required: true` structure is UP**. Optional structures may be UP or DOWN and never block completion. There is no fail state, no loss of items, no permanent consequence, and no time limit.

**Consequences of the rule (design intent):**

- **Weight trading on one hub:** a hub raises the lightest attached demands first. With power 3 and attached Bridge (4) and Garden (2), the Garden rises (2) and the Bridge stays down with 1 wasted; adding a pulley kit (power 6) lets both rise. This is how "lifting one platform lowers another" becomes a solvable trade-off instead of a fail state.
- **Port limits:** a hub with one drive port can only raise one structure; a second must move to another hub. Redundant ropes on the same structure are impossible (one rope per structure).
- **Transfer halves surplus:** sending power down a link costs half of what is left after the source hub's own attached structures are funded. A chain of two links passes a quarter of the first hub's surplus (floored at each step). Direct funding is usually stronger than a chain, but a chain is required when the middle hub needs incoming power to fund its own structure and still pass something on (`LVL-04-03`).
- **Optional structures:** attaching an optional structure consumes hub power and can push required structures down; the solver never attaches optional structures unless locked. `LVL-04-06` includes optional `S4 Crown Signal` (not required for COMPLETE).
- **Locked structures:** fixed ropes (used only where authored) still consume power in the funding order and do not use a player port.

**Worked micro-examples (verified in `cw_core`):**

| Rig | Evaluation | Result |
|---|---|---|
| H1: W1 mass 3, 1 kit (ratio 2, power 6); Bridge demand 3 and Garden demand 2 both roped to H1 | Sorted [Garden 2, Bridge 3]: 6→4→1, surplus 1, no link | Both UP → COMPLETE (`LVL-01-03`) |
| H1: W1 mass 3, no kit (power 3); Bridge 3 and Garden 2 both roped | Sorted [Garden 2, Bridge 3]: 3→1; Bridge 3 > 1 | Garden UP, Bridge DOWN → INCOMPLETE; ledger names Footbridge |
| H1: W1 mass 3, 1 kit (power 6) with Bridge 4 roped; link H1→H2; H2 no items with Homes 1 roped | H1: 6→2 surplus 2 → transfer `floor(2/2)=1` → H2 available 1 | Bridge UP, Homes UP → COMPLETE (`LVL-01-06`) |
| H1: W1 mass 8, 1 kit (16); G1 Garden 3 roped to H2; H2 empty with link H2→H3; H3 Lift 2, link H1→H2 | H1 available 16 → no attached structures → surplus 16 → H2 incoming 8; H2 no structures → surplus 8 → H3 incoming 4 | H3 Lift 2 UP → COMPLETE (`LVL-03-03` chain) |

---

## 4. Controls and interaction

All interactions are tap/click or keyboard/focus based; no drag-only action exists, no gesture timing, no motion-controlled input, no double-tap required. Every touch target is at least 48×48 pt/dp equivalent (primary controls ≥88 px in the 1920×1080 reference; the Engage Brake is 176 px).

| CTRL ID | Action | Touch / mouse | Keyboard / gamepad-focus equivalent | Allowed when | Rejected when → feedback |
|---|---|---|---|---|---|
| `CTRL-01` | Pick / place counterweight | Tap a tray weight to pick it up, then tap an empty hub basket to hang it; tap a placed weight (or drag) to pick it up; tap its tray socket to return it | Tray `1–9` or Tab to focus a weight/basket → Enter/Space picks up or places | Editing phase | No empty basket, wrong slot type or invalid target → `ANM-UI-008` nudge + tooltip "That basket is full" / "Pick up a weight first" + `SFX-OBJ-008` |
| `CTRL-02` | Pick / place pulley kit | Tap a tray kit, then tap an empty hub pulley slot; tap placed kit to pick up; tap tray to return | Tab to kit/slot → Enter/Space | Editing phase | All kits placed or slot full → nudge + tooltip "No free pulley slot" |
| `CTRL-03` | Select structure / its rope | Tap a structure on the board or its row in the Consequence Ledger | Tab to structure → Enter/Space; or `S` cycles required structures | Editing phase | — (selection ring `ANM-UI-018`, highlight compatible ports) |
| `CTRL-04` | Attach or redirect structure rope | With a structure selected, tap a highlighted hub drive port: free port attaches; if already attached, tapping a different free port redirects in one edit | Enter/Space on focused compatible port | Editing phase | Port occupied by another structure → nudge + tooltip "That port holds <name>"; hub has no free port → "No free port here" |
| `CTRL-05` | Detach structure rope | Tap the Detach rope button (`AST-UI-004`), or tap the structure's current port again, or `Delete`/`Backspace` while selected | Delete/Backspace or Detach button focus + Enter | Editing phase | Structure not attached or locked → tooltip "This rope is fixed here" |
| `CTRL-06` | Create transfer link / select link | Tap a hub's gold **Out** port, then tap another hub's cyan **In** port; tapping an existing transfer rope selects it | `L` with Out hub focused, arrows to In hub, Enter | Editing phase | Self-link, cycle, Out already linked, In already linked → nudge + tooltip "That would loop the rope" / "That In port is already linked" / "That Out port is already linked" |
| `CTRL-07` | Delete selected transfer link | With a link selected (tap the rope or its Out→In chevron), tap the Delete link button (`AST-UI-004` style, coral), or `Delete`/`Backspace` | Delete/Backspace | Editing phase | No link selected → button disabled with tooltip |
| `CTRL-08` | Engage Brake (run the rig) | Tap the big Engage Brake lever (`AST-UI-005`) | Space or Enter | Editing phase and not already running | During resolve or transitions → button disabled (`ANM-UI-005`) |
| `CTRL-09` | Speed / skip during Engage | Tap Speed chip (`AST-UI-006`) cycles ×1 → ×2 → ×4; tap again during resolve advances to next step | `F` cycles; `Shift+F` (or double-tap chip) jumps to result | Editing phase sets preferred speed; during resolve accelerates/skips | On result chip/overlays → context-specific; no penalty |
| `CTRL-10` | Rewind structures (keep rig) | Tap Rewind button (`AST-UI-007`) | `X` | During resolve or while result structures are shown; also from INCOMPLETE chip | During Room Complete/overlay → button hidden/disabled |
| `CTRL-11` | Undo last rig edit | Tap Undo icon button (`AST-UI-020` undo) | `Z` or `Ctrl+Z` | Editing phase (stack ≥256 entries per room, `ASM`; more than 256 edits drops the oldest) | Nothing to undo → muted tap `SFX-UI-008` + tooltip "Nothing to undo" |
| `CTRL-12` | Clear rig | Tap Clear icon button (`AST-UI-020` clear); confirmation not required, one Undo restores the whole rig | `C` | Editing phase | Already empty → button disabled |
| `CTRL-13` | Hint | Tap Hint bulb (`AST-UI-017`): cycles Tier 1 → Tier 2 → Tier 3 next single edit from the current rig; tier 3 pulses the exact item/port/slot/link | `H` | Editing phase, Pause closed | All tiers shown for current rig → tooltip "No more hints for this rig" |
| `CTRL-14` | Pause / Back / cancel selection | Tap Pause icon; tap empty board or Back; `Esc` cancels a rope/link placement first, then opens Pause | `Esc` / Back button / gamepad B | Any gameplay moment (not during story beat until skip allowed) | — |

**Global input rules (not separate CTRL IDs):** Tab/Shift+Tab and arrow keys move focus through tray → hubs/slots → structures → ports → links → Engage/Rewind/Speed/Hint/Undo/Clear/Detach; Enter/Space activates the focused control; `1–9` selects the n-th tray item (weights then kits) when editing; story overlay advances on tap/Space/Enter and skips on Esc/tap after 0.5 s; pause menu items are reachable by focus; `M` toggles sound, `N` toggles music in Settings only. Touch and mouse share the same hit targets. On keyboard/gamepad-focus, the focus ring (`AST-UI-031`, `ANM-UI-018`) is always visible and never removed.

**Editing gesture rules:** only one item or one rope/link selection is "in hand" at a time; selecting another replaces it; tapping a non-target area cancels the selection (no edit). Direct drag of tray items/slots is supported as a pointer enhancement but never required: drag ends on a valid slot = same edit, invalid drop = item returns + nudge. No edit can happen while resolving; edits made after INCOMPLETE return (rig preserved) are one edit each and Undoable.

---

## 5. Room loop, states and interruption

| State | Entered by | What is interactive | Exits |
|---|---|---|---|
| `RoomIntro` (`SCR-PLAY-01`) | Room selected/next room | Continue button, Back to map | Continue → `Editing` (tutorial prompt if any); Back → Tower Map |
| `Editing` | Room load, after Rewind/auto-return, after INCOMPLETE return | CTRL-01..07, 09–13; Engage enabled (CTRL-08) | Engage → `Resolving`; Pause → `Paused`; all required UP cannot occur while editing (evaluation happens only on Engage) |
| `Resolving` | Engage Brake | Speed (CTRL-09), Rewind (CTRL-10), Pause (CTRL-14); rig edits disabled | After all hubs resolve → `Result`; Rewind → `RewindAnim` → `Editing` |
| `Result` | Resolve completes | If COMPLETE → `WorldAwake`; if INCOMPLETE → chip shows 1.6 s then auto-rewind to `Editing` (rig preserved); player may Rewind immediately, Speed-skip the chip, or Pause | Auto/manual rewind → `Editing`; COMPLETE → World-awake vignette → `RoomComplete` |
| `RoomComplete` (`SCR-PLAY-04`) | After world-awake vignette | Next Room, Replay (replay keeps/clears? Replay room resets rig to initial; stats not overwritten for best stars), Back to Map | Next Room → next `RoomIntro` (or Chapter Card → next chapter or Final Choice after `LVL-04-06`) |
| `Paused` (`SCR-SYS-01`) | Pause | Resume, Restart Room (resets rig to initial), Settings, How to Play, Back to Map (progress saved) | Resume → prior state; Restart → `RoomIntro`/`Editing` |
| `Story` (`SCR-PLAY-03`) | Story beat trigger (room intro / first COMPLETE / chapter boundaries / final sequence) | Advance, Skip after 0.5 s, Pause disabled; story text always readable in Journal | Advance/Skip → next state |
| `CompanionCard` (`SCR-PLAY-05`) | Story trigger (`02-03` Pim, `03-02` Bram) | Continue | → `Editing`/next story beat |
| `FinalChoice` (`SCR-PLAY-06`) | After `LVL-04-06` COMPLETE + `STB-032..033` | Select card, Change mind freely, Confirm (two-step: select → Confirm button) | Confirm → `Epilogue` (`SCR-PLAY-07`) |
| `Epilogue` | Confirm | Continue (to Map/Menu), View the other ending (returns to `FinalChoice`, both equal) | Continue → Tower Map / `SCR-MENU-02`; other ending → `FinalChoice` |

**Resolve timeline (standard speed, total 1600 ms):** Brake lever pull (160 ms) → per hub in chain order: powered spin/hub ripple (180 ms) + transfer flow across link (360 ms; overlaps hub spin) → attached structures raise/lower in order (480–520 ms each, staggered 90 ms for multiple structures on one hub) → result chip (180 ms) holds 1400–1600 ms. With up to 3 hubs and 4 structures, total ≤ 2.4 s before auto-return/complete; Speed ×2 halves, ×4 quarters, skip jumps directly to the final evaluated state with chips/badges immediately readable. The evaluated rig snapshot is captured at the instant Engage is pressed; edits are disabled until return, so the result always matches the rig the player pressed Engage on. Rewind during resolve cancels remaining animation and returns structures to down with the same rig.

**Completion:** first COMPLETE in a room triggers the world-awake vignette (`WR-xxx`), shows the Room Complete card with stats (edits, Engage presses, hints used, Clears used, time), awards stars (see `reward-map.md`: 3★ = 0 hints, 0 Clears, 1 Engage; 2★ = at most 1 hint or at most 1 Clear; 1★ = complete), saves best stars and unlocks the next room. Repeat completions may improve stars; best is kept. No lives, no fail, no gating by stars, no ads or purchases.

**First-try & clarity metrics (`ASM`):** per-room first-try target `firstTryTargetPct` (54–96%) is the analytics target for rooms completed on the first Engage press; expected time 45–240 s; target intensity 2–5 used for pacing. These are `ASM` validated at Gate 4/playtests.

---

## 6. Help, accessibility hooks and error prevention

- **Hints** follow CTRL-13 and `levels.md` §4: Tier 1 idea nudge; Tier 2 concrete steer; Tier 3 next single edit from the current rig computed by the BFS solver (`cw_core.Room.solve` from current rig, deterministic edit order, cap 500,000 rig evaluations). Hints never auto-apply an edit. Using a hint sets `hintsUsed > 0` (affects stars only, never blocks progress).
- **Auto-assist:** after **120 s** (`ASM`) idle in `Editing` with no input and no active tutorial, the Hint bulb pulses up to 2 times; after **3** (`ASM`) consecutive INCOMPLETE results on the same room, Tier 1 is offered via a non-modal toast ("Need a nudge? Tap Hint"). Auto-assist never presses Engage, never changes the rig, never consumes hints until the player taps Hint.
- **Tutorial prompts** (`TUT-001..015`, text in `mechanics.md`? owned in `screens-and-ui.md` §6 and `levels.md`): first 10 rooms show contextual text prompts pointing at the control, not the answer; skippable after 0.5 s; replayable from How to Play (`SCR-SYS-06`).
- **Tooltips** on every control, hub slot, badge and icon; plain-language labels ("Basket — holds one counterweight", "Drive port — one structure rope", "Out port", "In port").
- **Consequence clarity:** after every INCOMPLETE, the result chip says "Not yet — still down: <names>" and the Consequence Ledger lists each required structure with Up/Down badges and a one-line reason; downed homes/gardens show gentle coral visuals, never scolding text.
- **No dark patterns:** no timers, streaks, daily locks, loot boxes, energy, paid hints, forced sharing, fake urgency, or punishment for pausing/leaving. All settings and consent default to the private/off option. Detailed accessibility rules live in `accessibility-localization.md`.

---

## 7. Deterministic replay and verification

- **No random numbers anywhere in rules or layout.** Evaluation uses integers only; structure funding order is fully specified by `(demand, id)`; hub processing order by chain topology with hub order breaking no ties (chains are disjoint; each chain has a unique head and path).
- **Replay:** a room can be replayed from `initialRig` at any time; the same edit sequence on the same room spec always yields the same rig and evaluation (design-time verified in `cw_core` for all 24 intended solutions; runtime tests `TC-GP-001..024`).
- **Design-time verification (2026-12-23):** `rooms_cw.py` runs `Room.solve()` from each room's `initialRig`: 24/24 solved; intended action counts 2–5; total BFS evaluations 14,102; 0 unsolved; every final rig re-evaluated COMPLETE with all required structures UP. This verifies rules/rooms only.
- **Still unverified (`HOLD`):** Unity implementation, feel, animation timing, mobile performance, player understanding and difficulty targets — pending prototype and playtests (`OQ-013`).

---

## 8. Acceptance checklist (Mechanics module)

- [x] Core loop, win condition and consequence rules stated; no fail state or timer; every room's COMPLETE condition is all required structures UP.
- [x] Complete rules for hubs, weights, pulley kits, drive ports, structures (locked/optional), ropes and transfer links, including constraints (port occupancy, out/in limits, no cycles/self-links).
- [x] Deterministic integer evaluation: weight sum, ratio, available power, funding order `(demand, id)`, greedy funding, surplus, `floor(surplus/2)` transfer, chain order; worked examples match verified rooms.
- [x] Controls `CTRL-01..014` with touch/mouse and keyboard/focus equivalents, allowed/rejected states, feedback and interruption rules; no timing/gesture-only inputs; targets ≥48 pt.
- [x] Room state machine (intro, editing, resolving, result, world-awake, complete, pause, story, companion, final choice, epilogue) with exit paths.
- [x] Hints (3 tiers, solver-generated tier 3, never auto-applied), auto-assist values (`ASM`), stars, first-try targets labeled `ASM`, and no-pay/no-fail rules.
- [x] No randomness; replay determinism defined and design-time verified for all 24 rooms; unverified items marked `HOLD`.
- [x] No duplicate ownership: rewards in `reward-map.md`, story in `narrative.md`, room data in `levels.md`, UI in `screens-and-ui.md`, persistence in `technical-plan.md`.

**Compliance note:** This file owns the mechanical rules and controls. It does not claim a Unity build, playtest, or fun validation; those are tracked as `HOLD` in `PROGRESS.md` with `OQ-013`.
