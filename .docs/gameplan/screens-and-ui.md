# Screens and UI — Counterweight Escape — The City That Pulled the Sky

Owner of: the 19-screen inventory `SCR-*`, navigation and back rules, layout/accessibility layout cases, the 2.5D look value table, visual design tokens and palettes for UI (art owns illustration palettes), component state matrices, per-screen composition and states, tutorial prompt presentation (`TUT-001..015` text and rules), overlay/dialog/toast rules and UI acceptance criteria. Core rules/controls are owned by `mechanics.md`; art direction and asset contracts by `art-assets.md`; animation/audio IDs by `animation-audio.md`; levels by `levels.md`; story text by `narrative.md`.

Evidence labels follow `SKILL.md`. Tokens and layout numbers are `DEC-012` / `ASM-018` starting values; contrast ratios were computed from the hex values on 2026-12-23 (WCAG 2.x relative-luminance formula). No Unity layout exists yet; UI implementation, device layout, text expansion and screen-reader checks are `HOLD` (`test-notes.md`).

---

## 1. Screen inventory (19 screens)

| Screen ID | Screen | Purpose | Entered from | Primary actions (max 4) | Exit / back | Key components & assets |
|---|---|---|---|---|---|---|
| `SCR-BOOT-01` | Boot / Splash & Loading | Brand, licence line, quiet load of menu assets | App launch | (no input until ready; tap to skip logo after 1 s) | Auto → `SCR-MENU-01` (or first-launch story `STB-001` after menu ready) | `AST-UI-021` splash logo, `AST-UI-027` loading gear spinner (`ANM-UI-027`), `MUS-001` fade-in |
| `SCR-MENU-01` | Main Menu | Calm home; continue or replay | Boot, Pause → Main Menu, epilogue Continue | Play / Continue (primary, largest), Tower Map, Journal, Settings; small Credits/Privacy link | Play → `SCR-MENU-02` (Tower Map) or resume next room; Back exits app (confirm) / hardware back | `AST-UI-021`, `AST-UI-022`, `AST-UI-001/002/003/020`, `MUS-001` |
| `SCR-MENU-02` | Tower Map | Choose unlocked rooms/chapters; see landmarks & mysteries | Main Menu, Room Complete → Map, Epilogue Continue | Select node/room (Start Room), Chapter tabs 1–4, Mystery marker, Back to Menu | Room selected → `SCR-PLAY-01`; Back → `SCR-MENU-01` | `AST-MAP-001..009`, `AST-UI-018/019`, `AST-UI-014` card, `MUS-002` |
| `SCR-MENU-03` | Journal & Friends | Read seen beats, friends, awakened landmarks, mysteries, epilogues, rules legend | Main Menu, Pause | Tabs: Story · Friends · Landmarks · Mysteries · Epilogues · Guide; Replay beat/ending; Back | Back → caller (`SCR-MENU-01` or `SCR-SYS-01`) | `AST-UI-009` tabs, `AST-UI-026` stamps, `AST-UI-019` medallions, `AST-UI-014` cards, `AST-UI-032` legend link |
| `SCR-PLAY-01` | Room Intro Card | Show room title, goal icons, new element, best stars, and Continue | Tower Map / Next Room | Continue (primary), Replay Rules hint, Back to Map | Continue → `SCR-PLAY-02` (or story beat first); Back → `SCR-MENU-02` | `AST-UI-014` card, `AST-UI-018` chapter emblem, `AST-OBJ-012..019` goal icons, `AST-UI-016` stars, `ANM-PLAY-006`, `SFX-UI-005` |
| `SCR-PLAY-02` | Rig Board (core gameplay) | Read the rig, edit rig, Engage Brake, read Consequence Ledger/result | Room Intro Continue; auto-return after INCOMPLETE; Rewind | Edit rig (`CTRL-01..07`, 11, 12), Engage Brake (`CTRL-08`), Rewind (`CTRL-10`), Speed (`CTRL-09`), Hint (`CTRL-13`), Pause (`CTRL-14`), Detach (`CTRL-05`), Delete link (`CTRL-07`) | Pause → `SCR-SYS-01`; COMPLETE → world-awake → beat → `SCR-PLAY-04`; Back to map via Pause | Hud, Rig tray (`AST-UI-023`), Hubs/slots/ropes/structures (`AST-OBJ-*`), `AST-UI-004/005/006/007/016/017/024/025`, `AST-VFX-*` |
| `SCR-PLAY-03` | Story Overlay | Deliver a 2-line story beat | After room COMPLETE, room intro lead-in, chapter boundaries | Advance (tap/Space/Enter), Skip after 0.5 s | Advance/close → next state; Skip → same exit state | `AST-UI-030` plate, `AST-UI-019` medallion, `ANM-PLAY-001/002`, `SFX-UI-012` |
| `SCR-PLAY-04` | Room Complete | Celebrate, show truthful stats and best stars, save beat/landmark, unlock next | After world-awake vignette (+ optional beat) | Next Room (primary), Replay (reset rig), Back to Map | Next → next `SCR-PLAY-01` or Chapter Card/Final Choice; Replay → `SCR-PLAY-02`; Map → `SCR-MENU-02` | `AST-UI-014`, `AST-UI-025` complete/clean, `AST-UI-026`, `AST-UI-016`, `ANM-PLAY-007`, `ANM-VFX-009`, `SFX-VFX-007`, `MUS-012` |
| `SCR-PLAY-05` | Companion Card | Announce Pim or Bram joining; add to Journal Friends | LVL-02-03 COMPLETE (Pim), LVL-03-02 COMPLETE (Bram) | Continue (primary), View in Journal (secondary) | Continue → next beat/room intro; Journal → `SCR-MENU-03` Friends tab | `AST-UI-014`, `AST-UI-027` ribbon, `AST-UI-019` medallion, `ANM-UI-020/021`, `SFX-CHAR-008/012`, `MUS-005/007` bed, `DM-020` |
| `SCR-PLAY-06` | Final Choice | Choose OPEN THE CROWN or KEEP THE BALANCE with equal dignity | After LVL-04-06 COMPLETE + `STB-032/033`; "View other ending" | Select card, Confirm (two-step), Not yet (Back) | Confirm → `SCR-PLAY-07`; Not yet/Back → LVL-04-06 complete state; other ending → back here | `AST-UI-028-open/hold`, `AST-UI-019-steward`, `ANM-PLAY-003/004`, `ANM-UI-029`, `SFX-VFX-009`, `MUS-014` |
| `SCR-PLAY-07` | Epilogue | Play the chosen hopeful ending card | Confirm on Final Choice | Continue (to Map/Menu), View the other ending | Continue → `SCR-MENU-02`; View other → `SCR-PLAY-06` | `AST-UI-028-open/hold`, `AST-UI-018-ch4`, `ANM-PLAY-005`, `ANM-VFX-011/012`, `SFX-VFX-010`, `MUS-015/016` |
| `SCR-PLAY-08` | Chapter Card (Intro / Complete) | Chapter opener and closer; wakes region on Tower Map | Chapter transitions (after LVL-01-06, 02-06, 03-06; start Ch2–Ch4) | Continue (primary); Back to Map on complete card (secondary) | Continue → next chapter's `SCR-PLAY-01` / Chapter 4 opener; after final chapter → Final Choice flow | `AST-UI-018-*`, `AST-UI-014`, `ANM-UI-024`, `ANM-VFX-005/010`, `SFX-VFX-008`, `MUS-013`, `DM-023` |
| `SCR-TUT-01` | Tutorial Coach Layer | Non-modal coach bubble + highlight ring + hand/arrow over `SCR-PLAY-02` | TUT-001..015 triggers in first 10 rooms (and replay from How to Play) | Perform the hinted action; Skip chip appears after 0.5 s; Pause remains available | Prompt completes/skips → hides (marks seen); Pause → `SCR-SYS-01` | `AST-UI-029` bubble, `AST-TUT-001..003`, `AST-VFX-015`, `ANM-TUT-001..006`, `SFX-TUT-001` |
| `SCR-SYS-01` | Pause | Stop calmly; resume or leave; restart room | Pause icon / Esc from `SCR-PLAY-02` (not during story beat until skip allowed) | Resume (primary), Restart Room, Settings, How to Play, Back to Map, Main Menu (more) | Resume → prior state; Restart → `SCR-PLAY-01`/`SCR-PLAY-02`; others → target | `AST-UI-011` popup, `AST-UI-010` panel, `ANM-UI-011/012`, `MUS` duck −6 dB |
| `SCR-SYS-02` | Settings — Audio & Haptics | Mix levels, toggles, haptics (default off) | Pause, Main Menu | Sliders Master/Music/SFX/UI/Characters; toggles Sound, Music, Haptics; Reset to Defaults; Back | Back (auto-saves) → caller | `AST-UI-008` toggles, `AST-UI-015` sliders, `AST-UI-009` tabs, `ANM-UI-009/016` |
| `SCR-SYS-03` | Settings — Accessibility & Motion (incl. Privacy consent) | Text size, contrast, colour-blind palette, reduced motion, tutorial prompts, speed default, consent | Pause, Main Menu | Toggles/selectors; Replay Tutorials; Analytics consent toggle (default off); Reset to Defaults; Back | Back (auto-saves) → caller | `AST-UI-008`, `AST-UI-009`, `AST-UI-027` preview card, `ANM-UI-009`; see `accessibility-localization.md` §2 |
| `SCR-SYS-05` | Confirm & System Dialogs | Destructive confirmations, reset progress, leave room, corrupt save, room-load error, withdraw consent | Back-to-map with rig edits, Reset progress, error conditions, consent withdrawal | Context primary (safe option first), Cancel/Back; never purchase/ad | Confirm → action + exit; Cancel → caller | `AST-UI-011` popup, `AST-UI-001/002` buttons, `AST-UI-020` icons; copy in §9 |
| `SCR-SYS-06` | How to Play & Rig Guide | Learn/refresh rules with illustrated legend, controls, tutorial replay | Pause, Main Menu, first prompt link | Pages: Basics · Power & Trade · Controls · Legend card; Replay tutorials; Back | Back → caller | `AST-UI-032` legend card, `AST-UI-009` tabs, `AST-OBJ-002/003/004/010/011` illustrations |
| `SCR-SYS-07` | Credits, Licences & Privacy | Credits, font/asset licences, privacy summary, version/build | Main Menu footer, Settings | Scroll; Open privacy policy link (system browser); Analytics settings shortcut; Back | Back → caller | `AST-UI-010`, `AST-UI-002` buttons, text list (`AST-FONT-002`) |

