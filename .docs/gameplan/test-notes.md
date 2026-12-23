# Test Notes and Playtesting — Counterweight Escape — The City That Pulled the Sky

Owner of: test strategy, Gate 1–6 records, Gate 4 prototype scope and protocol (§3), Round 1/2 playtest plans (§4), `TEMP-ASSET-001..020` list (§5), the full test-case register `TC-*` (118 cases, §6), coverage summary (§7) and release-verification status (§8). Requirements live in `registers/requirements.md`; traceability in `registers/traceability.csv`; bugs/risks in `registers/risk-register.md`.

**Honest status (2026-12-23):** The package is a design-and-build plan. **No Unity build, prototype, playtest or device test has been run.** The only executed checks are design-time: `cw_core` integer simulator and BFS solver verified all 24 room intended rigs/actions, room JSON schema/data checks, story/tutorial string-length checks, asset-manifest/prompt coverage checks and package validation (0 issues). Gate 1 PASS, Gate 2 PASS, Gate 3 PASS (design), Gate 5 PASS (design); **Gate 4 `HOLD — awaiting prototype test results` (`OQ-013`)**; **Gate 6 `HOLD — verification pending`**; **build start `HOLD — awaiting user acceptance and explicit go-ahead for M0`** (one-go defaults remain open, `DEC-021`). Never treat design-time checks as player, build or release evidence.

---

## 1. Test strategy and status legend

| Layer | When | What | Evidence |
|---|---|---|---|
| Design-time data/rule verification | 2026-12-23 (done) | `cw_core.py` evaluator + `rooms_cw.py`: all 24 rooms BFS-solved from `initialRig` (cap 500,000; total 14,102 rigs evaluated; max 10,770 on LVL-04-06; 0 unsolved), intended rigs re-evaluated COMPLETE; room JSON generated and re-parsed; story/TUT length checks; asset/prompt coverage 387 prompts, 0 missing/0 failures; package validator 0 issues. | `cw_core` output + validator logs (design host `C:\Work\counterweight-escape-tools`) |
| EditMode tests (Unity) | M0–M1 onward | Domain rules `TC-GP-*`, data `TC-DAT-*`, save schema, solver next-edit tables | Test runner logs in CI |
| PlayMode / flow tests | M1–M2 onward | Screen flow, input, tutorials, save, progression, audio, animation, accessibility, analytics | Editor/device recordings and reports |
| Manual device passes | M2–M4 | Layout 150 %, High Contrast, colour-blind simulations, sound-off run, keyboard-only run, TalkBack/VoiceOver, flash frame review, soak/performance | Device matrix checklists with screenshots/captures |
| Moderated playtests | M1 (Gate 4), M3 (Round 2) + Round 1 | Comprehension, fairness, enjoyment, Thank-You test, Final Choice neutrality | Session notes/recordings with consent (no PII in shared docs) |

**Status legend for TC rows:** `Design — HOLD (no build)` until implemented/run; `Design-time PASS (cw_core/script 2026-12-23); runtime HOLD` for rows whose design-time check was actually executed. `PASS` is used only when a test has been run with stored evidence. No row in this document claims a device/player PASS yet.

**Counts:** 118 test cases — GP 24, DAT 6, UI 14, INP 5, TUT 4, SAV 6, PRG 4, AUD 12, ANI 8, A11Y 15, LOC 7, ANL 6, BLD 3, PL 4; **45 P0**, 73 P1. Every requirement `REQ-001..032` is referenced by at least one test case.

---

## 2. Gate records

| Gate | Status | Evidence / criteria summary | Open items |
|---|---|---|---|
| Gate 1 — Understand | **PASS (design)** | `profile.md` complete: profile, separate classification axes, falsifiable Experience Hypothesis, Player Needs Profile, risks, smallest prototype; `module-activation.md` 18 ACTIVE / 5 N/A / 0 BLOCKED; output root recorded. | `ASM-001..018` / `OQ-001..012` open defaults; user confirmation not claimed. |
| Gate 2 — Reuse audit | **PASS (design)** | Org repo list inspected 2026-12-23 (79 repos before creation; no runtime assets matching this game); 11 org repo trees inspected; `reuse-register.csv` 22 rows (17 NEW / 2 REUSE / 1 CONFIGURE / 2 COMPOSE) with evidence and limitations. | Font files/`LIC-001/002` to download & verify at M0; pipeline profiles configured at M0/M4. |
| Gate 3 — Design | **PASS (design)** | 18 active modules delivered: profile, activation, reuse, mechanics, reward-map, ethics-audit, narrative, levels (+2 JSON chunks), screens-and-ui, art-assets, animation-audio, analytics-privacy, technical-plan, accessibility-localization, test-notes, release-legal, asset-engine, registers; acceptance checklists ticked; 24/24 rooms machine-verified; 387 prompts 0 failures; ethics 36 rows PASS at design, 0 FIX; validator 0 issues. | Build/playtest legal evidence `HOLD`; OQ-013 prototype. |
| Gate 4 — Prototype result | **HOLD — awaiting prototype test results** (`OQ-013`) | Protocol and 4-room scope defined (§3). No prototype build or player session has occurred. | Run prototype at M1; record real outcome PASS / REVISE / CANCEL; if REVISE, log design fix DEC and retest. |
| Gate 5 — Production plan and traceability | **PASS (design)** | `technical-plan.md` M0–M5, budgets, CI, device matrix; `release-legal.md` production plan/90-day; `registers/traceability.csv` 172 rows linking REQ → design/system → component/asset/data → test; all STB/TUT/SCR/ANL/A11Y IDs resolve. | Physical production and playtest dates depend on team/preset confirmation (`OQ-003`). |
| Gate 6 — Release readiness | **HOLD — verification pending** | Design package complete and internally validated; release criteria/checklist defined in §8 and `release-legal.md` §7. No build, device test, store submission, legal/trademark clearance, final audio mix, flash review or playtest evidence exists. | Complete §8 checklist at M4–M5; re-audit ethics on first playable build; publish privacy policy; confirm age rating/trademark. |
| Build start (M0) | **HOLD — awaiting user acceptance and explicit go-ahead** | `DEC-021` records one-go instruction as permission to complete design, not sign-off to start build; `ASM`/`OQ` remain Open defaults. | User confirms preset/platform/business model/scope (`OQ-001..003`) and gives M0 go-ahead. |

---

## 3. Gate 4 prototype — scope, protocol and measures

**Purpose:** test the one thing that must be fun (the "aha + clunk" of rigging a small machine so every required structure rises) and the top two risks (`RSK-001` rule opacity/arithmetic feel, `RSK-002` hint/difficulty balance) with the smallest honest build.

**Prototype scope (M1, 4 rooms, placeholder art `TEMP-ASSET-001..020`):**

| Order | Room | What it tests | Edits (solver-verified) | Key risk question |
|---|---|---|---|---|
| 1 | `LVL-01-01 First Haul` | Basic loop: place a weight, rope the Lift, Engage; step track; result chip | 2 | Does the player understand the goal and that their placement/rope made the Lift rise, unaided? |
| 2 | `LVL-01-03 Bridge and Breakfast` | Shared hub power, lightest-first funding, Pulley Kit, consequence ledger; has a built-in first-Engage trap (Garden rises, Bridge stays down without the pulley kit) | 3 | Does the player notice the Garden rose while the Bridge stayed down, explain why, and fix it with the pulley kit? |
| 3 | `LVL-01-04 The Transfer Line` | Transfer link Out→In, spare power halved, hub with no drive ports | 2 | Is the gold Out → cyan In rope link understandable and satisfying? |
| 4 | `LVL-02-03 The Flooded Row` | Two hubs, doubled pull, homes at stake; reinforces consequence ("Flooded Homes") | 3 | Does "homes are lowered" feel like care rather than punishment, and does the player want to fix it? |

