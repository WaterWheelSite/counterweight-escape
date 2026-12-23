# Deliverable Manifest — Counterweight Escape — The City That Pulled the Sky

Every required deliverable for the **Standard** preset is listed below with its status. `Written` means the file exists in `.docs/gameplan/` and passed the package validator at design stage; `N/A — reason recorded` means the module is inactive and its reason is recorded in `module-activation.md` and `GAME-DESIGN.md`. Design-stage completeness does **not** mean build, device, legal, store or playtest verification — those remain `HOLD` (see `PROGRESS.md`).

| DEL ID | Deliverable / path | Contents | Status |
|---|---|---|---|
| DEL-001 | `profile.md` | Game Profile, classification, Experience Hypothesis, Player Needs Profile, risks, smallest prototype | Written |
| DEL-002 | `module-activation.md` | 18 ACTIVE / 5 NOT APPLICABLE / 0 BLOCKED with reasons | Written |
| DEL-003 | `reuse-register.csv` | Gate 2 org reuse audit, 22 rows (17 NEW / 2 REUSE / 1 CONFIGURE / 2 COMPOSE) | Written |
| DEL-004 | `mechanics.md` | Rig rules, evaluation, controls, state machine, determinism, worked examples | Written |
| DEL-005 | `reward-map.md` | 5-step colour-combo ladder and 24 reward rows DM-001..024 | Written |
| DEL-006 | `ethics-audit.md` | 36-row full audit ETH-001..036 covering EQ-01..21 and Thank-You test | Written |
| DEL-007 | `narrative.md` | World, characters CH-01..04, mysteries MYS-001..004, 35 beats STB-001..035, Final Choice/epilogues | Written |
| DEL-008 | `levels.md` | 24 rooms, 9 full sample rooms, 15 compact, verified solutions, 3-tier hints, data schema | Written |
| DEL-009 | `data/rooms/rooms_ch1_ch2.json` | Chapters 1–2 room data (12 rooms) with intended rigs/actions/hints | Written |
| DEL-010 | `data/rooms/rooms_ch3_ch4.json` | Chapters 3–4 room data (12 rooms) with intended rigs/actions/hints | Written |
| DEL-011 | `screens-and-ui.md` | 19 screens, navigation, layout, 2.5D look table, tokens, components, copy, TUT prompts | Written |
| DEL-012 | `art-assets.md` | Art direction, asset contract, 132-ID AST register, atlases/budgets, TEMP-ASSET replacement | Written |
| DEL-013 | `animation-audio.md` | 138 ANM rows, SFX/MUS/HAP registers, mix/loudness/reduced-motion/sound-off rules | Written |
| DEL-014 | `analytics-privacy.md` | 30 events ANL-001..030, consent lifecycle, local queue, KPIs, privacy outline | Written |
| DEL-015 | `technical-plan.md` | Unity architecture, RigEngine port, solver adapter, save, budgets, CI, M0–M5 plan | Written |
| DEL-016 | `accessibility-localization.md` | ACC-01..18, motion/flash/audio comfort, screen-reader/keyboard, localization readiness | Written |
| DEL-017 | `test-notes.md` | 118 test cases (45 P0), Gate 4 protocol, playtest plans, TEMP-ASSET list, gate records | Written |
| DEL-018 | `release-legal.md` | Store copy, store asset plan, ratings/privacy prep, LIC-001..014, production/risk/90-day plan | Written |
| DEL-019 | `asset-engine.md` | 387 standalone prompts + procedural/source-only tables; 0 missing, 0 failures | Written |
| DEL-020 | `registers/requirements.md` | 32 requirements REQ-001..032 linked to test cases | Written |
| DEL-021 | `registers/id-registry.md` | ID index for all families and counts (single source of IDs) | Written |
| DEL-022 | `registers/assumptions.md, decision-log.md, open-questions.md, risk-register.md, policy-register.md` | 18 assumptions, 21 decisions, 13 open questions, 14 risks, 10 policies (10 URLs HTTP 200 on 2026-12-23) | Written |
| DEL-023 | `registers/traceability.csv` | 172 trace rows linking requirement → design/system → asset/data → tests | Written |
| DEL-024 | `GAME-DESIGN.md` | This complete master document and final self-check | Written |
| DEL-025 | `PROGRESS.md` | Gate/batch checklist, open counts, next actions, folder tree | Written |
| DEL-026 | `deliverable-manifest.md` | This manifest: all items Written or N/A with reason | Written |
| DEL-027 | `README.md, .gitignore` | Repository readme and ignore rules | Written |
| DEL-028 | `Inactive module files: economy.md, simulation.md, ai-procedural.md, monetization.md, retention.md` | N/A — modules NOT APPLICABLE (no currency/shop; deterministic rules only; handcrafted rooms; premium no ads/IAP/live ops; no retention hooks). Reasons recorded in module-activation.md and GAME-DESIGN.md §2–§3. | N/A — reason recorded |

**Summary:** 27 deliverables `Written` (DEL-001..027), 1 `N/A — reason recorded` (DEL-028); 0 missing, 0 placeholder files. Output root: `.docs/gameplan/`. Source data under `data/rooms/`. Utility scripts (`cw_core.py`, `rooms_cw.py`, canon manifests, generators, validator) live outside the repo at `C:\Work\counterweight-escape-tools` and are design-time tooling, not shipped game code.

**Verification caveat:** Gate 4 (prototype) and Gate 6 (release) are `HOLD`; `PROGRESS.md` and `test-notes.md` §2 record the honest evidence status.