**Always-on overlays (not separate screens):** toasts (`AST-UI-012`), tooltips (`AST-UI-013`), result chip (`AST-UI-025`, inside `SCR-PLAY-02`), tutorial coach (`SCR-TUT-01`), loading spinner (`ANM-UI-027`), focus ring (`AST-UI-031`). **No shop, no ads, no purchase prompts, no rate-us dialog, no push-notification opt-in.**

---

## 2. Navigation, back and focus rules

- **Primary flow:** `SCR-BOOT-01` → `SCR-MENU-01` → `SCR-MENU-02` → `SCR-PLAY-01` → (`SCR-PLAY-03` story lead-in if any) → `SCR-PLAY-02` → world-awake vignette → (`SCR-PLAY-03` beat) → `SCR-PLAY-04` → next room `SCR-PLAY-01` or `SCR-PLAY-08` chapter card → next chapter / after `LVL-04-06`: `STB-032` → `STB-033`/`SCR-PLAY-06` → `SCR-PLAY-07` → `SCR-MENU-02`/`SCR-MENU-01`.
- **Back stack:** each modal/screen has exactly one Back target shown by its Back icon/button; Android hardware back/Esc/B-button maps to the same Back. Within `SCR-PLAY-02`, `Esc`/Cancel first cancels the item/rope/link in hand (no edit), then opens `SCR-SYS-01` Pause. Opening Pause keeps the exact rig, selection, hint tier and speed. Back from Settings saves immediately (no Apply button) and returns to the caller. Story beat: tap/Space/Enter advances; Esc/Skip skips after 0.5 s and returns to the state the beat would have exited to; skipping never loses progress.
- **Leaving mid-room:** Back to Map / Main Menu from Pause shows `SCR-SYS-05` confirm only if the rig was edited since room start ("Leave this room? Your rig changes in this room will be reset." Leave / Stay). Progress in completed rooms is never lost. Leaving mid-room keeps only completed-room progress; the uncompleted room's rig resets to `initialRig` next entry.
- **Focus order (keyboard/gamepad-focus):** top HUD (Back, Goal strip read-only, Pause, Hint) → Rig tray items → hubs in left-to-right order, each hub's basket slots → pulley slots → drive ports → Out → In → structures left-to-right → transfer ropes → Undo/Clear/Detach/Delete → Speed → Rewind → Engage Brake. Focus wraps within modals; on modal open focus lands on the primary safe action (or first field in Settings); on modal close focus returns to the opener. Focus ring `AST-UI-031` is always visible for focus input, 3 px, contrast 13.93:1 on bg-deep.
- **Debounce and repeat:** any button press that opens/changes a screen/overlay accepts the next press after 200 ms (`ASM`); repeated hold on a spinner/slider repeats after 400 ms at 80 ms steps; double-tap is never required; no action fires on press-and-hold only.
- **Orientation / resize:** mobile phones lock to landscape (both left/right landscape allowed); tablets and desktop support landscape 16:9, 16:10, 4:3 and 21:9; on resize, keep the board centred and tray/ledger docked without clipping; pause the resolve timeline during window focus loss.
- **One primary action per screen:** the primary button is `AST-UI-001` (amber-brass, 10 px bevel, 120 px high minimum at 1080p), secondary actions `AST-UI-002`, icon actions `AST-UI-003`. Max four primary-style actions on any screen (Main Menu: Play/Continue, Tower Map, Journal, Settings; Room Intro: Continue, Back to Map; Room Complete: Next Room, Replay, Back to Map; Final Choice: Card A, Card B + one Confirm after selection, Not yet).