Prototype must include: real `RigEngine` evaluation (ported or a thin test harness), `RigBoardView` with hubs/slots/weights/pulleys/ropes/links, tray, Consequence Ledger, Engage/Rewind/Speed, Undo/Clear, 3-tier hints (Tier 3 from solver), `TUT-001..007/011`, result chip, a simple world-awake swap and Room Complete card. Audio optional (can use temporary synthesized cues); placeholders labelled in-app as prototype visuals; no analytics required (observation sheet only; any recording requires separate consent).

**Participants:** 5 target players (`ASM`): ages 13+, enjoy puzzle games or cosy story games, mix of 1–2 puzzle veterans and 3–4 casual players; not the developers; diverse device experience. Recruit with a short plain-language screener; if any participant is under 18, obtain guardian consent; no personal data stored in the repo.

**Session protocol (45 min per participant, moderated in person or screen-share):**
1. Welcome (3 min): "We're testing the game, not you; there are no wrong answers; think aloud; you may stop anytime." Recording consent separate; consent for notes only by default.
2. Warm-up (2 min): ask about favourite puzzle/story games; no rule explanation given by moderator.
3. Play rooms 1→4 in order (25–30 min): moderator reads only the standard prompt when the player is stuck ≥3 min or asks directly ("What do you notice on the screen?" / "What do you think will happen if you press Engage?" — never names the solution). Record start/end times, Engages, hints used, retries, invalid edits, quotes.
4. Post-room micro-questions after room 2 and room 4 (2 min each): "What just happened?", "Why did the Garden rise while the Bridge stayed down?", "What did the pulley kit do?", "How did the power get to the second hub?" (room 4), "How did that feel?" (1–5 enjoyment, 1–5 fairness, 1–5 "I want to play the next room").
5. Wrap (5 min): 3 things you liked, 3 things that confused you, Thank-You question: "Would you be glad tomorrow that you played this?", and "Would you play another room like this?"

**Measures and pass thresholds (aligned with `profile.md` Experience Hypothesis; `ASM`):**

| Measure | Instrument | Threshold to PASS |
|---|---|---|
| Goal + first action understanding in prototype rooms 1–2 | Observation: completes room 1 and room 2 without moderator help or spoken solution hints; can state the goal in own words | ≥ 4 of 5 participants unaided on both rooms |
| Causal explanation + consequence understanding | After room 2: explains without prompting that Garden rose because it was lighter/cheaper first and Bridge stayed down (or why the pulley fixed it) AND that the rig caused it; after room 2 or 4 states the consequence for the homes/garden | ≥ 4 of 5 explain why one structure stayed down and how their rig changed the outcome |
| Want to play the next room | Post-room 4 question rating ≥ 4/5 | ≥ 4 of 5 participants |
| Enjoyment | Median room-session rating (1–5) across rooms 1–4 | Median ≥ 4.0 |
| Perceived fairness | Median rating (1–5) | Median ≥ 4.0 |
| Stability | Crashes / P0 blockers / soft-locks in all sessions | 0 crashes, 0 P0 blockers, 0 soft-locks |
| Clarity signals (diagnostic) | Hint use, invalid edits, auto-assist, quotes | Recorded for design decisions; no hard gate except reported in Gate 4 result |

**Decision rules:** `PASS` if all threshold rows meet (with zero crashes/P0); `REVISE` if any threshold fails, with recorded fixes (hint copy, Ledger/visual affordance, tutorial timing, rule clarity) and a retest of ≥3 participants; `CANCEL` only if the core loop cannot meet thresholds after two revisions or participants find it unfun/unfair structurally. The result is recorded in the Gate 4 record below with real counts, not invented.

**Gate 4 result record (to complete after sessions):**

| Date | Build/commit | Participants | Unaided rooms 1–2 | Causal explanation | Want next room | Median enjoyment | Median fairness | Crashes / P0 | Outcome (`PASS`/`REVISE`/`CANCEL`) | Notes / DEC |
|---|---|---|---|---|---|---|---|---|---|---|
| Not yet run | — | 0 | — | — | — | — | — | — | **HOLD — awaiting prototype test results (`OQ-013`)** | Prototype scheduled at M1 |

**Observation sheet fields:** participant code (P1–P5), room, start/end time, engages, hints per tier, invalid edits count/reason, clear/undo/rewind uses, first-try success Y/N, time stuck >60 s, verbatim quotes (understanding/confusion/affect), moderator help Y/N (must be N for unaided counts), post-room ratings.

---

## 4. Playtest rounds 1 and 2 (`TC-PL-002`, `TC-PL-003`)

| Round | When | Participants | Scope | Focus questions | Outputs |
|---|---|---|---|---|---|
| **Round 1 — Comprehension** | M2→M3 | 5–8 target players (same criteria) | Chapter 1 + Chapter 2 slice with real art/audio, tutorials TUT-001..012, Ledger, hints, journal | Is the hub rule (weight × ratio) understood? Is lightest-first/transfer halving clear? Does the Consequence Ledger read as care, not punishment? Are tutorial prompts timed well or skipped? Are hints escalating well? | Issue list with severity; changes logged as DEC; retest focused items |
| **Round 2 — Full game** | M3 | 15–20 target players, mixed experience, 60–90 min sessions (may split chapters across sessions) | All 24 rooms, both companions, 35 beats, Final Choice, both epilogues (via View other ending), settings/accessibility options | First-try rates vs per-room `ASM` targets; room times; hint/clear usage; fairness/enjoyment medians; Final Choice neutrality and absence of pressure; Thank-You test; accessibility options noticed/used | Updated targets via DEC; final balance/hint/copy fixes; Gate 6 evidence list |

**Recording rules:** no PII in shared notes; participants referred to as P1..Pn; recordings stored on the org's access-controlled drive with separate consent; delete on request; no gameplay recording used in store/press without written permission. Playtests are not a substitute for device/accessibility/legal QA. No numeric results exist yet; the tables in this package are blank templates until real sessions occur.

---

## 5. Prototype placeholder assets `TEMP-ASSET-001..020`

Placeholders are generated in-engine (coloured rounded shapes + default labels) for M1 only; every one maps to final IDs, and `TC-BLD-001` blocks any placeholder from a release build. No placeholder has a prompt in `asset-engine.md`.

| TEMP ID | Placeholder | Replaced by final IDs | Owner |
|---|---|---|---|

| `TEMP-ASSET-001` | Kip capsule sprite + selection ring | ANM-CHAR-001..006, AST-OBJ-001 | Art lead |
| `TEMP-ASSET-002` | Pim capsule sprite | ANM-CHAR-007..009, AST-CHAR-002 | Art lead |
| `TEMP-ASSET-003` | Bram block sprite | ANM-CHAR-010..013, AST-CHAR-003 | Art lead |
| `TEMP-ASSET-004` | The Steward marker | ANM-CHAR-014..017, AST-CHAR-004 | Art lead |
| `TEMP-ASSET-005` | Counterweight bag square with numeral label | AST-OBJ-002 | Art lead |
| `TEMP-ASSET-006` | Pulley kit square | AST-OBJ-003 | Art lead |
| `TEMP-ASSET-007` | Hub frame box + state tint | AST-OBJ-004/009 | Art lead |
| `TEMP-ASSET-008` | Socket markers (basket, pulley slot, drive port) | AST-OBJ-005/006/007 | Art lead |
| `TEMP-ASSET-009` | Rope plug + transfer rope lines | AST-OBJ-008/009 | Art lead |
| `TEMP-ASSET-010` | Status badges + hub power dial | AST-OBJ-010/011 | Art lead |
| `TEMP-ASSET-011` | Structure boxes: lift, bridge | AST-OBJ-012/013 | Art lead |
| `TEMP-ASSET-012` | Structure boxes: garden, homes, gate | AST-OBJ-014/015/016 | Art lead |
| `TEMP-ASSET-013` | Structure boxes: pump, workshop, signal | AST-OBJ-017/018/019 | Art lead |
| `TEMP-ASSET-014` | Rig tray + item sockets | AST-UI-023, AST-OBJ-002/003 | UI artist |
| `TEMP-ASSET-015` | Engage Brake lever | AST-UI-005, ANM-OBJ-034 | UI artist |
| `TEMP-ASSET-016` | Detach / Rewind / Speed controls | AST-UI-004, AST-UI-007, AST-UI-006 | UI artist |
| `TEMP-ASSET-017` | Result chip | AST-UI-025 variants | UI artist |
| `TEMP-ASSET-018` | Power step track HUD | AST-UI-024 variants | UI artist |
| `TEMP-ASSET-019` | Story plate + companion card frame | AST-UI-030, AST-UI-014, AST-UI-027 | UI artist |
| `TEMP-ASSET-020` | Chapter emblem + map node pins | AST-UI-018, AST-MAP-006, AST-MAP-009 | Art lead |

