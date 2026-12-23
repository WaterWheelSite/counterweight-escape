# ID Registry — Counterweight Escape — The City That Pulled the Sky

This registry is the authoritative index of every entity ID used across the package. IDs are unique by prefix; every ID listed here is referenced by its owning document and, where applicable, by tests and traceability. Status `Specified (design)` means defined in the design package; `Design-time verified` means checked by the design-time simulator/scripts; `HOLD` means build/device/playtest/legal verification is pending. No ID is marked Tested for runtime evidence.

## Count summary

| Family | Count | Owning file(s) | Status |
|---|---|---|---|
| Requirements | 32 (`REQ-001..032`) | `registers/requirements.md` | Specified (design) |
| Assumptions | 18 (`ASM-001..018`) | `registers/assumptions.md` | Open defaults |
| Decisions | 21 (`DEC-001..021`) | `registers/decision-log.md` | Recorded |
| Open questions | 13 (`OQ-001..013`) | `registers/open-questions.md` | 12 open defaults; OQ-013 HOLD |
| Risks | 14 (`RSK-001..014`) | `registers/risk-register.md` | Open |
| Policies | 10 (`POL-001..010`) | `registers/policy-register.md` | Reachable HTTP 200 2026-12-23; review HOLD |
| Licences | 14 (`LIC-001..014`) | `release-legal.md` §5 | Source identified; verification HOLD |
| Ethics rows | 36 (`ETH-001..036`) | `ethics-audit.md` | PASS at design; build re-audit HOLD |
| Reward rows | 24 (`DM-001..024`) | `reward-map.md` §2 | Specified (design) |
| Analytics events | 30 (`ANL-001..030`) | `analytics-privacy.md` §2 | Specified (design); runtime HOLD |
| Accessibility requirements | 18 (`ACC-01..18`) | `accessibility-localization.md` §2 | Specified (design); device verification HOLD |
| Test cases | 118 (45 P0) | `test-notes.md` §6 | Design; 5 design-time checked; runtime HOLD |
| Traceability rows | 172 (`TR-001..172`) | `registers/traceability.csv` | Design complete |
| Reuse register rows | 22 (17 NEW / 2 REUSE / 1 CONFIGURE / 2 COMPOSE) | `reuse-register.csv` | Design complete |
| Chapters | 4 (`CHP-01..04`) | `levels.md`, `narrative.md` | Specified (design) |
| Rooms | 24 (`LVL-01-01..LVL-04-06`) | `levels.md`, `data/rooms/*.json` | Design-time verified in cw_core; runtime HOLD |
| Story beats | 35 (`STB-001..035`) | `narrative.md` §4 | Design-time length/format check PASS; runtime HOLD |
| Tutorial prompts | 15 (`TUT-001..015`) | `screens-and-ui.md` §8; `levels.md` | Design-time length check PASS; runtime HOLD |
| Mysteries | 4 (`MYS-001..004`) | `narrative.md` §3 | Specified (design) |
| Characters | 4 (`CH-01..04`) | `narrative.md` §2 | Specified (design) |
| World landmarks | 24 (`WR-001..024`) | `levels.md` §1 | Specified (design) |
| Screens | 19 (`SCR-*`) | `screens-and-ui.md` §1 | Specified (design) |
| Controls | 14 (`CTRL-01..014`) | `mechanics.md` §4 | Specified (design) |
| AST assets | 132 IDs; 228 generated outputs + 17 sheets = 245 visual outputs | `art-assets.md` §4; `asset-engine.md` §2 | Prompts 0 missing/0 failures; production HOLD |
| ANM animations | 138 IDs (17 generated sheets + 121 procedural) | `animation-audio.md` §1; `asset-engine.md` §3/§6 | Specified (design); implementation HOLD |
| SFX base IDs | 78 (`SFX-*`; 126 variant files) | `animation-audio.md` §2.1; `asset-engine.md` §4 | Prompts complete; audio production HOLD |
| Music tracks/layers | 16 (`MUS-001..016`) | `animation-audio.md` §2.2; `asset-engine.md` §5 | Prompts complete; production HOLD |
| Haptic patterns | 7 (`HAP-001..007`) | `animation-audio.md` §3.1 | Specified (design); device HOLD |
| Prototype placeholders | 20 (`TEMP-ASSET-001..020`) | `test-notes.md` §5; `art-assets.md` §5 | Mapped to final IDs; blocked from release (HOLD) |
| Total generated prompts | 387 (228 AST + 17 sheets + 126 SFX + 16 MUS) | `asset-engine.md` §1 | Coverage PASS (0 missing, 0 failures) |
| 2D sheets / 3D assets | 17 sheets generated; 0 runtime 3D assets | `art-assets.md` | 2.5D representation |