---

## 3. Layout system, safe areas and 150 % text

- **Reference canvas:** 1920×1080 logical units; CanvasScaler Scale With Screen Size, match 0.5; safe area applied on all edges (notch/punch-hole) plus 24 px inner margin (`ASM`). Minimum supported logical widths: 1280×720 (16:9 mobile low tier), 1440×1080 (4:3 tablet), 1920×1080, 2560×1080 (21:9 desktop).
- **`SCR-PLAY-02` grid:** top HUD bar height 96 px (y 984–1080); board 20×12 cells drawn at 72 px cells = 1440×864 px, centred horizontally around x = 760 (x 40–1480) spanning y = 112–976, leaving right column 1481–1896 for the Consequence Ledger (416 px wide) and bottom-left 40..~1180 for the Rig tray (x 40–900, y 24–104) docked below the board; Engage Brake 176×176 px at (x 1660–1836, y 40–216) with Rewind (x 1456–1580, y 88–212), Speed chip (x 1600–1836, y 232–296), and Detach/Delete/Undo/Clear icon row above tray at y 104–160. The 80 px art cell grid scales uniformly to 72 px on screen; hub/slot/port hit areas are at least 72×72 px with 96×96 px recommended (`ASM`); all controls ≥96×96 px (48 dp equivalent) and primary Engage 176 px.
- **Hit targets:** minimum 96×96 px at 1080p for every actionable element (48 dp equivalent at 2× baseline); close/back/cancel icon buttons 96×96 px; tray sockets 96×96 px; structure selection hit area equals its full sprite plus 16 px halo. No two actionable targets closer than 16 px.
- **Text tokens:** `AST-FONT-001` Fredoka Medium/SemiBold for titles, numerals, buttons, badges (tabular numerals for weights/power); `AST-FONT-002` Nunito Sans Regular/SemiBold for body, labels, captions, tooltips, story. Base sizes at 1080p: display 64 px; H1 44 px; H2 32 px; H3 26 px; body-L 28 px (story beats); body 24 px; small 20 px; caption 18 px (never below 18 px for essential text). Line heights 1.3 titles / 1.45 body; body text never below 150 % zoom = 27 px equivalent at 20 px captions; setting Text Size 100 % / 125 % / 150 % scales only text (and row heights) not icons.
- **150 % text layout cases (7):** (1) `SCR-MENU-01` main menu rows wrap to two lines, buttons grow vertically ≥144 px and remain 4 visible without scroll at 1080p; (2) `SCR-MENU-02` Tower Map bottom card wraps title/goal/new element to 3 lines and remains above the map controls; (3) `SCR-MENU-03` Journal list rows grow to 2 lines, tabs scroll horizontally with visible scroll markers; (4) `SCR-PLAY-02` HUD goal strip wraps to 2 rows and tooltips/ledger rows grow vertically with ledger scrolling; tray labels (weight mass numerals) stay single-line numerals; (5) Result chip and Consequence Ledger wrap downed-structure lists to multiple lines, chip grows upward (not clipped), no ellipsis on structure names; (6) Story overlay `SCR-PLAY-03` allows up to 3 lines per beat at 150 % with plate growing upward, never overlapping Skip; Skip remains reachable; (7) Final Choice cards `SCR-PLAY-06` stack text inside cards and cards scroll vertically together (equal scroll position retained on both), Confirm/Not yet remain fixed at bottom and both cards stay equal size. All 7 cases must pass visual layout inspection at 1080p, 1440×1080 and 2560×1080 (`TC-UI-003`, `TC-A11Y-002`).
- **Touch sizing at 150 %:** sliders/toggles keep 96 px hit height; settings rows grow to 120 px; toggles remain 112×64 px visual with 96 px hit padding.
- **Colour is never the only signal:** every state uses colour + shape/icon + text label (see §4 and `art-assets.md` §2). Colour-blind-safe palette toggle swaps semantic hues to Okabe-Ito-friendly set: amber→`#F0E442` (contrast 12.89:1 on bg-panel), teal→`#56B4E9` (7.39:1), coral→`#D55E00` (4.41:1), success→`#009E73` (4.98:1), selected→`#FFF2B2` (15.09:1); shapes/badges/labels unchanged.

---

## 4. 2.5D look value table (shared with `art-assets.md` and `asset-engine.md`)

| Property | Value |
|---|---|
| Representation | 2.5D: 2D sprites drawn with soft 3D-like depth on layered planes; **no runtime 3D meshes** (`ASM-013`) |
| Key light | Top-left at 45° fixed for every element and environment |
| Highlight / shade | Highlight `#FFF4DE` on top/left edges; cool shade `#120E0A` bottom/right; 3–4 layers (contact shadow, body gradient, inner highlight/detail, optional rim) |
| Outline | 4 px `#120E0A` outer outline on gameplay objects/characters (2 px on flat UI icons); never pure black `#000000` |
| Gradient | 2–3 stop body gradient; metal/brass uses warm mid-tone plus cool bounce; fabric/wood uses matte stops with less specular |
| Bevel | Primary button/Engage 10 px, secondary/icon/tool 8 px, tabs/chips 6–8 px, hubs 8 px; press travels the visual child down by exactly the bevel height in ≤80 ms |
| Shadows | E0 (flat, pressed) → E1 (button rest, offset 0/3 blur 6 alpha 35%) → E2 (cards/tooltips offset 0/6 blur 14 alpha 40%) → E3 (modals/cards offset 0/14 blur 28 alpha 45%); soft, top-left-lit so shadow falls bottom-right |
| UI depth | Flat bg-deep canvas → bg-panel panels → surface cards → raised interactive elements → popups/modals above scrim (bg-deep 60%) |
| World depth | Background far (0.15) → mid (0.40) → near (0.80) → board lane (1.00: hubs, structures, ropes, markers) → foreground (1.20, opacity ≤35%, masked off centre) → HUD layer; particles above board but under HUD |
| Texture & finish | Subtle 3% grain on large panels/envelopes only; wood grain on oak, rivets on iron, wheel grooves on brass, burlap weave on bags, hemp twist on ropes; no glossy plastic or flat vector look |
| Camera | Orthographic side view; no gameplay zoom; gentle 1.00→1.04 push on world-awake/epilogue (cancelled under reduced motion) |
| State readability | Every interactive state changes shape/glyph/label plus colour; selected = amber brackets ring + brightened rim + label; focused = 3 px `#9FE8FF` ring; disabled = desaturation + 20% hatch + lock/slash icon |
| Reduced motion | All presses, scales, overshoots, wiggles, parallax, ambient drift, bloom sweeps, particle bursts replaced by instant swaps, static outlines/rings and text; bevel travel removed (instant darker state); see `animation-audio.md` §1.4 |

---

## 5. Visual design tokens (UI theme — source tokens for `Theme.uss` and art)

### 5.1 Core palette and computed contrast (on 2026-12-23)

