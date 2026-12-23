# Accessibility and Localization — Counterweight Escape — The City That Pulled the Sky

Owner of: measurable accessibility requirements `ACC-01..18`, colour-blind/high-contrast palettes and flash limits, reduced-motion behaviour, sound-off path, screen-reader labels and keyboard path, 150 % text layout rules, localization readiness (English launch) and tests `TC-A11Y-001..015` / `TC-LOC-001..007`. UI tokens/layout live in `screens-and-ui.md`; animation/audio alternatives in `animation-audio.md`; ethics review in `ethics-audit.md`; QA structure in `test-notes.md`.

Evidence labels follow `SKILL.md`. Requirements below are design targets (`ASM-016`, ethics rule 13, WCAG 2.2 AA-aligned). No Unity build, device test, screen-reader pass or localized build exists yet; all device/visual verification is `HOLD` until M2–M4.

---

## 1. Accessible design summary (what "done" means)

- **Vision:** text contrast ≥4.5:1 (large text ≥3:1), boundaries/focus ≥3:1, colour never the only signal (shape + icon + text label everywhere), colour-blind-safe palette toggle, High Contrast mode, 100/125/150 % text scaling with 7 defined reflow cases, essential text ≥18 px at 100 %.
- **Motion/photosensitivity:** reduced-motion mode removes all camera moves, parallax, ambient drift, springs/overshoots, blooms/sweeps/confetti, particle bursts and button travel; flash limit ≤3 flashes/s, no full-screen white, step-4 white core ≤25 % screen and ≤2 appearances/s; frame-by-frame review before beta.
- **Hearing:** all story/narrative information is on-screen text; every essential audio cue has a visual/text counterpart; sound-off playthrough of all 24 rooms required; independent Sound/Music toggles; haptics off by default and never sole feedback.
- **Motor/input:** all actions available by tap, mouse and keyboard focus; no drag-only, timing, double-tap or gesture-only interactions; targets ≥96×96 px (48 dp); visible 3 px focus ring; no time limits or quick reaction requirements; Pause available in gameplay.
- **Cognition:** one clear room goal, visible hub arithmetic (weight × ratio dial), lightest-first funding explained in How to Play, gentle non-punishing INCOMPLETE diagnostics, 3-tier free hints, auto-assist, relief rooms, untimed play, no fail state, consistent Pause/Back/Undo.
- **Speech/language:** plain-language copy, short 2-line story beats, English launch with localization-ready externalized strings and 150 % expansion checks; no voice-only content.

---

## 2. Accessibility requirements `ACC-01..18`