**Placeholder rules:** `TEMP-ASSET`s appear only in prototype/dev builds; a build-time audit fails release if any TEMP sprite/material/text is referenced; the asset coverage audit in `asset-engine.md` shows 0 missing prompts and 0 failures.

---

## 6. Test case register (`TC-*`, 118 cases, 45 P0)

| TC ID | Area | Priority | Requirement(s) | Test title | Steps / expected result | Type | Status |
|---|---|---|---|---|---|---|---|
| `TC-GP-001` | GP | P0 | REQ-001, REQ-017 | Evaluator parity with design fixtures | Load generated fixtures (all 24 intended rigs + edge rigs) into C# RigEngine; result equals cw_core.py for complete, states, downedRequired and hub details. | Automated (EditMode) | Design — HOLD (no build) |
| `TC-GP-002` | GP | P0 | REQ-001, REQ-002 | Power = weight x ratio | Empty basket=0; mass 2 with 0/1/2 kits yields ratio 1/2/3 and power 2/4/6; baskets sum before multiply; no floats used. | Automated | Design — HOLD (no build) |
| `TC-GP-003` | GP | P0 | REQ-001, REQ-007 | Lightest-first funding order | Structures sorted by (demand asc, id asc); with power 3 and demands 4+2: Garden(2) up, Bridge(4) down with surplus 1; tie broken by structure ID. | Automated | Design — HOLD (no build) |
| `TC-GP-004` | GP | P0 | REQ-003, REQ-001 | Transfer halving | Outgoing link passes floor(surplus/2): surplus 0/1/2/3/8 -> 0/0/1/1/4; target available includes incoming; source keeps nothing afterwards. | Automated | Design — HOLD (no build) |
| `TC-GP-005` | GP | P0 | REQ-003, REQ-001 | Chain order | Three-hub chain resolves head->middle->tail; incoming only from predecessor; isolated hubs use incoming 0; hub weight is not consumed by sending. | Automated | Design — HOLD (no build) |
| `TC-GP-006` | GP | P0 | REQ-003, REQ-004 | Link validation and reason codes | Self-link, second Out, second In and cycle edits are rejected unchanged with codes self_link/out_linked/in_linked/cycle_link and tooltip copy. | Automated | Design — HOLD (no build) |
| `TC-GP-007` | GP | P1 | REQ-002, REQ-004 | Drive-port rules | Attach to empty port; redirect attached structure to another free port in one edit; port_busy names occupant; no_free_port when full; lockedHub rope fixed (fixed_rope). | Automated | Design — HOLD (no build) |
| `TC-GP-008` | GP | P1 | REQ-002, REQ-004 | Weight and pulley slot rules | One item per slot; occupied slot rejects new item; remove returns item to tray; move requires empty destination; placed pulley lights ratio pip; Clear leaves locked ropes. | Automated | Design — HOLD (no build) |
| `TC-GP-009` | GP | P1 | REQ-005, REQ-006, REQ-007 | Optional structures | Attached optional structure consumes power in (demand,id) order and can push a required structure down; detached optional does not block COMPLETE; LVL-04-06 S4 optional passes tests. | Automated | Design — HOLD (no build) |
| `TC-GP-010` | GP | P0 | REQ-006, REQ-021 | COMPLETE and INCOMPLETE diagnostics | COMPLETE iff all required UP; INCOMPLETE downedRequired lists only required down structures in room order; chip/Ledger names exactly those; optional down never named as required. | Automated + PlayMode | Design — HOLD (no build) |
| `TC-GP-011` | GP | P0 | REQ-005, REQ-017 | Snapshot, lock, speed invariance | Rig snapshot at Engage; edit inputs blocked during resolve; x1/x2/x4 and skip produce identical final states and diagnostics; speed never alters evaluation. | Automated + PlayMode | Design — HOLD (no build) |
| `TC-GP-012` | GP | P1 | REQ-016, REQ-005 | Rewind keeps rig | Rewind during resolve/result cancels remaining animation, returns all structures down in 400 ms, keeps weights/pulleys/ropes/links and selection cleared; editing re-enabled. | PlayMode | Design — HOLD (no build) |
| `TC-GP-013` | GP | P0 | REQ-016, REQ-006 | INCOMPLETE auto-return | Result chip holds 1600 ms then structures return down; rig/nothing lost; player can Rewind immediately; 3 INCOMPLETE attempts still leave rig intact. | PlayMode | Design — HOLD (no build) |
| `TC-GP-014` | GP | P1 | REQ-016, REQ-004 | Undo and Clear | Undo stack >=256 edits restores exact prior rigs; Clear Rig removes all loose items/ropes/links, keeps locked ropes; single Undo restores whole pre-Clear rig. | Automated + PlayMode | Design — HOLD (no build) |
| `TC-GP-015` | GP | P1 | REQ-016, REQ-009 | Reset/Replay initial rig | Reset Room from Pause and Replay from Room Complete restore initialRig within 1 s; best stars remain recorded; Confirm shown only when rig edited. | PlayMode | Design — HOLD (no build) |
| `TC-GP-016` | GP | P1 | REQ-011, REQ-015 | Stars logic | 1★=complete; 2★=<=1 hint OR <=1 Clear; 3★=0 hints, 0 Clears, 1 Engage; best kept on replay; no star gates any room or ending. | Automated + PlayMode | Design — HOLD (no build) |
| `TC-GP-017` | GP | P1 | REQ-011, REQ-015 | Clean Rig criteria | Clean Rig eligible only when hintsUsed=0, clearsUsed=0, Engage count=1; chip shows clean variant and 3★; using hint/clear/extra Engage removes clean. | PlayMode | Design — HOLD (no build) |
| `TC-GP-018` | GP | P1 | REQ-011, REQ-032 | First-try flag | first_try=true only when completed on Engage 1; ANL-013 carries first_try/engages/hints/clears/stars; counters reset per room attempt session as specified. | Automated | Design — HOLD (no build) |
| `TC-GP-019` | GP | P0 | REQ-016, REQ-007, REQ-021 | No fail, timer, lives or luck | Full 24-room run with long idles, repeated wrong edits and many Engages never shows fail/game-over, never times out, never randomizes outcomes, never takes progress. | PlayMode + inspection | Design — HOLD (no build) |
| `TC-GP-020` | GP | P0 | REQ-015 | Payoff and closure timings | Final resolve to world-awake vignette <=250 ms; vignette <=1.8 s skippable after 0.8 s; Room Complete buttons within 1.8 s; reduced-motion static alternative within same budget. | PlayMode timing (device) | Design — HOLD (no build) |
| `TC-GP-021` | GP | P1 | REQ-009, REQ-019 | Progression and landmarks | Fresh save: only LVL-01-01; next room unlocks on complete; next chapter after 6 rooms; WR-001..024 awake flags persist to Map/Journal/save; replay never re-locks. | PlayMode + save | Design — HOLD (no build) |
| `TC-GP-022` | GP | P0 | REQ-012 | Tier-3 hint validity | From initial and 20 mid-edit rigs per room, solver next edit passes TryApplyEdit, strictly reduces BFS remaining distance, completes within cap 500,000; hint never auto-applies. | Automated | Design — HOLD (no build) |
| `TC-GP-023` | GP | P1 | REQ-012 | Auto-assist rules | Idle 120 s in Editing with no input and no active prompt pulses Hint bulb max 2 times; pulse repeats at most once per 5 min; 3 consecutive INCOMPLETE shows Tier-1 offer once; disabling Auto-assist in Settings stops both. | PlayMode | Design — HOLD (no build) |
| `TC-GP-024` | GP | P0 | REQ-020, REQ-021, REQ-029 | Final Choice equal dignity | Both cards equal size/brightness, no default highlight/timer; select then Confirm; Not yet returns to board with choice open; both choices save finalChoice; OPEN and HOLD both complete; no score/reward difference. | PlayMode + visual inspection | Design — HOLD (no build) |
| `TC-DAT-001` | DAT | P0 | REQ-008 | Room data inventory | Both JSON chunks parse; 24 rooms LVL-01-01..LVL-04-06; 6 per chapter; 4 chapters; all required fields; schemaVersion=1, engineRules=cw_v1. | Design-time PASS (cw_core 2026-12-23); runtime HOLD | Design-time PASS (cw_core 2026-12-23); runtime HOLD |
| `TC-DAT-002` | DAT | P0 | REQ-008, REQ-001, REQ-017 | All 24 rooms solvable and intended verified | cw_core BFS from initialRig solved 24/24 (total 14,102 evaluated rigs, 0 unsolved); each intended rig evaluates COMPLETE; C# port must reproduce via fixtures (Runtime HOLD until port). | Design-time PASS (cw_core 2026-12-23); runtime HOLD | Design-time PASS (cw_core 2026-12-23); runtime HOLD |
| `TC-DAT-003` | DAT | P1 | REQ-018, REQ-021, REQ-029 | Story data integrity | narrative.md has exactly 35 STB rows, 2 quoted lines each, each <=120 chars; all triggers map to rooms/cards/choice; 4 chapter names match brief; no banned/unsafe content. | Design-time PASS (script check 2026-12-23); runtime HOLD | Design-time PASS (cw_core 2026-12-23); runtime HOLD |
| `TC-DAT-004` | DAT | P1 | REQ-018, REQ-010 | Mysteries and TUT prompts | 4 MYS IDs planted/answered; 15 TUT prompts exist with identical text in screens-and-ui.md and levels data, each <=80 chars, assigned to first 10 rooms. | Design-time PASS (script check 2026-12-23); runtime HOLD | Design-time PASS (cw_core 2026-12-23); runtime HOLD |
| `TC-DAT-005` | DAT | P1 | REQ-008, REQ-024 | Room/asset load validation and error UI | Out-of-bounds cell, duplicate hub cell, missing hint or bad initialRig is rejected at load; player sees SCR-SYS-05 'This room couldn't load.' with Try Again/Back to Map; ANL-030 sanitized code only. | PlayMode | Design — HOLD (no build) |
| `TC-DAT-006` | DAT | P1 | REQ-009, REQ-008 | Landmarks and structural counts | Every room has at least one required structure and at most one required lift kind (lift present in 21 rooms; LVL-01-03, LVL-01-06 and LVL-02-02 have none); WR-001..024 mapped one-to-one in room order; structures/hubs/weights/pulleys within design limits; all required structure counts match levels table. | Design-time PASS (script check 2026-12-23); runtime HOLD | Design-time PASS (cw_core 2026-12-23); runtime HOLD |
| `TC-UI-001` | UI | P0 | REQ-023, REQ-022 | All 19 screens reachable with correct Back | Every SCR-* opens from its documented entry; back returns to documented caller; Pause top-left in gameplay; no dead ends; hardware back matches Back. | PlayMode | Design — HOLD (no build) |
| `TC-UI-002` | UI | P0 | REQ-022, REQ-023 | Action hierarchy and target sizes | Each screen has one primary action, max 4 primary-style actions; all actionable targets >=96x96 px at 1080p and >=16 px apart across 19 screens. | PlayMode + layout audit | Design — HOLD (no build) |
| `TC-UI-003` | UI | P1 | REQ-023, REQ-025 | 150 % text layout cases | 7 layout cases (L1-L7) at 150 % text on 1080p, 1440x1080 and 2560x1080 show no clipping, ellipsis on essential labels, overlap or unreachable primary/Confirm/Skip controls. | Visual layout audit (device) | Design — HOLD (no build) |
| `TC-UI-004` | UI | P1 | REQ-023, REQ-021 | Main Menu purity | Play/Continue largest primary; max 4 primary actions; no purchase, ad, consent wall or rate-us prompt on first launch; Credits/Privacy reachable in <=2 steps. | PlayMode + inspection | Design — HOLD (no build) |
| `TC-UI-005` | UI | P1 | REQ-023, REQ-024, REQ-027 | Settings defaults and persistence | Defaults: text 100, High Contrast off, colour-blind off, Reduced Motion off, Haptics off, Analytics off, tutorials on, auto-assist on, speed x1; each change applies immediately and persists after restart. | PlayMode + save | Design — HOLD (no build) |
| `TC-UI-006` | UI | P0 | REQ-006, REQ-021 | Result chip truthfulness | INCOMPLETE chip names exactly the downed required structures; COMPLETE/clean copy matches rules; no score, coins, percentage, timer or fake near-miss text anywhere. | Automated string + PlayMode | Design — HOLD (no build) |
| `TC-UI-007` | UI | P0 | REQ-007, REQ-021 | Consequence Ledger | Ledger lists every structure with icon/name/demand/required-or-optional/status; after Engage Up/Down badges match evaluation; required-down rows show matching gentle consequence line; optional row never blocks. | PlayMode | Design — HOLD (no build) |
| `TC-UI-008` | UI | P1 | REQ-019 | Tower Map states | Nodes show locked/ready/current/complete/awake correctly from save; landmarks asleep/awake per WR flags; chapter regions reveal; mystery markers hidden/revealed/answered; only unlocked node enters room. | PlayMode | Design — HOLD (no build) |
| `TC-UI-009` | UI | P1 | REQ-018, REQ-019 | Story overlay and Journal replay | Beat shows speaker medallion/name and 2 lines; advance tap/Space/Enter; Skip appears at 0.5 s; skipped beats marked seen; Journal Story tab replays any seen beat without changing save. | PlayMode | Design — HOLD (no build) |
| `TC-UI-010` | UI | P1 | REQ-010, REQ-019 | Companion cards and Friends | Pim card appears once after LVL-02-03 COMPLETE, Bram once after LVL-03-02 COMPLETE; Continue always visible; Friends entry added and persists; replay from Journal works. | PlayMode | Design — HOLD (no build) |
| `TC-UI-011` | UI | P1 | REQ-015, REQ-011 | Room Complete content | Card shows World awake + landmark name, truthful stats (edits, engages, hints, clears, time), stars + cleanup caption, optional Clean Rig chip; Next/Replay/Map work; focus lands on Next after 600 ms. | PlayMode | Design — HOLD (no build) |
| `TC-UI-012` | UI | P1 | REQ-010 | Tutorial coach behaviour | Coach bubble, highlight ring, hand/arrow show non-modally; Skip chip at 0.5 s; wrong input nudges only; prompts never block Pause/Engage; 15 prompts trigger per room list. | PlayMode | Design — HOLD (no build) |
| `TC-UI-013` | UI | P1 | REQ-023, REQ-025 | How to Play, Credits and Privacy | How to Play has 4 tabs incl. legend card AST-UI-032; Replay Tutorials works; Credits lists Fredoka/Nunito Sans OFL and original assets; Privacy text matches policy; Settings reachable <=2 steps from Pause and Menu. | PlayMode + inspection | Design — HOLD (no build) |
| `TC-UI-014` | UI | P0 | REQ-020, REQ-021, REQ-029 | Final Choice screen spec | Two equal cards; no card focused/default highlighted; no timer; Confirm disabled until selection; labels switch per selection; Not yet returns safely; descriptions within +/-2 words; both titles exact. | PlayMode + visual inspection | Design — HOLD (no build) |
| `TC-INP-001` | INP | P0 | REQ-004, REQ-022 | Touch editing path | On touch device: pick/place weight & pulley, attach/redirect/detach rope, link/delete link, undo, clear all work by tap; rejected targets show tooltip and nudge; optional drag does not change outcomes. | Device/PlayMode | Design — HOLD (no build) |
| `TC-INP-002` | INP | P0 | REQ-004, REQ-022 | Mouse pointer parity | Mouse hover highlights, click selects/places, right-click not required; all edits and shortcuts match touch results; tooltips reachable by hover and focus. | PlayMode | Design — HOLD (no build) |
| `TC-INP-003` | INP | P1 | REQ-022, REQ-025 | Keyboard-only flow | Keyboard-only: complete Boot->Menu->Map->all 24 rooms (every edit, Engage, Rewind, Hint, Pause, Settings) -> Journal -> Final Choice -> both epilogues -> Credits; focus ring visible throughout; shortcuts documented in How to Play. | PlayMode (desktop) | Design — HOLD (no build) |
| `TC-INP-004` | INP | P1 | REQ-022, REQ-023 | Cancel/Back stack and focus trap | Esc/Backspace first cancels item/rope/link in hand without edit; next opens Pause; modal focus trapped, restores to opener; hardware back matches UI Back on every screen. | PlayMode | Design — HOLD (no build) |
| `TC-INP-005` | INP | P1 | REQ-022 | Debounce, gestures, lifecycle | Screen/overlay changes ignore repeats for 200 ms; no double-tap/drag-only/long-press-only/timing input needed; rotate/resize refits layout; focus loss/reopen pauses resolve and restores exact rig/selection. | PlayMode + device | Design — HOLD (no build) |
| `TC-TUT-001` | TUT | P0 | REQ-010 | TUT-001..015 trigger and text | Each prompt appears in its authored room under its trigger condition with exact <=80-char text; completes on taught action; sequence 001->002->003 works in LVL-01-01. | PlayMode + string test | Design — HOLD (no build) |
| `TC-TUT-002` | TUT | P0 | REQ-010, REQ-012 | Prompt skip, persistence, replay | Skip chip appears at 0.5 s; skip marks seen, no rewards lost; seen prompts do not auto-reappear; replay from How to Play shows them again and can be dismissed. | PlayMode | Design — HOLD (no build) |
| `TC-TUT-003` | TUT | P1 | REQ-010 | Wrong input during prompt | Wrong input while a prompt is active gives gentle nudge/tooltip, no penalty, prompt stays until taught action or skip; Pause and Engage remain usable. | PlayMode | Design — HOLD (no build) |
| `TC-TUT-004` | TUT | P1 | REQ-012, REQ-014 | Tier-3 highlight and hint access | Hint button/H reveals Tier 1 then Tier 2 then Tier 3 next edit; Tier-3 pulses exact item/slot/port/link for 2.5 s, never auto-applies, respects reduced motion static ring; no-more-hints tooltip when exhausted. | PlayMode + solver | Design — HOLD (no build) |
| `TC-SAV-001` | SAV | P0 | REQ-024 | Save/load round-trip | Write and reload save: progress, bestStars, cleanRig, story seenBeats/companions/mysteries/finalChoice/epilogues, settings all fields, tutorial seenPrompts, analytics enabled/installKey, lastRoom match exactly. | Automated + PlayMode | Design — HOLD (no build) |
| `TC-SAV-002` | SAV | P0 | REQ-024 | Atomic write and backup recovery | Simulated kill during save leaves main or .bak valid; corrupt main triggers .bak recovery with no progress loss; temp files cleaned. | Automated fault injection | Design — HOLD (no build) |
| `TC-SAV-003` | SAV | P1 | REQ-024, REQ-021 | Corrupt save dialog | Both files unreadable: corrupt copies set aside, dialog copy 'We couldn't read your saved progress.' with Start Fresh / Restore Backup (if valid) / Retry; no silent wipe; ANL-030 category only. | PlayMode | Design — HOLD (no build) |
| `TC-SAV-004` | SAV | P1 | REQ-024, REQ-009 | Progress semantics on load | Completed rooms and unlocks persist; uncompleted room rig resets to initialRig on re-entry; Map/Continue opens next playable room; lastRoom valid. | PlayMode | Design — HOLD (no build) |
| `TC-SAV-005` | SAV | P1 | REQ-024, REQ-027 | Reset progress | Two-step confirm (default Keep); reset clears progress/stars/story/landmarks/tutorial/settings and turns analytics off, deletes key/queue; app remains usable on fresh state. | PlayMode | Design — HOLD (no build) |
| `TC-SAV-006` | SAV | P1 | REQ-024, REQ-025 | Settings persistence and schema guard | Text size/contrast/colour-blind/reduced motion/audio persist across restart; save with newer schemaVersion refused without overwrite and clear message shown. | PlayMode | Design — HOLD (no build) |
| `TC-PRG-001` | PRG | P0 | REQ-009 | Sequential unlock | Fresh save only LVL-01-01 interactive; completing room N unlocks N+1; LVL-02-01 unlocked only after LVL-01-06; replaying an earlier room does not lock or skip. | PlayMode | Design — HOLD (no build) |
| `TC-PRG-002` | PRG | P1 | REQ-010, REQ-019 | Companion triggers and Journal | Pim joins once after LVL-02-03; Bram joins once after LVL-03-02; Friends tab lists both with beats/rooms; story beats reference them correctly; no companion on fresh save. | PlayMode | Design — HOLD (no build) |
| `TC-PRG-003` | PRG | P0 | REQ-020 | Final Choice reachability and defer | After LVL-04-06 COMPLETE + STB-032/033, SCR-PLAY-06 opens; Not yet returns to complete board with choice open; both OPEN and HOLD confirm to matching epilogue; finalChoice saved. | PlayMode | Design — HOLD (no build) |
| `TC-PRG-004` | PRG | P0 | REQ-020, REQ-021, REQ-029 | Both epilogues equal completion | From OPEN epilogue 'View the other ending' returns to SCR-PLAY-06; HOLD reachable and vice versa; both listed in Journal Epilogues; stars/landmarks/completion identical; no reward/score bias; epilogue music/length equal. | PlayMode + content audit | Design — HOLD (no build) |
| `TC-AUD-001` | AUD | P1 | REQ-013 | Menu, map and chapter music flow | MUS-001 on menu, MUS-002 on map; chapter MUS-003/005/007/009 start on room entry; melody layers 004/006/008/010 fade in 900 ms after first room completion in chapter; crossfades/fades match spec; pause ducks -6 dB. | PlayMode + audio capture | Design — HOLD (no build) |
| `TC-AUD-002` | AUD | P1 | REQ-013, REQ-014 | Payoff stingers and quiet dip | 200 ms quiet dip (-6 dB) before DM-018/019, DM-023, DM-024; MUS-011/012/013/015/016 and SFX-VFX-004..010 trigger at documented moments with chapter bed ducking -6 dB and release 300 ms. | PlayMode + audio capture | Design — HOLD (no build) |
| `TC-AUD-003` | AUD | P1 | REQ-013 | SFX trigger coverage and variants | Every SFX base ID (78) triggers on its action; variants rotate (2-3 where specified) with no immediate repeat; same ID capped 3 per 120 ms; volumes within mix groups. | PlayMode + log audit | Design — HOLD (no build) |
| `TC-AUD-004` | AUD | P0 | REQ-013, REQ-025 | Sound-off full playthrough | With Sound and Music off, complete all 24 rooms + Final Choice + epilogue using visual/text cues only; every consequence, hint, tutorial and result understood; zero required audio cues. | Manual device playthrough | Design — HOLD (no build) |
| `TC-AUD-005` | AUD | P1 | REQ-013 | Mixer, sliders and toggles | Master/Music/SFX/UI/Characters sliders change correct mixer groups (0-100% mapping); Sound and Music toggles mute independently; defaults (100/80/90/80/90) apply on fresh save; persists. | PlayMode | Design — HOLD (no build) |
| `TC-AUD-006` | AUD | P1 | REQ-013 | Loudness and peaks | Music/stingers integrated -16 LUFS +/-1 LU; true peak < -1 dBTP all outputs; SFX pre-master peak <= -3 dBFS; no clipping on device recordings across 30-min capture. | Audio analysis (offline + device) | Design — HOLD (no build) |
| `TC-AUD-007` | AUD | P1 | REQ-013 | Voice limit and stealing | Stress 30 simultaneous cues: <=24 voices active; oldest lowest priority stolen; P1 stinger (first 300 ms) never stolen; P1/P2 cap rules honoured. | Automated audio test | Design — HOLD (no build) |
| `TC-AUD-008` | AUD | P1 | REQ-013 | Focus/background audio lifecycle | Call/notification/app switch/desktop focus loss mutes or ducks per spec and pauses music position; resume restores without restart or double audio; zero audio while backgrounded. | Device test | Design — HOLD (no build) |
| `TC-AUD-009` | AUD | P1 | REQ-013 | Loop seams and layer alignment | All looping music has click-free wrap; melody layer shares BPM/key/length and aligns sample-accurately with base; no drift across 10-minute loop capture. | Audio analysis | Design — HOLD (no build) |
| `TC-AUD-010` | AUD | P1 | REQ-013 | Haptics default and toggle | Fresh save haptics off -> zero vibration on any action; enabling triggers HAP-001..007 on matching events with stated patterns; unsupported devices degrade silently. | Device test | Design — HOLD (no build) |
| `TC-AUD-011` | AUD | P1 | REQ-013, REQ-025 | Haptics never sole feedback | With haptics on and screen visible, every haptic event also plays its visual animation and SFX; with sound off and haptics off, visual still complete; no event relies only on vibration. | PlayMode + device | Design — HOLD (no build) |
| `TC-AUD-012` | AUD | P1 | REQ-013, REQ-028 | Audio asset provenance | All SFX/MUS are original project-owned per manifest; no speech/VO, hostile buzzer, gambling jingle, copyrighted melody; licence register LIC-009/010 entries updated at creation. | Content audit | Design — HOLD (no build) |
| `TC-ANI-001` | ANI | P1 | REQ-014 | All 138 animations implemented | For every ANM row, trigger fires the animation with document duration/easing/loop/interrupt; missing or placeholder animation is a defect; reduced-motion alternative exists. | PlayMode + audit | Design — HOLD (no build) |
| `TC-ANI-002` | ANI | P0 | REQ-014, REQ-028 | Character sheets | 17 sheets have exact frame count/grid/cell size/frame ms; loop seams clean on loops; final frame holds on non-loops; character contract (Kip/Pim/Bram/Steward) preserved every frame. | Asset review + PlayMode | Design — HOLD (no build) |
| `TC-ANI-003` | ANI | P1 | REQ-014, REQ-007 | Mechanical event animations | Hub powered/transfer flow, structure raise/lower by kind, landmark awaken, Ledger badges and brake lever play in chain order matching EvaluationResult; interrupted by Rewind cleanly. | PlayMode | Design — HOLD (no build) |
| `TC-ANI-004` | ANI | P1 | REQ-014, REQ-022 | Button state animation set | Every button type plays idle/hover/press/release/disabled/locked/success/error/focus per ANM-UI-001..008/018; bevel travel 10/8 px; reduced motion swaps to instant colour/outline/static ring. | PlayMode + inspection | Design — HOLD (no build) |
| `TC-ANI-005` | ANI | P0 | REQ-025 | Reduced motion complete | With Reduced Motion on, no camera push/pan, parallax, ambient drift, button travel/overshoot/wiggle, popup scale, item arc/drop, Kip hop, rope spring, gear spin, halo rays, sweep, confetti, bloom, vista reveal, hand tap, arrow draw or ring rotation plays; outcomes identical. | PlayMode + capture audit | Design — HOLD (no build) |
| `TC-ANI-006` | ANI | P0 | REQ-014, REQ-025 | Reward ladder and flash review | Steps 1-5 use listed ANM/SFX pairs at G4/A4/C5/D5/E5; 200 ms quiet dip before payoffs; frame-by-frame review of all VFX/landmark/epilogue animations shows <=3 flashes/s, no full-screen white, step-4 <=25 % screen <=2/s. | Frame capture + review | Design — HOLD (no build) |
| `TC-ANI-007` | ANI | P1 | REQ-017 | Pools and GC | Steady-state gameplay: active particles <=64 (<=120 during world-awake/Room Complete), confetti <=18, hub ripples <=12, zero Instantiate/Destroy in steady-state, 0 B/frame GC over 10-min Profiler capture. | Profiler (device) | Design — HOLD (no build) |
| `TC-ANI-008` | ANI | P1 | REQ-015, REQ-009 | World-awake per-room vignettes | Each LVL-01-01..LVL-04-06 COMPLETE triggers its mapped WR-001..024 landmark transform within 250 ms, skippable after 0.8 s, persists on Map/Journal, reduced-motion static awakened frame used. | PlayMode | Design — HOLD (no build) |
| `TC-A11Y-001` | A11Y | P0 | REQ-025 | Contrast measurement on build | Device screenshots + token audit: all essential text >=4.5:1 (large >=3:1); UI boundaries, toggles, focus ring >=3:1; no state relies on colour alone; matches screens-and-ui.md §5.1. | Visual audit (device) | Design — HOLD (no build) |
| `TC-A11Y-002` | A11Y | P0 | REQ-025 | Text scaling and reflow | Text 100/125/150 % x 7 layout cases x 3 resolutions: no clipping, overlap, lost primary/Confirm/Skip controls, or truncated essential labels; essential text >=18 px at 100 %. | Visual audit (device) | Design — HOLD (no build) |
| `TC-A11Y-003` | A11Y | P1 | REQ-025, REQ-022 | Touch target audit | All actionable targets >=96x96 px at 1080p (48 dp) and >=16 px apart on 19 screens incl. tray sockets, ports, tabs, toggles, dialog buttons; Engage 176 px. | Layout audit (device) | Design — HOLD (no build) |
| `TC-A11Y-004` | A11Y | P0 | REQ-025, REQ-022 | Keyboard-only full flow | Keyboard only: Boot->Menu->Map->all 24 rooms (solve each, engage, rewind, hint)->Journal->Settings->Final Choice->both epilogues->Credits; visible 3 px focus ring at all times; focus order logical; no trap. | PlayMode + desktop run | Design — HOLD (no build) |
| `TC-A11Y-005` | A11Y | P1 | REQ-025, REQ-016 | No timing requirements | Pause stops resolve timeline indefinitely; story overlays do not auto-advance; Final Choice has no timer; auto-return waits 1600 ms; auto-assist can be disabled; no screen requires reaction time. | PlayMode + inspection | Design — HOLD (no build) |
| `TC-A11Y-006` | A11Y | P0 | REQ-025 | Photosensitivity frame review | Frame-by-frame 60 FPS review of every VFX/landmark/cheer/chapter/Final Choice/epilogue/tutorial/ambient animation: <=3 flashes/s, no full-screen white, step-4 white <=25 % screen <=2/s, no strobe patterns. | Capture + review | Design — HOLD (no build) |
| `TC-A11Y-007` | A11Y | P0 | REQ-025 | Reduced motion outcomes and list | Toggle Reduced Motion: every item in animation-audio.md §1.4 is removed/simplified per list; all 24 rooms completable; evaluation/stars/analytics identical to normal mode. | PlayMode + capture audit | Design — HOLD (no build) |
| `TC-A11Y-008` | A11Y | P1 | REQ-013, REQ-025 | Haptics accessibility | Fresh install haptics off; independent toggle in Audio & Haptics; off = no vibration; on = patterns only, all with visual fallback. | Device | Design — HOLD (no build) |
| `TC-A11Y-009` | A11Y | P1 | REQ-025 | High Contrast mode | Toggle High Contrast: all 19 screens show flat black panels/white text/3 px white borders/6 px outlines/no gradients; readable at 1080p and 1440x1080; board badges/structures still distinguishable. | Visual audit (device) | Design — HOLD (no build) |
| `TC-A11Y-010` | A11Y | P0 | REQ-025, REQ-013 | Sound-off and text captions | Sound/Music off: all 35 beats readable on-screen; weight numerals, hub power value, badges, Ledger consequence lines, result chips, step-track labels and tutorials convey every cue; full run completed. | Device playthrough | Design — HOLD (no build) |
| `TC-A11Y-011` | A11Y | P0 | REQ-025 | Screen-reader labels and announcements | TalkBack (Android) and VoiceOver (iOS): every control has name/role/state/hint; board hub/structure summaries match rig; result/ledger/tutorial/step live regions announce correctly; focus order usable. | Device screen-reader sessions | Design — HOLD (no build) |
| `TC-A11Y-012` | A11Y | P1 | REQ-025, REQ-014 | Colour-blind and greyscale readability | Simulate protanopia/deuteranopia/tritanopia + greyscale on every gameplay state; toggle colour-blind palette matches specified hexes; Up/Down/required/optional/weights/pulleys/rope/link/structure kinds all distinguishable by shape/glyph/label. | Visual audit + inspection | Design — HOLD (no build) |
| `TC-A11Y-013` | A11Y | P1 | REQ-025, REQ-023 | Plain language and navigation consistency | Copy review: short plain sentences, tooltips explain rejections, no unexplained abbreviations; Back/Pause/primary positions consistent on all screens; Pause and Settings within 2 steps of any gameplay moment. | Copy review + PlayMode | Design — HOLD (no build) |
| `TC-A11Y-014` | A11Y | P1 | REQ-025, REQ-012 | Accessible names for toggles/tooltips/hints | All toggles/sliders/buttons expose name+state+value; tooltips reachable by focus; auto-assist toggle stops nudges; hint bulb reachable by keyboard and screen reader; no icon-only control without label. | PlayMode + screen reader | Design — HOLD (no build) |
| `TC-A11Y-015` | A11Y | P1 | REQ-013, REQ-025 | Audio comfort controls | Pause ducks -6 dB; quiet dip 200 ms before payoffs; SFX pre-master peaks <=-3 dBFS; master limiter -1 dBTP; sliders/toggles accessible; no loud surprise or alarm-like error sound. | Audio capture + inspection | Design — HOLD (no build) |
| `TC-LOC-001` | LOC | P1 | REQ-026 | String externalization audit | Scan scenes/prefabs/scripts for user-facing literals; all UI/story/tutorial/dialog text comes from string tables by ID; no hardcoded English in release UI. | Automated grep + inspection | Design — HOLD (no build) |
| `TC-LOC-002` | LOC | P0 | REQ-026, REQ-025 | Pseudo-localization 150 % layout | Pseudo-localized strings at +150 % length (accents/extended glyphs) pass 7 layout cases on 1080p, 1440x1080, 2560x1080 with no clipping or lost controls. | Build test (pseudo-locale) | Design — HOLD (no build) |
| `TC-LOC-003` | LOC | P1 | REQ-026 | 120 % expansion in default layouts | Strings at +120 % length fit default layouts incl. buttons, tabs, ledger, tooltips, result chip, dialog CTAs with wrapping and no truncation of essential labels. | Build test | Design — HOLD (no build) |
| `TC-LOC-004` | LOC | P1 | REQ-026, REQ-028 | Fonts coverage and licences | Fredoka + Nunito Sans OFL licence files present; Latin Extended glyph test sheet renders; tabular numerals 1-8 align in tray/dial/ledger; fallback fonts declared. | Inspection + render test | Design — HOLD (no build) |
| `TC-LOC-005` | LOC | P1 | REQ-026, REQ-018 | String length budgets | All 35 STB beats <=2 lines and each line <=120 chars; all 15 TUT prompts <=80 chars; UI labels within their layout budgets; automated data check passes. | Automated string test | Design — HOLD (no build) |
| `TC-LOC-006` | LOC | P1 | REQ-026, REQ-028 | No baked text in art | Review of all 245 visual outputs: no text baked except logo/wordmark (AST-UI-021, AST-STORE-004); weight numerals and labels engine-rendered; false text rejected. | Art review | Design — HOLD (no build) |
| `TC-LOC-007` | LOC | P1 | REQ-026 | Numbers, units and launch locales | Weight/power/demand render with invariant numerals; Room Complete time `mm:ss`; no locale-dependent date/currency; launch exposes English only (no disabled fake languages); switching system locale leaves English strings and layout stable. | PlayMode + inspection | Design — HOLD (no build) |
| `TC-ANL-001` | ANL | P0 | REQ-027 | No events before consent | Fresh install, consent off: play a full room, open settings/map/journal/final-flow debug path; instrumentation asserts zero analytics events created, queued or sent. | Automated instrumentation + PlayMode | Design — HOLD (no build) |
| `TC-ANL-002` | ANL | P0 | REQ-027 | Enable consent behaviour | Turning analytics On creates random install key, fires consent_decision, and subsequent events carry only allowlisted enum/number/bucket properties; rejecting takes same single tap and blocks nothing. | PlayMode + log inspection | Design — HOLD (no build) |
| `TC-ANL-003` | ANL | P0 | REQ-027 | Withdrawal deletes queue and key | With queued events, turn analytics Off (withdrawal confirm when queue non-empty): queue and install key deleted immediately; no further events created; toast shown; save progress intact. | Automated + PlayMode | Design — HOLD (no build) |
| `TC-ANL-004` | ANL | P1 | REQ-027 | Offline queue and silent failure | Offline: queue caps at 200 FIFO; online batches send; failures retry/backoff and drop after 7 days; gameplay never blocked, no error dialog, no analytics failure crashed session. | Automated network simulation | Design — HOLD (no build) |
| `TC-ANL-005` | ANL | P1 | REQ-027, REQ-024 | Reset and settings events | Reset Progress turns analytics off and clears key/queue; settings_changed uses enum value buckets only, no free text/volume floats outside buckets. | PlayMode + log inspection | Design — HOLD (no build) |
| `TC-ANL-006` | ANL | P1 | REQ-027 | Schema and policy alignment | All 30 ANL events match catalogue names/properties; no PII/free text/ad ID/device fingerprint; privacy policy outline and store data-safety draft consistent with runtime; deletion contact flow documented. | Automated schema test + review | Design — HOLD (no build) |
| `TC-BLD-001` | BLD | P0 | REQ-031, REQ-028 | Release contamination audit | Release builds contain no TEMP-ASSET-001..020, no debug/cheat scenes, dev menus, test room overrides or logs with PII; version/build number and contentVersion shown in Credits; asset audit 0 missing prompts. | Build inspection + automated manifest | Design — HOLD (no build) |
| `TC-BLD-002` | BLD | P1 | REQ-017, REQ-031 | Device performance and soak | On device matrix: 60 FPS target/30 FPS floor, memory <=220 MB low/420 MB high, texture <=96/150 MB, boot <=6 s low, room load budgets, 0 B/frame GC steady, 30-min soak 0 crash/leak/stuck. | Profiler + soak (device matrix) | Design — HOLD (no build) |
| `TC-BLD-003` | BLD | P1 | REQ-031, REQ-028, REQ-030 | Build pipeline per target | Android AAB, iOS archive, Windows x64, macOS builds produced by configured unity-publishing-pipeline; signing profiles applied; privacy manifest/data safety and licence files present; store assets/6 screenshots attached. | Release build run | Design — HOLD (no build) |
| `TC-PL-001` | PL | P1 | REQ-032 | Gate 4 prototype 5-player test | Run prototype protocol §3 with 5 target players on 4 prototype rooms; record understanding, causal explanation, next-room desire, enjoyment/fairness medians, crashes/P0; apply PASS thresholds. Result: NOT YET RUN — HOLD awaiting prototype test results (OQ-013). | Moderated playtest | Design — HOLD (no build) |
| `TC-PL-002` | PL | P1 | REQ-032, REQ-010 | Round 1 comprehension playtest | 5-8 target players on Ch1+Ch2 slice: comprehension of hub rule, trade-off, transfer halving, Ledger; record aha moments, confusion points, hint tiers used; fixes logged as DEC and retested. | Moderated playtest | Design — HOLD (no build) |
| `TC-PL-003` | PL | P1 | REQ-032, REQ-011 | Round 2 full-game playtest | 15-20 target players across full 24 rooms + Final Choice: collect first-try rates, room times, hints/clears, enjoyment/fairness medians, Thank-You test, Final Choice freedom feedback; update ASM targets via DEC. | Playtest + telemetry (consented) | Design — HOLD (no build) |
| `TC-PL-004` | PL | P1 | REQ-032, REQ-030, REQ-029 | Launch readiness review and Thank-You test | Owner/producer/legal review: store copy, screenshots real gameplay, age-rating questionnaires, privacy policy, licences, risk register closed or accepted, Thank-You question recorded honestly; Gate 6 checklist complete. | Review board | Design — HOLD (no build) |