| Token | Hex | Role | Measured contrast |
|---|---|---|---|
| `--bg-deep` | `#14100E` | App background, canvas behind panels, scrim base | text-primary `#F8F1E4` on it: **16.84:1**; focus ring `#9FE8FF` on it: **13.93:1** |
| `--bg-panel` | `#201B19` | Panels, HUD bars, ledger/tray base | text-primary: **15.17:1**; text-secondary `#D0C4B4`: **9.93:1**; disabled-text `#998D80`: **5.26:1** |
| `--surface` | `#2C2623` | Cards, rows, settings surfaces | text-primary: **13.27:1**; text-secondary: **8.69:1**; amber `#FFB454`: **8.45:1**; teal `#4FD8C4`: **8.48:1** |
| `--raised` | `#3A322D` | Raised rows/inputs, selected surfaces | text-primary: **11.17:1** |
| `--border` | `#8A7A6A` | Panel/card/control borders, dividers | on bg-panel **4.12:1**; on surface **3.60:1**; on raised **3.03:1** (≥3:1 non-text boundary) |
| `--text-primary` | `#F8F1E4` | Titles, body, labels | ≥11.17:1 on all panel/surface/raised/bg-deep |
| `--text-secondary` | `#D0C4B4` | Captions, secondary labels, helper text | ≥8.69:1 on panel/surface; ≥6.5:1 on raised |
| `--text-disabled` | `#998D80` | Disabled labels (never sole cue) | 5.26:1 on bg-panel (non-interactive text) |
| `--amber` | `#FFB454` | Primary action, hub power, weight highlight, Tick/C1 | on bg-panel **9.66:1**; on surface **8.45:1**; bg-deep text on amber button **10.73:1** |
| `--brass` | `#FFC857` | Gold accents, required badge, pulley, spool | on bg-panel **11.08:1** |
| `--teal` | `#4FD8C4` | Power flow, Up badge, teal focus/positive cues | on bg-panel **9.70:1**; `#14100E` on teal **10.77:1** |
| `--coral` | `#FF8A73` | Rope hooks, Down badge (gentle), secondary action rim | on bg-panel **7.41:1**; `#14100E` on coral **8.23:1** |
| `--success` | `#6EE7A8` | Complete states, check accents | on bg-panel **11.08:1** |
| `--focus-ring` | `#9FE8FF` | Keyboard/focus outline, selected focus | on bg-deep **13.93:1**; always paired with 3 px width + outer glow or static outline |
| `--selected` | `#FFE29A` | Selection ring / selected tab seam text accent | used with brackets ring + label |
| `--pressed` | `#C77A2E` | Primary pressed fill | bg-deep text on pressed **5.63:1** (≥4.5:1) |
| `--disabled-fill` | `#4A413B` | Disabled button fill, hatch base | paired with 20% hatch + disabled text/icon |
| `--scrim` | `#14100E` @ 60% | Modal/pause/story backdrop | Content panels keep ≥13:1 text contrast |
| `--high-contrast text` | `#FFFFFF` on `#000000` panels (`#000000` border 3 px) | High Contrast mode | 21:1 text; 21:1 boundaries; no gradients/glow/grain |

**Colour-blind-safe mode (toggle):** amber→`#F0E442` (12.89:1 on bg-panel), brass→`#E69F00`, teal→`#56B4E9` (7.39:1), coral→`#D55E00` (4.41:1; always with glyph/label), success→`#009E73` (4.98:1), selected→`#FFF2B2` (15.09:1). Shape/glyph/label backups are mandatory in both modes: up/down arrows + ring style; required star ring; optional dashed ring; pulley kit = two grooved wheels; weight = burlap bag + numeral; rope = hemp knot/chevron; link = Out gold ring + In cyan ring + arrow chevron; structures = distinct silhouettes for all 8 kinds. Never rely on colour alone.

### 5.2 Chapter palettes (scene and chapter cards; same hexes in `art-assets.md`)

| Chapter | Far | Mid | Near | Accent 1 | Accent 2 | Light/glow | Mood |
|---|---|---|---|---|---|---|---|
| `CHP-01` The Bottom Floor | `#1E1B2E` | `#332B4A` | `#3E3557` | `#FFB454` amber | `#FF8A73` warm copper | `#FFE3B0` | Cosy boiler-works, warm lamps in deep slate-violet |
| `CHP-02` The Hanging Districts | `#222631` | `#3A4356` | `#48546B` | `#4FD8C4` teal | `#FFB454` lantern amber | `#C9F7EE` | Friendly lantern-lit hanging street at twilight |
| `CHP-03` The Great Mechanism | `#141A30` | `#2C3A5C` | `#3C4F7A` | `#FFC857` gold | `#4FD8C4` power teal | `#FFF0C2` | Awed focus, colossal brass gears and blue depths |
| `CHP-04` The Control Spire | `#1D2040` | `#343A72` | `#4A4C8F` | `#FF8A73` coral | `#FFD166` dawn gold | `#FFE9D6` | Luminous, tender, vast; decision at the crown |

All chapter text panels sit on `--bg-panel`/`--surface` (not on art) to keep text contrast ≥8:1. Light accents are reserved for highlights, never small text on light fills.

### 5.3 Typography, spacing, radii, elevation

| Token | Value |
|---|---|
| Display / title font | `AST-FONT-001` Fredoka (Medium 500 / SemiBold 600); tabular lining numerals for weight labels 1–8, power values, step counters |
| Body / UI font | `AST-FONT-002` Nunito Sans (Regular 400 / SemiBold 600); body-L 28 / body 24 / small 20 / caption 18 px at 1080p |
| Text size setting | 100% / 125% / 150% (defaults 100%; also follows OS Dynamic Type where exposed and maps to nearest step); text wraps, never ellipsizes essential labels |
| Spacing scale | 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 px; default panel padding 24 px, card padding 32 px, touch gap 16 px |
| Radii | small 12 px (chips/tags), medium 20 px (buttons/cards), large 32 px (panels/modal), pill 999 px (toggles/toasts) |
| Border | 2 px `--border` default; 3 px focus ring + 2 px outer glow; 4 px for High Contrast |
| Motion durations | ≤80 ms press, 120–160 ms hover/focus/release, 180 ms popups, 240 ms screens, 360–520 ms reward beats, 900–1800 ms payoffs; no essential state conveyed only by motion |

---

## 6. Component state matrix