## Registers and QA IDs

- Requirements (32): `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`, `REQ-012`, `REQ-013`, `REQ-014`, `REQ-015`, `REQ-016`, `REQ-017`, `REQ-018`, `REQ-019`, `REQ-020`, `REQ-021`, `REQ-022`, `REQ-023`, `REQ-024`, `REQ-025`, `REQ-026`, `REQ-027`, `REQ-028`, `REQ-029`, `REQ-030`, `REQ-031`, `REQ-032`
- Assumptions (18): `ASM-001`, `ASM-002`, `ASM-003`, `ASM-004`, `ASM-005`, `ASM-006`, `ASM-007`, `ASM-008`, `ASM-009`, `ASM-010`, `ASM-011`, `ASM-012`, `ASM-013`, `ASM-014`, `ASM-015`, `ASM-016`, `ASM-017`, `ASM-018`
- Decisions (21): `DEC-001`, `DEC-002`, `DEC-003`, `DEC-004`, `DEC-005`, `DEC-006`, `DEC-007`, `DEC-008`, `DEC-009`, `DEC-010`, `DEC-011`, `DEC-012`, `DEC-013`, `DEC-014`, `DEC-015`, `DEC-016`, `DEC-017`, `DEC-018`, `DEC-019`, `DEC-020`, `DEC-021`
- Open questions (13): `OQ-001`, `OQ-002`, `OQ-003`, `OQ-004`, `OQ-005`, `OQ-006`, `OQ-007`, `OQ-008`, `OQ-009`, `OQ-010`, `OQ-011`, `OQ-012`, `OQ-013`
- Risks (14): `RSK-001`, `RSK-002`, `RSK-003`, `RSK-004`, `RSK-005`, `RSK-006`, `RSK-007`, `RSK-008`, `RSK-009`, `RSK-010`, `RSK-011`, `RSK-012`, `RSK-013`, `RSK-014`
- Policies (10): `POL-001`, `POL-002`, `POL-003`, `POL-004`, `POL-005`, `POL-006`, `POL-007`, `POL-008`, `POL-009`, `POL-010`
- Licences (14): `LIC-001`, `LIC-002`, `LIC-003`, `LIC-004`, `LIC-005`, `LIC-006`, `LIC-007`, `LIC-008`, `LIC-009`, `LIC-010`, `LIC-011`, `LIC-012`, `LIC-013`, `LIC-014`
- Ethics rows (36): `ETH-001`, `ETH-002`, `ETH-003`, `ETH-004`, `ETH-005`, `ETH-006`, `ETH-007`, `ETH-008`, `ETH-009`, `ETH-010`, `ETH-011`, `ETH-012`, `ETH-013`, `ETH-014`, `ETH-015`, `ETH-016`, `ETH-017`, `ETH-018`, `ETH-019`, `ETH-020`, `ETH-021`, `ETH-022`, `ETH-023`, `ETH-024`, `ETH-025`, `ETH-026`, `ETH-027`, `ETH-028`, `ETH-029`, `ETH-030`, `ETH-031`, `ETH-032`, `ETH-033`, `ETH-034`, `ETH-035`, `ETH-036`
- Reward rows (24): `DM-001`, `DM-002`, `DM-003`, `DM-004`, `DM-005`, `DM-006`, `DM-007`, `DM-008`, `DM-009`, `DM-010`, `DM-011`, `DM-012`, `DM-013`, `DM-014`, `DM-015`, `DM-016`, `DM-017`, `DM-018`, `DM-019`, `DM-020`, `DM-021`, `DM-022`, `DM-023`, `DM-024`
- Analytics events (30): `ANL-001`, `ANL-002`, `ANL-003`, `ANL-004`, `ANL-005`, `ANL-006`, `ANL-007`, `ANL-008`, `ANL-009`, `ANL-010`, `ANL-011`, `ANL-012`, `ANL-013`, `ANL-014`, `ANL-015`, `ANL-016`, `ANL-017`, `ANL-018`, `ANL-019`, `ANL-020`, `ANL-021`, `ANL-022`, `ANL-023`, `ANL-024`, `ANL-025`, `ANL-026`, `ANL-027`, `ANL-028`, `ANL-029`, `ANL-030`
- Accessibility requirements (18): `ACC-01`, `ACC-02`, `ACC-03`, `ACC-04`, `ACC-05`, `ACC-06`, `ACC-07`, `ACC-08`, `ACC-09`, `ACC-10`, `ACC-11`, `ACC-12`, `ACC-13`, `ACC-14`, `ACC-15`, `ACC-16`, `ACC-17`, `ACC-18`
- Test cases (118): `TC-GP-001`, `TC-GP-002`, `TC-GP-003`, `TC-GP-004`, `TC-GP-005`, `TC-GP-006`, `TC-GP-007`, `TC-GP-008`, `TC-GP-009`, `TC-GP-010`, `TC-GP-011`, `TC-GP-012`, `TC-GP-013`, `TC-GP-014`, `TC-GP-015`, `TC-GP-016`, `TC-GP-017`, `TC-GP-018`, `TC-GP-019`, `TC-GP-020`, `TC-GP-021`, `TC-GP-022`, `TC-GP-023`, `TC-GP-024`, `TC-DAT-001`, `TC-DAT-002`, `TC-DAT-003`, `TC-DAT-004`, `TC-DAT-005`, `TC-DAT-006`, `TC-UI-001`, `TC-UI-002`, `TC-UI-003`, `TC-UI-004`, `TC-UI-005`, `TC-UI-006`, `TC-UI-007`, `TC-UI-008`, `TC-UI-009`, `TC-UI-010`, `TC-UI-011`, `TC-UI-012`, `TC-UI-013`, `TC-UI-014`, `TC-INP-001`, `TC-INP-002`, `TC-INP-003`, `TC-INP-004`, `TC-INP-005`, `TC-TUT-001`, `TC-TUT-002`, `TC-TUT-003`, `TC-TUT-004`, `TC-SAV-001`, `TC-SAV-002`, `TC-SAV-003`, `TC-SAV-004`, `TC-SAV-005`, `TC-SAV-006`, `TC-PRG-001`, `TC-PRG-002`, `TC-PRG-003`, `TC-PRG-004`, `TC-AUD-001`, `TC-AUD-002`, `TC-AUD-003`, `TC-AUD-004`, `TC-AUD-005`, `TC-AUD-006`, `TC-AUD-007`, `TC-AUD-008`, `TC-AUD-009`, `TC-AUD-010`, `TC-AUD-011`, `TC-AUD-012`, `TC-ANI-001`, `TC-ANI-002`, `TC-ANI-003`, `TC-ANI-004`, `TC-ANI-005`, `TC-ANI-006`, `TC-ANI-007`, `TC-ANI-008`, `TC-A11Y-001`, `TC-A11Y-002`, `TC-A11Y-003`, `TC-A11Y-004`, `TC-A11Y-005`, `TC-A11Y-006`, `TC-A11Y-007`, `TC-A11Y-008`, `TC-A11Y-009`, `TC-A11Y-010`, `TC-A11Y-011`, `TC-A11Y-012`, `TC-A11Y-013`, `TC-A11Y-014`, `TC-A11Y-015`, `TC-LOC-001`, `TC-LOC-002`, `TC-LOC-003`, `TC-LOC-004`, `TC-LOC-005`, `TC-LOC-006`, `TC-LOC-007`, `TC-ANL-001`, `TC-ANL-002`, `TC-ANL-003`, `TC-ANL-004`, `TC-ANL-005`, `TC-ANL-006`, `TC-BLD-001`, `TC-BLD-002`, `TC-BLD-003`, `TC-PL-001`, `TC-PL-002`, `TC-PL-003`, `TC-PL-004`
- Traceability rows (172): `TR-001`..`TR-172` (see `traceability.csv`)