---

## 7. Coverage summary

| Area | Cases | P0 | P1 | Primary requirements covered |
|---|---|---|---|---|
| GP — Gameplay/rig rules | 24 | 13 | 11 | REQ-001..007, 011, 012, 015..017, 019..021, 029 |
| DAT — Data/content | 6 | 2 | 4 | REQ-008, 009, 010, 018, 021, 024, 029 |
| UI — Screens/UI | 14 | 5 | 9 | REQ-006, 007, 010, 011, 015, 018..023, 025 |
| INP — Input | 5 | 2 | 3 | REQ-004, 022, 023, 025 |
| TUT — Tutorials | 4 | 2 | 2 | REQ-010, 012, 014 |
| SAV — Save/resume | 6 | 2 | 4 | REQ-009, 021, 024, 025, 027 |
| PRG — Progression/story flow | 4 | 3 | 1 | REQ-009, 010, 019..021, 029 |
| AUD — Audio/music/haptics | 12 | 1 | 11 | REQ-013, 014, 025, 028 |
| ANI — Animation/VFX | 8 | 3 | 5 | REQ-007, 009, 014, 015, 017, 022, 025, 028 |
| A11Y — Accessibility | 15 | 7 | 8 | REQ-012..014, 016, 022, 023, 025 |
| LOC — Localization | 7 | 1 | 6 | REQ-018, 025, 026, 028 |
| ANL — Analytics/privacy | 6 | 3 | 3 | REQ-024, 027 |
| BLD — Build/release | 3 | 1 | 2 | REQ-017, 028, 030, 031 |
| PL — Playtests | 4 | 0 | 4 | REQ-010, 011, 029, 030, 032 |
| **Total** | **118** | **45** | **73** | **REQ-001..032 all referenced** |