| ACC ID | Requirement | Measurable criterion | Owner | Verification (TC) |
|---|---|---|---|---|
| `ACC-01` | Contrast and colour independence | All essential text ≥4.5:1 (large ≥3:1); UI boundaries/focus ≥3:1; every state conveys meaning by shape/glyph/label in addition to colour; computed token table in `screens-and-ui.md` §5.1 verified on build. | UI/Art | `TC-A11Y-001`, `TC-A11Y-014` |
| `ACC-02` | Colour-blind-safe palette | Settings toggle switches semantic hues to colour-blind-safe palette (`#F0E442/#56B4E9/#D55E00/#009E73/#FFF2B2`); all icons/badges/labels remain; contrast ≥4.4:1 on panels; simulated protanopia/deuteranopia/tritanopia review of every gameplay state. | Art/UI | `TC-A11Y-001`, `TC-A11Y-014` |
| `ACC-03` | High Contrast mode | Toggle sets flat black `#000000` panels, white text `#FFFFFF`, 3 px white borders, 6 px outlines, no gradients/glow/grain; all 19 screens + board/badges/ledger readable; contrast ≥21:1 text. | UI/Art | `TC-A11Y-002` |
| `ACC-04` | Text scaling and reflow | Text Size 100/125/150 % (and System mapping); 7 layout cases in `screens-and-ui.md` §3 pass without clipping, truncation of essential labels or overlap at 1080p, 1440×1080 and 2560×1080; essential text ≥18 px base; no baked text in art except logo/wordmark. | UI | `TC-A11Y-002`, `TC-LOC-002` |
| `ACC-05` | Touch target size and spacing | Every actionable element ≥96×96 px at 1080p (48 dp equivalent); ≥16 px gap between actionable targets; Engage Brake 176 px; tray sockets 96 px; text size 150 % does not shrink targets. | UI | `TC-A11Y-003` |
| `ACC-06` | Keyboard-only and focus visibility | On desktop, every flow (boot→menu→map→room→all controls→settings→journal→final choice→epilogue→credits) completes with keyboard only; visible 3 px `#9FE8FF` focus ring (13.93:1 on bg-deep); focus order follows `screens-and-ui.md` §2; focus trapped in modals and restored on close; no keyboard trap; shortcuts listed in How to Play. | App/UI | `TC-A11Y-004`, `TC-INP-004` |
| `ACC-07` | No timing or reaction requirements | Rooms, hints, story overlays (auto-advance off), Final Choice and menus have no countdown; pause stops resolve timeline; auto-return waits 1600 ms result chip before returning without input; all confirmations/undone actions reversible. | Mechanics/UI | `TC-A11Y-005`, `TC-GP-016` |
| `ACC-08` | Photosensitivity (flash and pattern limits) | ≤3 flashes/s (luminance change ≥10 % full scale either direction); no full-screen white; step-4 ≤25 % screen, ≤2 appearances/s; no repeating stripes/strobe; all `ANM-VFX-*`, world-awake, Final Choice, Room Complete, Kip/companion cheer and ambient loops frame-reviewed before beta (`animation-audio.md` §1.5). | Art/Anim/QA | `TC-A11Y-006`, `TC-ANI-006` |
| `ACC-09` | Reduced Motion mode | Settings toggle default off; removes/simplifies every motion listed in `animation-audio.md` §1.4 (camera push/pan, parallax, ambient drift, button travel/overshoot/wiggle, popup scale/slide, item arcs, Kip hops, rope snap/curl, structure springs, gear spins, halo rays, world-awake sweep, confetti, blooms, vista reveal, hand tap/arrow draw/ring rotation, rewind spring); replaces with instant swaps/static poses/rings/labels; logic and evaluations identical; verified for every `ANM-*` row. | Anim/UI | `TC-A11Y-007`, `TC-ANI-005` |
| `ACC-10` | Haptics off by default and optional | Haptics toggle defaults Off; independent from sound; when off no vibration; when on all 7 patterns match `HAP-001..007` and have visual fallback; never sole feedback. | Audio/Platform | `TC-A11Y-008`, `TC-AUD-011` |
| `ACC-11` | Sound-off playability | All 35 beats are on-screen text; every critical cue has visual/text substitute (weights numerals, hub gauge value, filled/empty slots, rope lines/chevrons, Up/Down badges, Ledger consequence lines, result chip, step track, tutorial text+ring); full 24-room playthrough with Sound and Music off passes. | UI/UX | `TC-A11Y-010`, `TC-AUD-004` |
| `ACC-12` | Captions and on-screen text | Story beats, tutorial prompts, step-track text ("Resolving H1…"), result chips, toasts, tooltips and Ledger lines are all visual text; no audio-only information; no voice-over required; music/sound cues labelled in settings legend not required for play. | UI/UX | `TC-A11Y-010`, `TC-UI-009` |
| `ACC-13` | Screen-reader labels and board structure | Every control exposes accessible name, role, state, value and hint; every board entity exposes structured label (hub, weight, ratio, power, slots, ports, links, structure state/required); live regions announce result chip, consequence list, step changes and tutorial prompts; focus order logical; verified with TalkBack (Android) and VoiceOver (iOS) + desktop accessibility where supported. | UI/Platform | `TC-A11Y-011`, `TC-A11Y-012` |
| `ACC-14` | Hint and auto-assist access | Hints free/unlimited, keyboard `H`, button 96 px, 3 tiers, never auto-applied; auto-assist idle pulse after 120 s (max once/5 min) and Tier-1 offer after 3 INCOMPLETE runs; never moves focus or blocks input; can be disabled in Settings ("Auto-assist nudges"). | UX | `TC-A11Y-005`, `TC-TUT-004` |
| `ACC-15` | Plain language and consistent navigation | Copy uses short plain sentences; Back always same icon/position; Pause always top-left; primary action always amber-brass; tooltips explain rejected actions; no unexplained abbreviations; instructions never rely on colour/position alone; reading level reviewed. | UX/Writer | `TC-UI-001`, `TC-A11Y-014` |
| `ACC-16` | Motion comfort and camera | No first-person/VR; no sudden camera jerks; camera push ≤1.04 gentle in payoffs only, off in reduced motion; no gameplay shake; resolve timeline ≤2.4 s skippable via speed/skip/Rewind; pause freezes all motion. | Anim | `TC-A11Y-007`, `TC-ANI-006` |
| `ACC-17` | Audio controls and lifecycle | Independent Sound/Music toggles + Master/Music/SFX/UI/Character sliders; −6 dB pause duck and quiet dip; focus loss/background mutes; audio resumes safely; no loud surprises (max SFX peak ≤ −3 dBFS pre-master, master limiter −1 dBTP, −16 LUFS target). | Audio | `TC-AUD-001..012` |
| `ACC-18` | Disclosure and support | Settings, How to Play, Credits/Licences/Privacy reachable from Pause and Main Menu in ≤2 steps; accessibility options grouped under one "Accessibility & Motion" tab; tutorial prompts replayable; privacy/analytics consent explained in plain language; no purchase/ads. | UI/UX | `TC-UI-013`, `TC-ANL-002` |