## Content IDs

- Chapters (4): `CHP-01`, `CHP-02`, `CHP-03`, `CHP-04` — The Bottom Floor; The Hanging Districts; The Great Mechanism; The Final Counterweight.
- Rooms (24): `LVL-01-01`, `LVL-01-02`, `LVL-01-03`, `LVL-01-04`, `LVL-01-05`, `LVL-01-06`, `LVL-02-01`, `LVL-02-02`, `LVL-02-03`, `LVL-02-04`, `LVL-02-05`, `LVL-02-06`, `LVL-03-01`, `LVL-03-02`, `LVL-03-03`, `LVL-03-04`, `LVL-03-05`, `LVL-03-06`, `LVL-04-01`, `LVL-04-02`, `LVL-04-03`, `LVL-04-04`, `LVL-04-05`, `LVL-04-06`
- Story beats (35): `STB-001`, `STB-002`, `STB-003`, `STB-004`, `STB-005`, `STB-006`, `STB-007`, `STB-008`, `STB-009`, `STB-010`, `STB-011`, `STB-012`, `STB-013`, `STB-014`, `STB-015`, `STB-016`, `STB-017`, `STB-018`, `STB-019`, `STB-020`, `STB-021`, `STB-022`, `STB-023`, `STB-024`, `STB-025`, `STB-026`, `STB-027`, `STB-028`, `STB-029`, `STB-030`, `STB-031`, `STB-032`, `STB-033`, `STB-034`, `STB-035`
- Tutorial prompts (15): `TUT-001`, `TUT-002`, `TUT-003`, `TUT-004`, `TUT-005`, `TUT-006`, `TUT-007`, `TUT-008`, `TUT-009`, `TUT-010`, `TUT-011`, `TUT-012`, `TUT-013`, `TUT-014`, `TUT-015`
- Mysteries (4): `MYS-001`, `MYS-002`, `MYS-003`, `MYS-004`
- Characters (4): `CH-01`, `CH-02`, `CH-03`, `CH-04` — CH-01 Kip; CH-02 Pim; CH-03 Bram; CH-04 The Steward.
- World landmarks (24): `WR-001`, `WR-002`, `WR-003`, `WR-004`, `WR-005`, `WR-006`, `WR-007`, `WR-008`, `WR-009`, `WR-010`, `WR-011`, `WR-012`, `WR-013`, `WR-014`, `WR-015`, `WR-016`, `WR-017`, `WR-018`, `WR-019`, `WR-020`, `WR-021`, `WR-022`, `WR-023`, `WR-024`
- Screens (19): `SCR-BOOT-01`, `SCR-MENU-01`, `SCR-MENU-02`, `SCR-MENU-03`, `SCR-PLAY-01`, `SCR-PLAY-02`, `SCR-PLAY-03`, `SCR-PLAY-04`, `SCR-PLAY-05`, `SCR-PLAY-06`, `SCR-PLAY-07`, `SCR-PLAY-08`, `SCR-TUT-01`, `SCR-SYS-01`, `SCR-SYS-02`, `SCR-SYS-03`, `SCR-SYS-05`, `SCR-SYS-06`, `SCR-SYS-07`
- Controls (14): `CTRL-01`, `CTRL-02`, `CTRL-03`, `CTRL-04`, `CTRL-05`, `CTRL-06`, `CTRL-07`, `CTRL-08`, `CTRL-09`, `CTRL-10`, `CTRL-11`, `CTRL-12`, `CTRL-13`, `CTRL-14`
- Prototype placeholders (20): `TEMP-ASSET-001`, `TEMP-ASSET-002`, `TEMP-ASSET-003`, `TEMP-ASSET-004`, `TEMP-ASSET-005`, `TEMP-ASSET-006`, `TEMP-ASSET-007`, `TEMP-ASSET-008`, `TEMP-ASSET-009`, `TEMP-ASSET-010`, `TEMP-ASSET-011`, `TEMP-ASSET-012`, `TEMP-ASSET-013`, `TEMP-ASSET-014`, `TEMP-ASSET-015`, `TEMP-ASSET-016`, `TEMP-ASSET-017`, `TEMP-ASSET-018`, `TEMP-ASSET-019`, `TEMP-ASSET-020`