**Areas with design-time executed evidence:** DAT-001/002/003/004/006 and design-time portion of package validation (story lengths, tour prompts, asset prompts, traceability) — see `cw_core`/validator logs; all other rows are design specifications awaiting build. **No fabricated PASS** for any runtime, device, audio, accessibility or playtest item.

---

## 8. Release verification checklist (Gate 6 — `HOLD — verification pending`)

Required before any release claim (owned by producer/QA lead; evidence stored per item):
- [ ] M0–M3 exit gates met; all 118 test cases executed with results recorded; 0 open P0, 0 open P1 (or accepted with owner/date/decision).
- [ ] Gate 4 prototype result PASS/REVISE resolved and recorded; Round 1 & Round 2 playtests completed with real data; `ASM` targets updated via DEC where needed.
- [ ] `CW.Domain` parity fixtures pass 24/24 + edge rules; runtime solver/hint parity passes; determinism/replay tests pass.
- [ ] All 245 visual outputs + 17 sheets generated/reviewed/imported; 0 TEMP-ASSET; colour-blind/greyscale/flash frame review done; 126 SFX + 16 MUS produced, mixed to −16 LUFS/−1 dBTP and loop-checked.
- [ ] Device matrix: performance budgets, memory, 0 B/frame GC, 30-min soak, orientation/safe areas, focus loss; keyboard-only, screen-reader, 150 % text, High Contrast, reduced motion, sound-off playthrough evidence.
- [ ] Save corruption/atomic write tests; analytics consent gate tests; privacy policy published, data-safety answers matched to runtime, support/privacy contact real.
- [ ] Store assets (5 generated + 6 release-build screenshots), store copy/metadata, age-rating questionnaires, licence register complete (fonts OFL files present; all music/SFX/art original or licensed), trademark check done.
- [ ] Release contamination audit: no debug/cheat/TEMP assets, version/build number, privacy manifest, signing, pipeline per target.
- [x] Design-stage package validation executed (0 issues) — design evidence only.