---

## 3. Motion, flash and audio comfort rules

- **Flash rule:** a flash is a pair of opposing luminance changes ≥10 % of full scale; never exceed 3 flashes in any 1 s window. `ANM-VFX-004` white core ≤25 % screen and ≤2 appearances/s; `ANM-VFX-011/012` final blooms are single slow peaks (one soft peak each, no pulsing flashes); `ANM-OBJ-032` crown petals open once. Flash review is frame-by-frame at 60 FPS for every VFX/landmark/cheer/epilogue animation and recorded in QA evidence before beta (`TC-A11Y-006`).
- **Reduced Motion (Settings → Accessibility & Motion):** default Off. When On: ambient layers static; camera fixed; no button travel/overshoot/wiggle/focus pulse; no popup scale/slide (short fade ≤120 ms or instant); no item arcs/drops (instant slots); character sheets hold static key poses (Kip idle static, cheer static); no hub gear spins/ring expansion/transfer bead motion (energy state shown by static chevrons and step-track pips advancing immediately); structures swap to raised/lowered frames with badge and Ledger text; no world-awake sweep/bloom/camera; landmark swaps to awakened illustration with 300–400 ms fade and check rune; no confetti/particle bursts; no Final Choice / epilogue bloom/motes/wipe (static vista + text); no tutorial hand tap/arrow draw/ring rotation (static hand/arrow/ring); no rewind spring (instant start-state sprites + 150 ms fade); all SFX and haptics unchanged (haptics still off by default). Logic, timing of state transitions for input locks, and rewards are identical.
- **Audio comfort:** quieter defaults (Music 80 %, SFX 85 %, UI 70 % — map to mixer); pause duck −6 dB; 200 ms quiet dip before payoff/chapter/final-choice beats; no sound louder than −3 dBFS pre-master; no startling high-pitched alarm; UI error uses soft wooden tap, consequence uses gentle two-note "oh"; all character motifs non-verbal (no speech synthesis).

---

## 4. Text scaling layout cases and readable text sizes