## Asset, animation, audio and haptic IDs

- AST-UI (33 IDs): `AST-UI-001`, `AST-UI-002`, `AST-UI-003`, `AST-UI-004`, `AST-UI-005`, `AST-UI-006`, `AST-UI-007`, `AST-UI-008`, `AST-UI-009`, `AST-UI-010`, `AST-UI-011`, `AST-UI-012`, `AST-UI-013`, `AST-UI-014`, `AST-UI-015`, `AST-UI-016`, `AST-UI-017`, `AST-UI-018`, `AST-UI-019`, `AST-UI-020`, `AST-UI-021`, `AST-UI-022`, `AST-UI-023`, `AST-UI-024`, `AST-UI-025`, `AST-UI-026`, `AST-UI-027`, `AST-UI-028`, `AST-UI-029`, `AST-UI-030`, `AST-UI-031`, `AST-UI-032`, `AST-UI-033`
- AST-MAP (9 IDs): `AST-MAP-001`, `AST-MAP-002`, `AST-MAP-003`, `AST-MAP-004`, `AST-MAP-005`, `AST-MAP-006`, `AST-MAP-007`, `AST-MAP-008`, `AST-MAP-009`
- AST-CHAR (4 IDs): `AST-CHAR-001`, `AST-CHAR-002`, `AST-CHAR-003`, `AST-CHAR-004`
- AST-ENV (24 IDs): `AST-ENV-001`, `AST-ENV-002`, `AST-ENV-003`, `AST-ENV-004`, `AST-ENV-005`, `AST-ENV-006`, `AST-ENV-007`, `AST-ENV-008`, `AST-ENV-009`, `AST-ENV-010`, `AST-ENV-011`, `AST-ENV-012`, `AST-ENV-013`, `AST-ENV-014`, `AST-ENV-015`, `AST-ENV-016`, `AST-ENV-017`, `AST-ENV-018`, `AST-ENV-019`, `AST-ENV-020`, `AST-ENV-021`, `AST-ENV-022`, `AST-ENV-023`, `AST-ENV-024`
- AST-OBJ (36 IDs): `AST-OBJ-001`, `AST-OBJ-002`, `AST-OBJ-003`, `AST-OBJ-004`, `AST-OBJ-005`, `AST-OBJ-006`, `AST-OBJ-007`, `AST-OBJ-008`, `AST-OBJ-009`, `AST-OBJ-010`, `AST-OBJ-011`, `AST-OBJ-012`, `AST-OBJ-013`, `AST-OBJ-014`, `AST-OBJ-015`, `AST-OBJ-016`, `AST-OBJ-017`, `AST-OBJ-018`, `AST-OBJ-019`, `AST-OBJ-020`, `AST-OBJ-021`, `AST-OBJ-022`, `AST-OBJ-023`, `AST-OBJ-024`, `AST-OBJ-025`, `AST-OBJ-026`, `AST-OBJ-027`, `AST-OBJ-028`, `AST-OBJ-029`, `AST-OBJ-030`, `AST-OBJ-031`, `AST-OBJ-032`, `AST-OBJ-033`, `AST-OBJ-034`, `AST-OBJ-035`, `AST-OBJ-036`
- AST-VFX (16 IDs): `AST-VFX-001`, `AST-VFX-002`, `AST-VFX-003`, `AST-VFX-004`, `AST-VFX-005`, `AST-VFX-006`, `AST-VFX-007`, `AST-VFX-008`, `AST-VFX-009`, `AST-VFX-010`, `AST-VFX-011`, `AST-VFX-012`, `AST-VFX-013`, `AST-VFX-014`, `AST-VFX-015`, `AST-VFX-016`
- AST-TUT (3 IDs): `AST-TUT-001`, `AST-TUT-002`, `AST-TUT-003`
- AST-STORE (5 IDs): `AST-STORE-001`, `AST-STORE-002`, `AST-STORE-003`, `AST-STORE-004`, `AST-STORE-005`
- AST-FONT (2 IDs): `AST-FONT-001`, `AST-FONT-002`
- ANM-UI (30 IDs): `ANM-UI-001`, `ANM-UI-002`, `ANM-UI-003`, `ANM-UI-004`, `ANM-UI-005`, `ANM-UI-006`, `ANM-UI-007`, `ANM-UI-008`, `ANM-UI-009`, `ANM-UI-010`, `ANM-UI-011`, `ANM-UI-012`, `ANM-UI-013`, `ANM-UI-014`, `ANM-UI-015`, `ANM-UI-016`, `ANM-UI-017`, `ANM-UI-018`, `ANM-UI-019`, `ANM-UI-020`, `ANM-UI-021`, `ANM-UI-022`, `ANM-UI-023`, `ANM-UI-024`, `ANM-UI-025`, `ANM-UI-026`, `ANM-UI-027`, `ANM-UI-028`, `ANM-UI-029`, `ANM-UI-030`
- ANM-MAP (8 IDs): `ANM-MAP-001`, `ANM-MAP-002`, `ANM-MAP-003`, `ANM-MAP-004`, `ANM-MAP-005`, `ANM-MAP-006`, `ANM-MAP-007`, `ANM-MAP-008`
- ANM-OBJ (35 IDs): `ANM-OBJ-001`, `ANM-OBJ-002`, `ANM-OBJ-003`, `ANM-OBJ-004`, `ANM-OBJ-005`, `ANM-OBJ-006`, `ANM-OBJ-007`, `ANM-OBJ-008`, `ANM-OBJ-009`, `ANM-OBJ-010`, `ANM-OBJ-011`, `ANM-OBJ-012`, `ANM-OBJ-013`, `ANM-OBJ-014`, `ANM-OBJ-015`, `ANM-OBJ-016`, `ANM-OBJ-017`, `ANM-OBJ-018`, `ANM-OBJ-019`, `ANM-OBJ-020`, `ANM-OBJ-021`, `ANM-OBJ-022`, `ANM-OBJ-023`, `ANM-OBJ-024`, `ANM-OBJ-025`, `ANM-OBJ-026`, `ANM-OBJ-027`, `ANM-OBJ-028`, `ANM-OBJ-029`, `ANM-OBJ-030`, `ANM-OBJ-031`, `ANM-OBJ-032`, `ANM-OBJ-033`, `ANM-OBJ-034`, `ANM-OBJ-035`
- ANM-CHAR (17 IDs): `ANM-CHAR-001`, `ANM-CHAR-002`, `ANM-CHAR-003`, `ANM-CHAR-004`, `ANM-CHAR-005`, `ANM-CHAR-006`, `ANM-CHAR-007`, `ANM-CHAR-008`, `ANM-CHAR-009`, `ANM-CHAR-010`, `ANM-CHAR-011`, `ANM-CHAR-012`, `ANM-CHAR-013`, `ANM-CHAR-014`, `ANM-CHAR-015`, `ANM-CHAR-016`, `ANM-CHAR-017`
- ANM-VFX (15 IDs): `ANM-VFX-001`, `ANM-VFX-002`, `ANM-VFX-003`, `ANM-VFX-004`, `ANM-VFX-005`, `ANM-VFX-006`, `ANM-VFX-007`, `ANM-VFX-008`, `ANM-VFX-009`, `ANM-VFX-010`, `ANM-VFX-011`, `ANM-VFX-012`, `ANM-VFX-013`, `ANM-VFX-014`, `ANM-VFX-015`
- ANM-PLAY (7 IDs): `ANM-PLAY-001`, `ANM-PLAY-002`, `ANM-PLAY-003`, `ANM-PLAY-004`, `ANM-PLAY-005`, `ANM-PLAY-006`, `ANM-PLAY-007`
- ANM-TUT (6 IDs): `ANM-TUT-001`, `ANM-TUT-002`, `ANM-TUT-003`, `ANM-TUT-004`, `ANM-TUT-005`, `ANM-TUT-006`
- ANM-AMB (16 IDs): `ANM-AMB-001`, `ANM-AMB-002`, `ANM-AMB-003`, `ANM-AMB-004`, `ANM-AMB-005`, `ANM-AMB-006`, `ANM-AMB-007`, `ANM-AMB-008`, `ANM-AMB-009`, `ANM-AMB-010`, `ANM-AMB-011`, `ANM-AMB-012`, `ANM-AMB-013`, `ANM-AMB-014`, `ANM-AMB-015`, `ANM-AMB-016`
- ANM-CAM (4 IDs): `ANM-CAM-001`, `ANM-CAM-002`, `ANM-CAM-003`, `ANM-CAM-004`
- AST-STORE source-only captured screenshots (6): `AST-STORE-011`, `AST-STORE-012`, `AST-STORE-013`, `AST-STORE-014`, `AST-STORE-015`, `AST-STORE-016`
- SFX base IDs (78): `SFX-UI-001`, `SFX-UI-002`, `SFX-UI-003`, `SFX-UI-004`, `SFX-UI-005`, `SFX-UI-006`, `SFX-UI-007`, `SFX-UI-008`, `SFX-UI-009`, `SFX-UI-010`, `SFX-UI-011`, `SFX-UI-012`, `SFX-UI-013`, `SFX-UI-014`, `SFX-UI-015`, `SFX-MAP-001`, `SFX-MAP-002`, `SFX-MAP-003`, `SFX-OBJ-001`, `SFX-OBJ-002`, `SFX-OBJ-003`, `SFX-OBJ-004`, `SFX-OBJ-005`, `SFX-OBJ-006`, `SFX-OBJ-007`, `SFX-OBJ-008`, `SFX-OBJ-009`, `SFX-OBJ-010`, `SFX-OBJ-011`, `SFX-OBJ-012`, `SFX-OBJ-013`, `SFX-OBJ-014`, `SFX-OBJ-015`, `SFX-OBJ-016`, `SFX-OBJ-017`, `SFX-OBJ-018`, `SFX-OBJ-019`, `SFX-OBJ-020`, `SFX-OBJ-021`, `SFX-OBJ-022`, `SFX-OBJ-023`, `SFX-OBJ-024`, `SFX-OBJ-025`, `SFX-OBJ-026`, `SFX-OBJ-027`, `SFX-OBJ-028`, `SFX-OBJ-029`, `SFX-OBJ-030`, `SFX-CHAR-001`, `SFX-CHAR-002`, `SFX-CHAR-003`, `SFX-CHAR-004`, `SFX-CHAR-005`, `SFX-CHAR-006`, `SFX-CHAR-007`, `SFX-CHAR-008`, `SFX-CHAR-009`, `SFX-CHAR-010`, `SFX-CHAR-011`, `SFX-CHAR-012`, `SFX-CHAR-013`, `SFX-CHAR-014`, `SFX-CHAR-015`, `SFX-CHAR-016`, `SFX-VFX-001`, `SFX-VFX-002`, `SFX-VFX-003`, `SFX-VFX-004`, `SFX-VFX-005`, `SFX-VFX-006`, `SFX-VFX-007`, `SFX-VFX-008`, `SFX-VFX-009`, `SFX-VFX-010`, `SFX-VFX-011`, `SFX-VFX-012`, `SFX-TUT-001`, `SFX-TUT-002`
- MUS IDs (16): `MUS-001`, `MUS-002`, `MUS-003`, `MUS-004`, `MUS-005`, `MUS-006`, `MUS-007`, `MUS-008`, `MUS-009`, `MUS-010`, `MUS-011`, `MUS-012`, `MUS-013`, `MUS-014`, `MUS-015`, `MUS-016`
- HAP IDs (7): `HAP-001`, `HAP-002`, `HAP-003`, `HAP-004`, `HAP-005`, `HAP-006`, `HAP-007`

## Notes

- IDs are stable for the life of the design package; changing an ID requires updating every reference, regenerating affected docs and re-running the package validator.
- No runtime, device, playtest, legal or store evidence exists yet; `HOLD` statuses are intentional and honest (see `PROGRESS.md`, `test-notes.md` §2).
- Generic/unprefixed names (e.g., `C:\Work\...`, JSON file names, screen labels) are not entity IDs and are not registered.