**Gate 6 status:** **HOLD — verification pending** (no build/device/legal/playtest evidence yet). **Build start:** HOLD awaiting user go-ahead for M0 (`DEC-021`).

---

## 9. Acceptance checklist (QA and Playtesting module)

- [x] Test strategy, layers, status legend and honest Gate 1–6 records; no fabricated test result or PASS.
- [x] Prototype scope (4 specific rooms), participant criteria (5 target players), protocol, measures, thresholds matching Experience Hypothesis, decision rules and record template; Gate 4 `HOLD` with `OQ-013`.
- [x] Round 1 and Round 2 playtest plans with participant counts, scope, questions, recording consent and outputs; no invented data.
- [x] `TEMP-ASSET-001..020` complete with replacement final IDs and release blocking rule.
- [x] 118 test cases across 14 areas with 45 P0, all prioritised, each mapped to `REQ-*`; every requirement REQ-001..032 referenced.
- [x] Coverage summary reconciles counts; design-time executed checks clearly separated from pending runtime/device/player tests.
- [x] Release verification checklist and Gate 6 `HOLD`; build-start `HOLD`; next actions with owners in `PROGRESS.md`.

**Compliance note:** This file owns test cases, prototype/playtest protocols and Gate records. Requirements live in `registers/requirements.md`; traceability in `registers/traceability.csv`; risks in `registers/risk-register.md`; open questions in `registers/open-questions.md`. No test is reported as passed without evidence.