| Case | Screen | Requirement at 150 % text |
|---|---|---|
| `L1` | Main Menu | Buttons grow vertically ≥144 px; 4 primary actions remain fully visible without scrolling at 1080p; title/subtitle do not overlap buttons |
| `L2` | Tower Map | Bottom info card wraps title, goal and "new element" up to 3 lines, sits above chapter tabs; node labels remain readable/abbreviated consistently with tooltip |
| `L3` | Journal & Friends | Rows grow and wrap to 2 lines; tabs scroll horizontally with visible edge fade + arrow; detail text scrolls without clipping |
| `L4` | Rig Board HUD + Ledger | Goal strip wraps to 2 rows; Ledger rows grow, scroll if > 3 rows visible; tray weight numerals stay single-line; in-hand status text wraps to 2 lines; result chip grows upward and lists all downed names without ellipsis |
| `L5` | Story Overlay | Up to 3 lines per beat at 150 %; plate grows upward, Skip chip remains visible and reachable; medallion and speaker name stay aligned |
| `L6` | Final Choice | Both cards remain equal size; card text wraps inside scrollable equal-height bodies; Confirm and Not yet stay pinned and visible; neither card gets more width |
| `L7` | Settings / Dialogs | Setting rows grow to ≥120 px, labels wrap to 2 lines, toggle/slider hit targets stay ≥96 px; dialog buttons may stack vertically with primary on top |

**Text rules:** essential text never below 18 px at 100 %; body 24 px, story 28 px, buttons 26–28 px, ledger 22–24 px, captions 18–20 px; line height ≥1.4 for body; text does not use images of text; no essential label truncated with ellipsis; tooltips wrap and auto-hide extended by 2× when text size >100 %; language/units use invariant formats ("mass 3", "6 power", "12 s").

---

## 5. Screen-reader and keyboard specifics

- **Screen-reader board model:** screen readers use a linear accessible list of hubs then structures rather than a 2D canvas: each hub reads "Hub H1. Weight 3, ratio 2, available power 6. Basket: W1 mass 3. Pulley slot: kit installed. Drive ports: Service Lift attached; port two empty. Out port: not linked. In port: linked from H2." Each structure reads "Service Lift. Required. Demand 3. State: lowered. Rope: Hub H1." Actions exposed as buttons: "Select counterweight W1 mass 3", "Place in Hub H1 basket", "Attach Service Lift rope to Hub H1 port", "Link Hub H1 Out to Hub H2 In", "Engage Brake", "Rewind". Result chip and Ledger updates are announced via polite live region: "Not yet. Still down: Footbridge. Adjust the rig and try again." or "Every required structure is up." Story overlay announces speaker + both lines; Skip button labelled "Skip story beat".
- **Keyboard map:** Tab/Shift+Tab and arrows navigate; Enter/Space activate; Esc/Backspace cancel selection or Back; `1–9` tray item; `L` link Out→In; `Z` undo; `C` clear; `X` rewind; `F` speed / `Shift+F` jump; `H` hint; `P`/`Esc` pause; `M`/`N` sound/music in Settings; no modifier-only or held-key requirements.
- **Platform mappings:** iOS VoiceOver via accessibility traits/labels on Unity UI and accessibility elements for board summary; Android TalkBack via content descriptions on Unity UI and accessibility events; desktop Windows Narrator/UIA where Unity supports, plus fully playable keyboard path and readable high-contrast visual UI as baseline. Exact plugin/hook selection is M2 engineering with device tests (`TC-A11Y-011/012`).

---

## 6. Localization readiness