| Component | Default | Pressed / active | Hover / focus | Disabled | Selected / toggled | Motion IDs |
|---|---|---|---|---|---|---|
| Primary button (`AST-UI-001`) | Amber-brass gradient, 10 px bevel, dark `#201B19` label | Visual child down 10 px, fill darker (`--pressed`), shadow E0 | 2 px lift + brighter rim; 3 px `#9FE8FF` focus ring when keyboard-focused | Desaturated + 20% hatch, lock/slash tooltip; no glow | n/a | `ANM-UI-001..008`, `ANM-UI-018` |
| Secondary button (`AST-UI-002`) | Slate `#34405E→#232C42` gradient, 8 px bevel, cream label | Down 8 px, fill darker, shadow E0 | 2 px lift + rim brighten; focus ring | Desaturated + hatch | n/a | same |
| Icon / tool button (`AST-UI-003`, `004`, `007`) | Rounded-square plate, 8 px bevel, cream glyph; Detach has coral rim, Rewind teal rim | Down 8 px, rim darker, glyph dimmed 20% | 2 px lift + glyph glow; focus ring | 45% desaturated, hatch, tooltip reason | n/a | same |
| Engage Brake (`AST-UI-005`) | 176 px round-corner plate, lever arm up, amber knob bright, soft E2 shadow | Lever down 12 px, knob darker gold, plate compressed, shadow E0–E1 | Lever highlight lifts 2 px + rim glow; focus ring | Lever locked mid, desaturated + hatch, tooltip "Brake is busy" | n/a | `ANM-OBJ-034`, `ANM-UI-003/004`, `ANM-CHAR-003` |
| Speed chip (`AST-UI-006`) | x1: 1 lit amber pip + 2 dim; cycles ×1→×2→×4 | Press down 8 px | 2 px lift, focus ring | hidden while result chip holds | x2 = 2 lit; x4 = 3 lit bright | `ANM-UI-003/004`, `ANM-UI-016` |
| Toggle (`AST-UI-008`) | Off: slate track, knob left, empty glyph | Knob slides 48 px, track recolours 140 ms | Focus ring, rim glow | Desaturated + hatch | On: amber track, knob right, check glyph | `ANM-UI-009` |
| Tabs (`AST-UI-009`) | Slate tab, 36 px radius top | Selected rises 4 px + teal top seam | Focus ring | Disabled tab desaturated, tooltip "Locked" | Selected tab raised with teal seam + label | `ANM-UI-010` |
| Cards/popups/panels (`AST-UI-010/011/014`) | Gradient + bevel + E2/E3 shadow | n/a | Focusable cards get focus ring; hover lifts 2 px | n/a | Selected card (Final Choice/hub) gets amber selection brackets + rim | `ANM-UI-011/012/021/029` |
| Rig tray (`AST-UI-023`) | Iron-oak rail with sockets; empty sockets dim, filled show item | Item lifts when picked; tray lifts 10 px on place/recall | Focus ring on socket; tooltip item name + mass/effect | Empty socket dim with dashed rim | Picked-up item socket glows amber with "in hand" label | `ANM-UI-019`, `ANM-OBJ-002/004` |
| Hub frame (`AST-OBJ-004`) | Idle octagon, gauge needle, slots visible | Powered: teal power ring + gear turn; Engaged: gears lit | Compatible port/slot highlighted when items/ropes selected; focus ring | n/a | Selected hub (for link/keyboard) gets amber brackets ring | `ANM-OBJ-009/010/011/017/018`, `ANM-VFX-015` |
| Basket slot (`AST-OBJ-005`) | Dim empty pan + empty circle | Loaded: pan dips, bag appears, warmth | Compatible highlight when weight in hand; focus ring | Full: not disabled, shows rejection nudge on wrong drop | Selected slot gets brackets ring | `ANM-OBJ-006/012` |
| Pulley slot (`AST-OBJ-006`) | Dim round socket, no glow | Filled: bright rim, kit spins, ratio pip lights | Compatible highlight when kit in hand | Full slot rejects wrong drop with tooltip | Selected slot brackets ring | `ANM-OBJ-008/013` |
| Drive port (`AST-OBJ-007`) | Coral-rimmed open cleat | Linked: rope knot + coral glow | Highlighted when structure selected; focus ring | No locked state (hub ports are never locked; occupancy shows other structure's rope) | Selected port brackets ring | `ANM-OBJ-014/015/016` |
| Structure (`AST-OBJ-012..019`) | Lowered/dim state at room start/after rewind | Raised when funded; soft glow + active details | Hover lifts 2 px outline glow; focus ring; selected shows rope plug + compatible ports | Locked-hub rope shows fixed badge, Detach disabled with "This rope is fixed here." | Selected structure brackets ring | `ANM-OBJ-019..026`, `ANM-OBJ-033` |
| Consequence Ledger row (`AST-OBJ-010`) | Icon + name + demand + badge; optional row dashed | After Engage: Up badge ticks teal, Down badge coral pulse | Row highlights matching structure on hover/focus | n/a | Selected row = select structure; Ledger scroll if >4 rows | `ANM-OBJ-033`, `ANM-VFX-010` |
| Result chip (`AST-UI-025`) | Incomplete: slate + magnifier; Consequence: soft coral + tipped-garden; Complete: amber-teal + gear-check; Clean: gold-teal + star-gear | n/a | n/a | n/a | n/a | `ANM-UI-025`, `ANM-VFX-005/006` |
| Story Skip chip | Hidden until 0.5 s; then small secondary pill "Skip" | Press down 8 px | Focus ring | hidden | n/a | `ANM-TUT-005` style pulse, `ANM-UI-002..004` |

---

## 7. `SCR-PLAY-02` Rig Board — zones, states and copy

### 7.1 Layout zones

1. **Top HUD (96 px):** Back-to-map icon (only via Pause; top-left is Pause icon), room chip `LVL-CC-RR · Room Title`, **Goal strip** listing each required structure's icon + short name + demand (e.g., "Lift 5 · Homes 3 · Garden 2"), current tier stars (small, cosmetic), Pause icon, Hint bulb. Goal strip uses icons + text, never colour alone.
2. **Power step track (`AST-UI-024`, 72 px) above the board:** 16 notch cells used as progress/step segments: while editing, cells rest at `Edit`; on Engage the track shows steps: `Edit` → per hub in chain order (`H1`, link as `→`, `H2`, …) → `Structures`; pips fill as each resolves; current step glows amber; complete shows gear-check. No numbers baked; engine labels current step text ("Resolving H1…", "Raising Garden…"). Under reduced motion pips advance instantly.
3. **Board lane (1440×864, 20×12 at 72 px):** backgrounds from chapter ENV layers, calm lane; board cells hold hubs, structures, Kip start marker (decorative, at `kip` cell) and Exit marker at `exit` cell; hubs are drawn at their spec cells (224 px source rendered 144 px ≈ 2 cells; sockets/pans arranged around each hub); each structure at its anchor cell (source 192–320 px rendered 128–192 px; bottom-centre pivot; rises `upCells × 72 px`). Ropes are drawn as crisp bezier/elbow lines from structure hook to hub drive port, colored hemp with coral plug; transfer links as amber rope with tiny pulley wheels and directional chevron from Out gold ring to In cyan ring. Every entity has a selection/hover/focus bracket ring and a tooltip.
4. **Rig tray (bottom-left):** `AST-UI-023` rail with two labelled rows: "Weights" (each loose counterweight bag showing its numeral in Fredoka tabular; placed ones show empty socket) and "Pulley Kits" (each kit; placed ones show empty socket). Header text "Rig Tray — tap an item, then tap a slot." Tray items are 96×96 px; numerals ≥32 px.
5. **Consequence Ledger (right column, 416 px wide, from y 112 to 976):** title "Consequence Ledger"; subtitle "Every required structure must be up." Rows for every structure in room order (max 4): icon, name, kind word, demand badge, required/optional tag, status badge. During editing the status shows last resolved state or neutral "Waiting" (dash circle) before first Engage; after Engage it shows Up (teal arrow) or Down (coral arrow) with a one-line consequence for required-down rows by kind: lift → "Lift still waiting — Kip can't climb yet."; bridge/gate → "Path still closed."; garden → "Garden lowered — sprouts drooping."; homes → "Homes lowered — residents displaced."; pump → "Pump dry — water still rising."; workshop → "Workshop lowered — lamps dim."; signal → "Signal lowered — crown dark."; optional → "Optional — not needed to finish." The ledger never uses the word "fail".
6. **Controls cluster (right-bottom):** Engage Brake lever 176 px with label "Engage Brake" beneath; beside it Rewind button (96 px) with label "Rewind" and Speed chip; above tray the tool row: Detach rope (coral), Delete link (coral), Undo, Clear (with labels on long-press/hover and text in How to Play). In-hand status text appears above the tray: e.g., "Holding W1 (mass 3) — tap a hub basket." / "Pick a hub drive port for Footbridge's rope." / "Pick an In port to link from H1's Out." / "Tap Back to cancel."
7. **Tutorial coach layer (`SCR-TUT-01`)** and **result chip (`AST-UI-025`)** overlay the board centre-top and centre-bottom respectively without covering the tray/ledger/Engage.

### 7.2 States and transitions in `SCR-PLAY-02`

| State | HUD/track | Board | Tray | Ledger | Result chip | Controls |
|---|---|---|---|---|---|---|
| Editing (initial) | Step track at Edit; goal strip visible | Structures lowered; initialRig items/ropes/links shown; Kip idle at start | Loose items in tray | Neutral rows ("Waiting") | Hidden | All edit controls enabled; Engage enabled |
| Item in hand | Step track Edit | Compatible sockets get soft pulse + highlight ring; incompatible show tooltip on tap | Source socket glows; status text "Holding …" | — | Hidden | Cancel via Back/Esc; other edits blocked until placed |
| Structure selected | Step track Edit | Structure brackets ring; its rope tail highlighted; compatible hub drive ports pulse | — | Matching row highlighted | Hidden | Detach enabled if attached; tap compatible port attaches/redirects |
| Link in progress | Step track Edit | Source Out gold ring pulses; valid In ports pulse; invalid In ports show tooltip on tap | — | — | Hidden | Back cancels; tap In completes |
| Invalid input | unchanged | Target nudges (`ANM-VFX-014`) | — | — | — | Tooltip appears 2.5 s; no state change; no sound sting |
| Resolving | Step track runs through hubs/structures; pips fill; text "Resolving H1…" / "Sending power…" / "Raising Garden…" | Brake lever down; hub rings/gears spin in chain order; transfer beads flow; structures rise or stay lowered with badges; Kip pulls then watches | Items/ropes locked (dimmed 80%) | Rows update as each structure resolves | Hidden until final step | Edit controls disabled; Speed and Rewind and Pause active |
| Result — INCOMPLETE | Step track stops with neutral end cap | Structures at settled states; downed required structures with coral ring pulse (`ANM-VFX-010`) and badges | Still locked until auto-return | Downed required rows coral + consequence lines; up rows teal | `AST-UI-025-incomplete` or `-consequence` (if any required down); text "Not yet — still down: <names>." holds 1600 ms | Rewind active (immediate); Speed can skip chip; Pause active |
| Auto-return to Editing | Track resets to Edit; pips clear | Structures spring back down (`ANM-OBJ-035`), rig/items/ropes/links preserved | Enabled again | Rows keep last result until next Engage; status subtitle "Adjust the rig, then Engage Brake again." | Hidden | All edit controls enabled |
| Result — COMPLETE | Track ends gear-check; pips gold-teal | All required UP (optional shows actual state); Kip cheer at last structure | Locked | All required rows teal Up; optional row shows actual state/neutral | `complete` or `clean` for 900 ms → fades into vignette | Edit controls disabled; Pause disabled during vignette; Speed can accelerate vignette? Speed chip hidden; skip via tap after 0.8 s |
| World-awake vignette | Track complete | Landmark transforms (`ANM-OBJ-027..032`); camera gentle push (reduced motion static) | Hidden/faded | Faded | Hidden | Tap after 0.8 s skips to post-vignette |
| Post-vignette | — | — | — | — | — | Story beat (`SCR-PLAY-03`) if mapped; then Room Complete (`SCR-PLAY-04`) |

### 7.3 Copy strings (source English)

| Context | Copy |
|---|---|
| Room intro primary button | "Continue" |
| Goal strip label | "All required structures must be up" + per-structure icon + "<Name> · <demand>" |
| Ledger title / subtitle | "Consequence Ledger" / "Every required structure must be up." |
| Ledger statuses | "Waiting" · "Up" · "Down" · "Optional — not needed to finish." |
| Ledger consequence lines | Lift: "Lift still waiting — Kip can't climb yet." · Bridge/Gate: "Path still closed." · Garden: "Garden lowered — sprouts drooping." · Homes: "Homes lowered — residents displaced." · Pump: "Pump dry — water still rising." · Workshop: "Workshop lowered — lamps dim." · Signal: "Signal lowered — crown dark." |
| Result chip — incomplete | "Not yet — still down: <names>." |
| Result chip — consequence | "Not yet — <name> is still down. Adjust the rig and try again." |
| Result chip — complete | "Every required structure is up!" |
| Result chip — clean | "Clean Rig — every required structure up, first try!" |
| Tooltip — full basket | "That basket is full. Pick up its weight first." |
| Tooltip — full pulley slot | "No free pulley slot. Pick up a kit first." |
| Tooltip — port busy | "That port holds <Structure name>." |
| Tooltip — no free port | "No free drive port on this hub." |
| Tooltip — fixed rope | "This rope is fixed here." |
| Tooltip — cycle link | "That would loop the rope. Choose another In port." |
| Tooltip — In port linked | "That In port is already linked." |
| Tooltip — Out port linked | "That Out port already has a rope. Remove it first." |
| Tooltip — self link | "A hub can't link to itself." |
| Tooltip — no more hints | "No more hints for this rig right now." |
| Tooltip — nothing to undo | "Nothing to undo." |
| Brake disabled | "Brake is busy." |
| Step track text | "Ready to rig" · "Resolving <hub>…" · "Sending power to <hub>…" · "Raising <name>…" · "Still down: <names>" · "All up!" |
| Ribbon | "World awake — <Landmark name>" |
| Room Complete stats | "Rig edits: N" · "Engages: N" · "Hints: N" · "Clears: N" · "Time: mm:ss" (truthful counters only; no score) |
| Star explanation | "3★ Clean Rig: no hints, no Clears, one Engage" |

---

## 8. Tutorial prompts `TUT-001..015` (first 10 rooms)

Coach bubble (`AST-UI-029`) appears near the target (never covering the tray/Engage), with highlight ring (`AST-TUT-003`), hand tap (`AST-TUT-001`) or arrow (`AST-TUT-002`), text ≤80 chars, and a Skip chip after 0.5 s. Prompts are non-modal, never block Pause or edits, update/finish when the taught action is done, mark seen in save, and can be replayed from `SCR-SYS-06`. Wrong input during a prompt nudges the bubble (`ANM-TUT-004`) without penalty or sound sting; the prompt stays. Text source lives here (presentation) and in `levels.md` data (`TUT_TEXT`) with identical strings.

| TUT ID | Room | Exact prompt text | Character count | Highlight target / completion |
|---|---|---|---|---|
| `TUT-001` | `LVL-01-01` | "Tap a counterweight, then tap a hub basket to hang it." | 54 | Tray W1 → H1 basket; completes when W1 placed |
| `TUT-002` | `LVL-01-01` | "Tap a structure, then tap a hub port to attach its rope." | 56 | Service Lift → H1 drive port; completes when attached |
| `TUT-003` | `LVL-01-01` | "Tap Engage Brake to release the counterweights." | 47 | Engage Brake; completes on Engage (or on COMPLETE if player engages first) |
| `TUT-004` | `LVL-01-02` | "A Pulley Kit multiplies a hub's lifting power." | 46 | Tray K1 → H1 pulley slot; completes when placed |
| `TUT-005` | `LVL-01-03` | "A hub raises the lightest loads first; lift both to keep everyone safe." | 71 | H1 pulley slot (next step after an INCOMPLETE or from start); completes on first COMPLETE |
| `TUT-006` | `LVL-01-04` | "Link a hub's gold Out port to a cyan In port to share spare power." | 66 | H1 Out → H2 In; completes when link created |
| `TUT-007` | `LVL-01-05` | "Tap a structure to move its rope to a different hub." | 52 | Structure rope plug; completes on attach or after first COMPLETE |
| `TUT-008` | `LVL-01-06` | "Spare power flows on at half strength through each link." | 56 | H2 In port; completes after Engage or link created |
| `TUT-009` | `LVL-02-01` | "Weights and kits can be moved between hubs any time before Engage." | 66 | Tray/H1 pulley slot; completes on kit placement or Engage |
| `TUT-010` | `LVL-02-02` | "A hub with two ropes raises the lighter load; add power for both." | 65 | H1 pulley slot; completes on first COMPLETE |
| `TUT-011` | `LVL-02-03` | "Homes and gardens count as surely as lifts: keep every required structure up." | 77 | Ledger Homes row; completes on first COMPLETE |
| `TUT-012` | `LVL-02-04` | "Watch the Consequence Ledger: downed residents are named there." | 63 | Ledger panel; completes after first Engage or COMPLETE |
| `TUT-013` | `LVL-03-01` | "A heavy counterweight and a Pulley Kit can feed a whole second hub." | 67 | Tray W1 → H1 basket; completes when link + H2 attach done or COMPLETE |
| `TUT-014` | `LVL-03-03` | "Chains halve spare power at every link; plan the order." | 55 | H2→H3 Out/In ports; completes when H2→H3 link exists or COMPLETE |
| `TUT-015` | `LVL-04-01` | "Every required structure must be up when the brake releases." | 60 | Goal strip / Engage; completes on first COMPLETE |

**Tutorial rules:** each prompt's target ring is driven by the control it teaches (not by the solver answer, except `TUT-005/010/011/015` which point at a generic concept target such as the pulley slot, ledger row or goal strip). Prompts never auto-apply an edit and never open Purchase/Share/Rate UI. In `LVL-01-01` prompts 001→002→003 sequence; if the player performs a later action first, the earlier prompt closes as done. Reduced motion replaces hand/arrow animation with static sprites (`ANM-TUT-001..006`). Audio: `SFX-TUT-001` appear, `SFX-TUT-002` complete.

---

## 9. Overlays, dialogs, toasts and copy

| Surface | Trigger | Layout & actions | Copy (source English) | Rules |
|---|---|---|---|---|
| Pause (`SCR-SYS-01`) | Pause icon / Esc in editing/resolving | Modal popup `AST-UI-011` centred; title "Paused"; buttons: Resume (primary), Restart Room, Settings, How to Play, Back to Map, Main Menu | "Take your time — nothing moves while paused." | Ambient/animations pause; music ducks −6 dB; Restart Room resets rig to initial after confirm only if edited? Restart always confirms ("Restart this room? Your rig will go back to how it started." Restart / Stay); Back to Map/Main Menu confirm only if rig edited |
| Leave/Restart confirm (`SCR-SYS-05`) | Destructive nav with unsaved rig edits | Small popup; primary = Stay (safe), secondary = Leave/Restart (coral outline, not red alarm) | "Leave this room? Your rig changes in this room will be reset." / "Restart this room? Your rig will go back to how it started." | No progress loss for completed rooms; buttons ≥96 px |
| Reset Progress (`SCR-SYS-03`/`SCR-SYS-05`) | Settings → Reset Progress | Two-step confirm: explanation + "Reset All Progress" (coral outline) / "Keep My Progress" | "Reset all progress? Stars, story beats, landmarks and settings return to new-game defaults. This can't be undone." | Default focus on Keep; analytics consent is preserved separately (must be changed in its own toggle) |
| Consent (`SCR-SYS-03`) | Settings privacy section (first launch never blocks on a consent wall) | Toggle "Share anonymous play analytics" default Off; short description + link to Privacy | "Optional. Sends anonymous puzzle-progress events (no text, names, ads or personal data). Off by default; the game is fully playable either way." / "You can turn this off anytime; turning it off deletes unsent events." | Accept and decline equal effort (one tap); no pre-ticked; withdrawal confirm copy "Turn off analytics? Unsent events will be deleted. Your game progress is not affected." |
| Story overlay (`SCR-PLAY-03`) | Beat trigger | Lower-third plate; speaker medallion + name; 2-line text; "Tap to continue"; Skip chip after 0.5 s | Content from `narrative.md` `STB-001..035` | No auto-advance by default; Skip marks seen; Pause unavailable during beat until skip |
| Room Complete (`SCR-PLAY-04`) | After vignette/beat | Card `AST-UI-014`: emblem/seal, "Room Complete", landmark name + "World awake", truthful stats, stars with rule caption, optional Clean Rig chip, buttons Next Room (primary), Replay, Back to Map | "World awake — <Landmark name>" / "Story beat saved to Journal" / "3★ Clean Rig: no hints, no Clears, one Engage" | Replay resets rig to initial; stars best kept; Next Room auto-focused for keyboard after 600 ms |
| Companion Card (`SCR-PLAY-05`) | Pim/Bram join | Card with ribbon + medallion + name/role + one line + "Hangs out in: <places>"; Continue (primary), View in Journal | Pim: "Pim the Lamplighter — keeps every window lit and every neighbour counted." · Bram: "Bram the Garden-Keeper — knows that balance is long care, not equal shares." | Continue always visible; card replayable in Journal Friends; no choice/decline |
| Final Choice (`SCR-PLAY-06`) | After LVL-04-06 + STB-032/033 | Two equal cards side by side (`AST-UI-028-open` left, `-hold` right), title + 2-line description + "Select" state; Confirm button disabled until one selected; "Not yet" secondary; Steward medallion + prompt line; no timer | Card titles: "OPEN THE CROWN" / "KEEP THE BALANCE"; descriptions: "Release the Great Mechanism. The Cradled rises gently and the tower rides a new balance into the clearing dawn." / "Keep the Great Mechanism sealed. The tower stays a sheltered, lantern-lit refuge and the Cradled sleeps on undisturbed."; Prompt: "Both are yours to carry. Take all the time you need."; Confirm label: "Confirm: Open the Crown" / "Confirm: Keep the Balance" after selection; secondary: "Not yet" | Equal geometry, same font sizes, matching description length (within ±2 words; copy QA `TC-PRG-004`), no default focus on either card (focus on prompt/Not yet), Confirm requires explicit selection; Not yet returns to room complete board; choice not saved as "correct" |
| Epilogue (`SCR-PLAY-07`) | Confirm | Full-screen vista illustration + ending title + 2 lines (`STB-034`/`035`) + buttons Continue (primary), View the other ending (secondary); ending music; no stats/score | Titles: "The City That Let the Sky In" / "The City That Held the Sky" | Continue visible at 1.8 s (appears with fade, reachable by keyboard sooner? focus moves after reveal); View other returns to `SCR-PLAY-06` with both options equal |
| System dialogs (`SCR-SYS-05`) | Corrupt save / room load error / quit | Popup, clear title, 2 buttons max | Corrupt: "We couldn't read your saved progress." + "Start Fresh" / "Restore Backup" (if available) / "Retry"; Room load error: "This room couldn't load." + "Try Again" / "Back to Map"; Quit: "Quit Counterweight Escape?" / "Quit" / "Stay" | Never raw codes; technical details only in a copyable "Details" for support, no PII; primary = safe/retry |
| Toast (`AST-UI-012`) | Auto-assist nudge, saved-to-journal, consent change, hint notice | Top-centre pill, max 2 stacked, 2.4 s | "Need a nudge? Tap Hint." · "Saved to Journal" · "Analytics turned off." | Never modal, never over the tray/ledger, max 1 auto-assist toast per 5 min |

**Error/empty/loading states:** Tower Map before any progress shows only LVL-01-01 ready, rest locked, with chapter 1 region blueprint; Journal empty tabs show a gentle one-line placeholder ("Keep climbing to fill these pages."); Loading between screens uses `SCR-BOOT-01` spinner only if >150 ms; all async loads (none network-required) show Retry/Back; zero-network gameplay is always available.

---

## 10. Settings, How to Play, Credits

- **`SCR-SYS-02` Audio & Haptics:** Master, Music, SFX, UI, Character motif sliders 0–100% in 5% steps (defaults Master 100, Music 80, SFX 90, UI 80, Characters 90 — `ASM`, map to mixer dB); toggles Sound (master mute), Music (mute), Haptics (default Off); Reset to Defaults; Back. Sliders and toggles apply instantly (sample tick on release).
- **`SCR-SYS-03` Accessibility & Motion:** Text Size (100 / 125 / 150% / System); High Contrast (Off); Colour-blind-safe palette (Off); Reduced Motion (Off); Tutorial prompts (On); Auto-assist nudges (On); Default engage speed (×1 / ×2 / ×4; default ×1); Analytics consent (Off, default); Language (English; other languages disabled with "More languages coming" only if actually planned — otherwise hide entirely); Replay Tutorials; Reset Progress; Reset to Defaults; Back. Each setting has a one-line plain explanation and a live preview card (`AST-UI-027` sample card with sample badge/button/structure) so the effect is visible before leaving. Persist immediately.
- **`SCR-SYS-06` How to Play & Rig Guide:** tabs **Basics** (read the board: hubs, baskets, weights, pulley kits, drive ports, structures, Engage; goal line), **Power & Trade** (power = weight × ratio + incoming; lightest first; surplus/2; chain example; port limits; optional structures), **Controls** (CTRL-01..14 with touch + keyboard; Undo/Clear/Rewind/Reset; hint tiers), **Legend card** (`AST-UI-032` full illustration + text list); buttons Replay Tutorials (restarts TUT prompts in first 10 rooms on replay visits), Back. Accessible from first-room tutorial link "How to Play" as small secondary.
- **`SCR-SYS-07` Credits, Licences & Privacy:** "Counterweight Escape — The City That Pulled the Sky"; "Designed and built by WaterWheelSite"; fonts "Fredoka — SIL Open Font License 1.1" and "Nunito Sans — SIL Open Font License 1.1" with licence text; "All art, music and sound are original project-owned."; privacy summary ("We collect no personal data. Optional anonymous analytics are off by default and can be changed in Settings.") + Privacy Policy link + Analytics settings shortcut; age rating line; version/build number; Back. No external link opens automatically; links open system browser with confirm tooltip.

---

## 11. Acceptance checklist (UI and Screens module)

- [x] 19 screens inventoried with ID, purpose, entry, primary actions (≤4), exit/back and key assets; all screen IDs resolve in `registers/id-registry.md`.
- [x] Navigation, back stack, focus ring/order, debounce (200 ms), single primary action, safe areas, landscape orientation and resize rules specified.
- [x] Layout tokens for 1080p, 1440×1080, 2560×1080; minimum 96×96 px (48 dp) targets; 7 concrete 150 % text layout cases; no essential text below 18 px.
- [x] 2.5D look value table for UI (perspective, light 45°, bevel, shadows, depth layers, textures, states, reduced motion) with tokens repeated from `art-assets.md` and `asset-engine.md`.
- [x] Core palette, computed contrast ratios (text ≥4.5:1, boundaries ≥3:1), chapter palettes, typography (OFL fonts, tabular numerals), spacing/radii/border/motion tokens, colour-blind-safe and high-contrast palettes.
- [x] Component state matrix with default/pressed/hover/focus/disabled/selected and motion IDs; colour never the only signal.
- [x] `SCR-PLAY-02` zones, all states (editing, item in hand, structure selected, link in progress, invalid, resolving, result INCOMPLETE/COMPLETE, auto-return, vignette) and copy strings defined; Consequence Ledger presents gentle required-structure diagnostics, never a fail state.
- [x] 15 tutorial prompts `TUT-001..015` with exact ≤80-char text, rooms, targets, completion and skip/replay rules.
- [x] Overlays/dialogs/toasts copy and rules: Pause, leave/restart confirm, reset progress, consent (default off, equal effort), story, Room Complete, Companion Card, Final Choice (equal cards, no default, deferrable), Epilogue, errors; no purchase/ads/rate-us prompts.
- [x] Settings (Audio & Haptics; Accessibility & Motion), How to Play/Rig Guide, Credits/Licences/Privacy specified with defaults and persistence.
- [x] Every value is `ASM` where not derived from hexes; no claim of Unity layout, device rendering, 150% verification or screen-reader pass; those remain `HOLD`.

**Compliance note:** This file owns UI layout, tokens, copy for UI surfaces and screen flow. Rule logic and controls belong to `mechanics.md`; story text to `narrative.md`; animation/audio IDs to `animation-audio.md`; art assets to `art-assets.md` / `asset-engine.md`; accessibility details to `accessibility-localization.md`.