- **Launch languages:** **English (en)** only by default (`ASM-016`, `OQ-012`). All strings externalized from day 1 into string tables keyed by ID (`UI_*`, `SCR_*`, `TUT_*`, `STB_*`, `ERR_*`, `SET_*`, `LEDGER_*`, `RESULT_*`, `EPILOGUE_*`) with the English source as the single authority. More locales activate only after translation + font coverage + layout QA + native review (`DEC` required).
- **String inventory:** 35 story beats × 2 lines (≤120 chars each); 15 tutorial prompts (≤80 chars each); 19 screens' labels/buttons/dialogs; 24 room titles + structure names; 4 characters + lore; 24 landmark names; 4 mystery titles/answers; 2 epilogues; ~120 UI/tooltip/error/ledger strings; store metadata separate. All UI copy lives in `screens-and-ui.md` and `narrative.md` as source.
- **Text expansion:** design supports **150 %** text growth (German/French/Spanish class) within the 7 layout cases and **120 %** within default layouts; story beats auto-wrap; no fixed-width buttons with single-line-only labels; tooltips and chips wrap; truncation only for non-essential badges with tooltip fallback. `TC-LOC-002/003` verify with pseudo-localization (150 % strings, accented/extended glyphs).
- **Fonts and scripts:** `AST-FONT-001` Fredoka and `AST-FONT-002` Nunito Sans cover Latin Extended for launch; tabular numerals 1–8 verified; fallback fonts declared. RTL (Arabic/Hebrew), CJK and Devanagari are **not** in launch scope; if added, require font coverage/licensing, mirroring of layout (tray/ledger/back arrows), number shaping and native review; estimated readiness: layout uses logical start/end anchors where feasible so mirroring is possible later.
- **Numbers, dates, units:** weight masses, power, demands and step counts are plain numerals rendered in-engine with invariant culture grouping (no locale-specific separators needed for 0–100); times in Room Complete use `mm:ss`; no dates shown in gameplay; build/credits use invariant format. No plurals with complex rules except "1 hint / 2 hints" handled via string variants.
- **Assets:** no text baked into art except brand logo/wordmark (`AST-UI-021`, `AST-STORE-004`, app icon none); weight numerals and all labels are engine text; voice-over none (no dubbing/subtitling pipeline); fonts licence files verified before build (`LIC-001/002`).
- **Store localization:** store listing text, screenshots and age-rating questionnaires localized only when the store page language launches; default English listing truthful; screenshots captured from the English build (localized captures optional later).

---

## 7. Test and verification plan (`TC-A11Y-001..015`, `TC-LOC-001..007`)

All accessibility/localization tests are owned by `test-notes.md` (cases listed there with steps and evidence). Verification occurs at M2 (editor), M4 (device matrix) and beta; until then status is `HOLD — verification pending`. Required evidence: contrast measurement on device screenshots, colour-blind simulation sheets, flash frame-review log, reduced-motion capture of every animation, sound-off full playthrough log, keyboard-only capture, TalkBack/VoiceOver session recordings, 150 % layout screenshots for 7 cases × 3 resolutions, pseudo-localization run log, font glyph/numeral test sheet, licence file check.

---

## 8. Acceptance checklist (Accessibility and Localization module)

- [x] 18 measurable requirements `ACC-01..18` covering vision, colour independence, High Contrast, text scaling/reflow, targets, keyboard/focus, no timing, photosensitivity, reduced motion, haptics, sound-off, captions, screen reader, hints/auto-assist, plain language, camera comfort, audio controls, disclosure.
- [x] Numeric thresholds: contrast ≥4.5:1 text / ≥3:1 boundaries, targets ≥96×96 px (48 dp), ≥18 px essential text, flash ≤3/s and step-4 white ≤25 % screen, 7 layout cases at 150 %, focus ring contrast 13.93:1, loudness −16 LUFS / −1 dBTP.
- [x] Reduced-motion alternative listed for every animation category (camera, ambient, button/UI, popup, items, characters, ropes/structures, VFX/payoffs, tutorial, Final Choice/epilogue, rewind).
- [x] Sound-off text substitutes for every essential cue; all 35 beats on-screen; full playthrough with sound off required.
- [x] Screen-reader board model, control names/states, live-region announcements and keyboard map specified; platform notes and honest unverified status.
- [x] Localization: English launch with externalized strings, 150 %/120 % expansion, font coverage/OFL, numerals/units, no baked text, RTL/CJK explicitly deferred with requirements, pseudo-localization and layout tests defined.
- [x] Tests `TC-A11Y-001..015` and `TC-LOC-001..007` cross-referenced in `test-notes.md`; all verification `HOLD` until build/device evidence exists.
- [x] No claim that WCAG conformance, screen-reader compatibility or photosensitivity compliance is verified; these are design targets with a defined audit.

**Compliance note:** This file owns accessibility and localization requirements and test criteria. Visual tokens/layout live in `screens-and-ui.md`; animation/audio behaviour in `animation-audio.md`; ethics coverage for accessibility in `ethics-audit.md` (`ETH-020..023`, `ETH-033`); runtime evidence in `test-notes.md`.
