# Technical Plan — Counterweight Escape — The City That Pulled the Sky

Owner of: engine/stack decisions, Unity architecture, deterministic rig domain port, data/solver/save formats, scene/prefab/asset-loading structure, performance budgets, build/CI and milestone plan. Game rules are owned by `mechanics.md`; room data schema by `levels.md`; art/audio budgets by `art-assets.md`/`animation-audio.md`; accessibility requirements by `accessibility-localization.md`; QA cases by `test-notes.md`; release checklist by `release-legal.md`.

Evidence labels follow `SKILL.md`. The repository is empty at package creation, so **no Unity project exists yet**; every architecture item below is a design target, not a verified implementation. Tests and budgets are `HOLD` until M0/M1 builds exist. Stack choices are `ASM-006` / `DEC-019` defaults to confirm in `OQ-001`/`OQ-003`.

---

## 1. Stack and targets

| Area | Choice | Notes / `ASM` |
|---|---|---|
| Engine | **Unity 6 LTS** with URP 2D Renderer (2D lights optional; lighting mostly painted, soft shadows in sprites) | Confirm exact LTS patch at M0; no 3D gameplay meshes (`ASM-013`) |
| Language | C# 9+ (Unity LTS defaults), IL2CPP release builds; Nullable reference types enabled in assembly definitions where supported | Strict analyzers; no unsafe code unless profiling proves need |
| Packages | Input System (touch/mouse/keyboard/gamepad-focus), TextMeshPro (or UI Toolkit if adopted for menus, gameplay UI stays uGUI/Canvas), Addressables or chapter asset bundles, Unity Localization (English; structure ready for more), Unity Test Framework (EditMode + PlayMode) | Minimize packages; no analytics/ad SDKs in base build; version-lock `manifest.json` |
| Render target | Mobile landscape Android/iOS first; desktop Windows/macOS secondary (Steam) | `ASM-002`, `OQ-001` |
| Android specifics | Target SDK per current Google Play requirement (`POL-002` — verify at build; record in policy register), AAB, ARM64, IL2CPP, minSdk validated against device matrix; target 60 FPS, 30 FPS floor | No ad/analytics SDKs |
| iOS specifics | Xcode project generated, App Store privacy manifest + privacy details (`POL-006`), no ATT prompt needed (no tracking) | Verify current Apple review guidelines (`POL-003`) at build |
| Desktop | Windows x64 + macOS universal (Intel/Apple Silicon) standalone, Steam wrapper optional | Steam features (achievements/cloud) **not planned**; offline only |
| Orientation | Mobile landscape locked (left/right); tablet/desktop resize supported | See `screens-and-ui.md` §2 |
| Network | **None required.** Optional consent-gated analytics transport only (`analytics-privacy.md`) | Game 100% offline-playable |

---

## 2. Architecture (layers and responsibilities)

```text
[Boot scene] → [AppFlow state machine] → [UI screens (SCR-*)] ↔ [Gameplay presenter (SCR-PLAY-02)]
                                                  │                        │
                                           [AudioService]          [RigBoardView] [RigTrayView] [LedgerView]
                                                  │                        │
                                           [SaveService]            [RigEngine (pure C#, no UnityEngine)]
                                                  │                        │
                                           [AnalyticsService]       [SolverService (BFS hints)]
                                                  │                        │
                                           [AccessibilityService]   [RoomRepository (JSON → RoomDef)]
```

| Assembly (asmdef) | Responsibility | Rules |
|---|---|---|
| `CW.Domain` | `RigEngine`, `RoomDef`, `RigState`, `EvaluationResult`, `EditOp`, `RigCanonicalizer`, `Solver` (BFS hints) | Pure C#, no `UnityEngine` references; all integer math; unit-testable in EditMode; the single source of rule truth matching `cw_core.py` `cw_v1` |
| `CW.Data` | JSON DTOs, validation, `RoomRepository` loading `rooms_ch1_ch2.json`/`rooms_ch3_ch4.json`, content checksum | Loads at boot into memory; schema version checked; invalid room throws typed error to `SCR-SYS-05` |
| `CW.App` | `AppFlow` state machine (Boot/Menu/Map/Journal/RoomIntro/Game/Story/Complete/Companion/FinalChoice/Epilogue/Chapter/Pause/Settings/Dialogs), scene/overlay routing, focus stack | Explicit states and transitions per `mechanics.md` §5 and `screens-and-ui.md` §2; no coroutine spaghetti; cancellable async loads |
| `CW.Presentation` | `RigBoardView` (board cells, hubs, slots, structures, ropes, links, selection/hover/focus), `RigTrayView`, `LedgerView`, `StoryView`, `VignetteView`, animation drivers (`TweenRunner`, `ParticlePool`), step track | Reads `RigState` snapshots and `EvaluationResult`; never computes rules itself; all animations event-driven and cancellable/reversible |
| `CW.UI` | Screen controllers for the 19 `SCR-*` screens, settings, dialogs, toasts, tooltips, focus ring, text scaling | Uses theme tokens (`Theme.uss`/ScriptableObject); supports 150 % text cases; screen-reader label provider |
| `CW.Audio` | `AudioService` (music layers, ducking, SFX pool, voice limit 24, haptics abstraction), `MusicDirector` | Sound/music/haptics toggles honoured; focus/background lifecycle; no audio in background |
| `CW.Services` | `SaveService`, `AnalyticsService` (consent-gated), `AccessibilityService`, `LocalizationService`, `PlatformBridge` | Save atomic write/backup; analytics default off; no PII |
| `CW.Tests.EditMode` | Domain tests mirroring `test-notes.md` `TC-GP-*`, `TC-DAT-*`; solver parity against fixture JSON | Runs in CI on every commit |
| `CW.Tests.PlayMode` | Flow/UI/save/audio/animation/accessibility tests | Device/editor matrix in CI nightly |

**Event flow on Engage:** `RigBoardView` captures canonical `RigState` → `RigEngine.Evaluate(room, rig)` returns `EvaluationResult` (pure, synchronous, microseconds) → `GameFlowController` builds a **resolve timeline** (ordered hub events, structure raise/down events, result) → `RigBoardView`/`AudioService`/`HapticsService` play in sync → `SaveService` records completion/stars on COMPLETE. **No rule code lives in views.**

---

## 3. Deterministic domain model (C# port of `cw_core.py`)

### 3.1 Canonical state

```csharp
public sealed record RigState(
    WeightId?[][] WeightsAt,     // per hub, length = hub.baskets
    bool[][] PulleysAt,          // per hub, length = hub.pulleys (kit slots filled)
    HubId?[] StructureHub,       // per non-locked structure, hub id or null
    (HubId From, HubId To)[] Links); // sorted; at most one out/in per hub; acyclic
```

### 3.2 Evaluate (exact integer rules, matches `mechanics.md` §3)

```csharp
EvaluationResult Evaluate(RoomDef room, RigState rig) {
    ValidateLinks(rig.Links); // no self, out<=1, in<=1, acyclic; else Invalid
    var incoming = ZeroForAllHubs();
    var states = new Dictionary<StructureId, bool>(); // all false initially
    foreach (var hub in ChainHeadsThenTails(room, rig.Links)) {
        int weightSum = SumMass(room, rig.WeightsAt[hub]);
        int ratio = 1 + CountFilled(rig.PulleysAt[hub]);
        int available = weightSum * ratio + incoming[hub];
        int remaining = available;
        foreach (var s in AttachedStructures(room, rig, hub)
                     .OrderBy(s => s.Demand).ThenBy(s => s.Id)) {
            if (remaining >= s.Demand) { states[s.Id] = true; remaining -= s.Demand; }
            else break;
        }
        int surplus = remaining;
        if (OutLink(rig.Links, hub) is To) incoming[To] = surplus / 2;
        // record hub detail for diagnostics/UI
    }
    bool complete = room.Structures.Where(s => s.Required).All(s => states[s.Id]);
    var downedRequired = room.Structures.Where(s => s.Required && !states[s.Id]).Select(s => s.Id).ToList();
    return new EvaluationResult(complete, states, downedRequired, hubDetails);
}
```

- **Integer only** (`int` sufficient: max weight sum 12 × ratio 3 + incoming ≤ ~100). No floats, no `UnityEngine.Random`, no time, no culture-dependent sorting (ordinal ID compare). Stable sort by `(Demand, Id)`.
- **Link validation:** same rules as `cw_core.py`; invalid link cannot exist in UI state because edits are validated on entry (`TryApplyEdit`), but Evaluate re-validates defensively and returns `Invalid` for tests/imports.
- **Edit operations (`EditOp`)** match JSON action strings: `place_weight(W,hub,slot)`, `remove_weight(W)`, `move_weight(W,hub,slot)`, `place_pulley(hub,slot)`, `remove_pulley(hub,slot)`, `move_pulley(fromHub,fromSlot,toHub,toSlot)`, `attach_structure(S,hub)`, `detach_structure(S)`, `set_link(fromHub,toHub)`, `remove_link(fromHub)`. `TryApplyEdit(room, rig, op, out newRig, out reason)` enforces slot/port/link constraints and returns typed reason codes used for tooltips and `ANL-009` (`basket_full`, `pulley_slot_full`, `no_free_kit_slot`, `port_busy`, `no_free_port`, `fixed_rope`, `out_linked`, `in_linked`, `self_link`, `cycle_link`, `nothing_to_undo`, `nothing_to_detach`, `locked_target`).
- **Port-apply logic:** selecting a structure then a free drive port either attaches (if detached) or redirects (if attached elsewhere) in one op; attaching to a port occupied by another structure returns `port_busy` with the occupant ID.

### 3.3 Solver / Tier-3 hint adapter

- C# port of `cw_core.Room.solve`: BFS over single `EditOp`s from the current rig; deterministic neighbour order (weights place/remove/move, pulleys place/remove/move, structures attach/detach/redirect, links set/remove); cap **500,000 evaluated rigs** per hint request; visited set on canonical `RigState`.
- Provides `TryFindNextEdit(room, currentRig, out EditOp next, out int remainingSteps)`. Tiers 1–2 are authored room data (`hints.tier1/tier2`). Tier 3 displays/calls the solver on a background thread or cached main-thread budget: worst design-time case (`LVL-04-06` at 5 edits from initial) evaluated 10,770 rigs in 0.26 s in Python; C# should be faster; if a device budget >50 ms is required, precompute **next-edit lookup tables** per room from the design-time solver and ship them in room JSON as fallback (`hintTables`), while still exposing the solver for QA. Acceptance: for every room and every reachable rig within 5 edits of solution, solver result is a valid edit and applying it strictly decreases remaining edit distance (`TC-GP-022/023`).
- No runtime AI, no ML, no network solver. Solver is pure and testable.

### 3.4 Data loader and validation

- Room JSON chunks (`data/rooms/rooms_ch1_ch2.json`, `rooms_ch3_ch4.json`) map to `RoomDef` records with `System.Text.Json` or Unity `JsonUtility` DTOs (avoid `Newtonsoft` unless needed). Validate on load: unique hub/weight/structure IDs, cell bounds (`0<=x<20, 0<=y<12`, no hub/hub or structure/hub overlap), structure anchor uniqueness, slot counts within design limits (baskets 0–2, pulleys 0–2, ports 0–2, weights 1–8 mass, structures ≤4, required≥1), every `initialRig` reference valid, every room has ≥1 required structure and at most one required `lift` kind (present in 21 rooms; absent in LVL-01-03, LVL-01-06 and LVL-02-02, whose route structures are a bridge/garden/homes), hints present (tier1, tier2, tier3 length ≥1). Validation failure → `SCR-SYS-05` room-load error with Retry/Back; logs a sanitized `ANL-030`.
- Save stores `contentVersion` and `roomId`; if content changes, room stars/story remain compatible via additive schema (no room ID renames after launch).
- **Determinism check in CI:** `CW.Domain` EditMode tests load JSON, replay every `intended.actions` from `initialRig`, assert `complete == true`, `downedRequired` empty, final rig JSON equals `intended.rig`, and BFS from `initialRig` returns the intended actions (or an equally short valid complete rig; record both) — mirrors design-time `cw_core` checks.

---

## 4. Gameplay presentation, input and performance architecture

### 4.1 Scenes and lifecycle

- **Scenes:** `Boot` (splash/loading, services init), `MainMenu` (menu, map, journal, settings, credits), `Game` (room intro card, rig board, story overlay, companion card, room complete, chapter card, final choice, epilogue overlays are UI layers inside `Game`/`MainMenu` as suited). Additive overlay scenes optional; prefer UI panels under one `AppFlow` for deterministic transitions.
- **Room load (`SCR-PLAY-01` → `SCR-PLAY-02`):** load chapter bundle/atlas if not resident (SpriteAtlas cache keyed by chapter), build board views for room spec, apply `initialRig`, hook tutorial triggers, fade in. Target ≤ **1.0 s** on mid-tier device after first chapter load (`ASM`), ≤ **2.5 s** first load of a chapter (`ASM`).
- **Memory release:** chapter atlas + ENV layers released when leaving chapter (except Kip/UI/audio shared), keeping texture memory within `art-assets.md` §5 budgets; `Resources.UnloadUnusedAssets` only at chapter transitions (not per room), profiled to avoid hitches.
- **Pause/focus:** `AppFlow` pauses resolve timeline, tween runner, ambient loops and music position on app background/focus loss; on resume restores exact state (no time-based evaluation; timeline uses unscaled delta only for UI animations, gameplay resolve time scaled by speed and pausable).

### 4.2 Rendering and object budgets

- Single main camera orthographic; world board `SortingGroup`s; UI on Screen Space Overlay (or Camera) Canvas with separate sub-canvases for animated elements (step track, result chip, toasts) to limit Canvas rebuilds; static HUD canvas separated from board canvas.
- Sprite batching via atlases (`UI_Core`, `UI_Play`, `UI_Map`, `UI_Icons`, `UI_Boot`, `UI_Help`, `MAP`, `OBJ`, `VFX`, chapter `ENV_CH*`, character sheets). Board objects use `SpriteRenderer`s (not UI Images) for world; ropes drawn with pooled `LineRenderer` (max 8 ropes + links visible, pooled 16) or prebuilt mesh strips; no per-frame mesh allocation after first use.
- Particle pools: ≤64 active normal, ≤120 during world-awake/Room Complete; confetti ≤18; hub ripples ≤12; zero runtime `Instantiate`/`Destroy` during steady-state gameplay (pre-warm per room type).
- **Draw calls target:** ≤ **120** desktop / ≤ **150** low-end mobile in `SCR-PLAY-02` steady-state (2D sprites batched); no real-time 2D lights beyond optional cheap additive sprite glows; bloom only via pre-rendered sprites (no URP post-processing bloom in gameplay).
- **Shader/texture rules:** all sprites in atlases; SpriteAtlas V2, padding 8; no per-frame material instance creation; share materials; `ASTC 6×6` (mobile) / `BC7` (desktop) for color; `ASTC 4×4` for character sheets; mipmaps off; no readable textures at runtime.

### 4.3 Performance budgets (`ASM`, measured on device matrix at M1/M4)

| Budget | Low-end mobile target (60 FPS with 30 FPS floor) | Desktop / high mobile target |
|---|---|---|
| Frame time | ≤ 16.6 ms GPU/CPU at 60 FPS; never > 33.3 ms steady-state | ≤ 16.6 ms at 1080p/1440p |
| Memory (RSS) | ≤ **220 MB** | ≤ **420 MB** |
| Texture memory | ≤ **96 MB** loaded chapter | ≤ **150 MB** |
| Audio memory | ≤ **24 MB** (music streamed compressed; SFX pool ≤12 MB) | ≤ 24 MB |
| Boot to interactive menu | ≤ **6 s** cold on low-end, ≤ 3 s on desktop | ≤ 3 s |
| First room interactive | ≤ **2.5 s** after intro Continue (chapter atlas loaded) | ≤ 1.2 s |
| Room transition (intro Continue → board) | ≤ **1.0 s** | ≤ 0.5 s |
| Resolve timeline | ≤ **2.4 s** normal speed for 3 hubs/4 structures (skip available) | same |
| GC allocations | **0 B/frame** steady-state in gameplay; no per-frame LINQ/string concat; pooled lists/events | same |
| Draw calls | ≤ **150** | ≤ **120** |
| 30-minute soak | 0 crashes, 0 leaks (memory delta ≤ 5 % after warmup), 0 stuck states | same |
| Install/download size | Android AAB download ≤ **220 MB**; iOS ≤ **260 MB** (verify store limits `POL-001/003`) | Desktop ≤ 350 MB |

### 4.4 Input architecture

- Unity Input System action map: `Pointing` (position, press, hold, scroll), `Navigate` (arrows/WASD/dpad), `Confirm` (Enter/Space/gamepad South), `Cancel` (Esc/Backspace/gamepad East), `NextFocus` (Tab/Shift+Tab), `NumberKeys 1–9`, shortcuts `Z` (undo), `C` (clear), `X` (rewind), `F` (speed; Shift+F jump), `H` (hint), `L` (link mode), `Delete/Backspace` (detach/delete), `P/Esc` (pause), `M`/`N` only in Settings.
- `InputRouter` in `CW.App` maps context (screen/state) → allowed actions; disabled controls still consume pointer so tooltips can explain why. All controls have an accessible name/description from the label provider (screen-reader hook). Pointer + keyboard share the same `EditOp` path through `CommandController` so outcomes are identical (`TC-INP-*`).
- No drag-only action: pointer drag is a shortcut for pick+place but tap-to-select + tap-to-target works; no time-based gesture, no double-tap, no long-press-only (long-press optional for tooltip only).
- Focus stack maintained per screen/overlay; `SCR-TUT-01` is non-focus-stealing.

### 4.5 Save system (REQ-024)

- **File:** `Application.persistentDataPath/cw_save_v1.json` plus `cw_save_v1.bak.json` (previous good copy); settings may share the file (single `SaveData` root) or separate `cw_settings_v1.json`; consent flag stored in save; analytics installation key only when consent enabled (separate secured field, not sensitive).
- **Schema (version 1):**
```json
{
  "schemaVersion": 1, "contentVersion": 1, "createdAt": "...", "updatedAt": "...",
  "progress": { "rooms": { "LVL-01-01": { "completed": true, "bestStars": 3, "cleanRig": true, "hintsBest": 0, "engagesBest": 1 } } },
  "story": { "seenBeats": ["STB-001"], "companions": ["pim"], "mysteriesAnswered": ["MYS-001"], "finalChoice": "OPEN", "epiloguesSeen": ["OPEN"] },
  "settings": { "masterVolume": 1.0, "musicVolume": 0.8, "sfxVolume": 0.9, "uiVolume": 0.8, "characterVolume": 0.9, "soundOn": true, "musicOn": true, "hapticsOn": false, "textSize": 100, "highContrast": false, "colourBlindPalette": false, "reducedMotion": false, "tutorialPrompts": true, "autoAssist": true, "defaultSpeed": 1, "language": "en" },
  "tutorial": { "seenPrompts": ["TUT-001"] },
  "analytics": { "enabled": false, "installKey": null },
  "lastRoom": "LVL-02-03"
}
```
- **Write policy:** atomic write (temp file → fsync → replace), keep previous file as `.bak`; write at room start (checkpoint), room complete, story beat seen, settings change, consent change, app pause; debounce settings writes 250 ms. Auto-saving never blocks UI; failure shows no modal during gameplay (queued; at Pause/exit shows non-blocking toast "Progress will be saved when storage is available." if persistent failure).
- **Load/fallback:** try main → if parse/IO error, try `.bak` → if both fail, copy corrupt files aside (`*.corrupt`) and show `SCR-SYS-05` "We couldn't read your saved progress." with Start Fresh / Restore Backup (if backup valid) / Retry; never silently wipe without confirmation if backup exists. Unknown newer `schemaVersion` → refuse to overwrite, show message.
- **Progress rules:** room unlock computed sequentially from `rooms.completed` (room N+1 unlocked iff N completed; chapter N+1 iff all 6 rooms of chapter N completed); `finalChoice` stores last confirmed choice for journal label only; both epilogues listed once seen; reset progress two-step confirm; no cloud/account sync.

---

## 5. Audio and accessibility implementation notes

- **Audio:** `AudioMixer` groups Master → Music, SFX, UI, Characters with exposed volume params mapped from settings (slider 0–100 → −80..0 dB curve, default mapping in `animation-audio.md` §3); `MusicDirector` crossfades base/melody layers and ducks −6 dB under stingers/quiet dip; `VoiceLimiter` enforces 24 voices and P1/P2/P3 stealing; `SfxPlayer` pools 24–32 `AudioSource`s with 2–3 variant clips per base ID; haptics behind `IHaptics` (no-op on unsupported, off by default).
- **Accessibility service:** `AccessibilityService` publishes current text scale, high contrast, colour-blind palette, reduced motion flags; UI subscribes and rebuilds layouts/tokens; `ReducedMotion` disables `TweenRunner` motion per `animation-audio.md` §1.4; `ScreenReader` label provider attaches to every control via platform accessibility APIs (VoiceOver/TalkBack) — label names, roles, states, hints; board entities expose structured labels ("Hub H1, weight 3, ratio 2, power 6; basket empty; pulley slot filled; two drive ports: Lift attached, empty; Out port empty, In port linked from Hub H2"). Full rules in `accessibility-localization.md`.

---

## 6. Testing, CI and device matrix

- **EditMode tests (fast, every commit):** domain rules (`TC-GP-001..024`), port of `cw_core` fixtures generated from Python for every room and rule fixture (evaluation, funding order, transfer floor, chains, cycles/ports), JSON validation (`TC-DAT-001..006`), save schema round-trip, solver next-edit table validation.
- **PlayMode tests (nightly/device):** screen flow/back/focus (`TC-UI-*`, `TC-INP-*`), tutorials (`TC-TUT-*`), save corruption/atomic writes (`TC-SAV-*`), progression/final choice (`TC-PRG-*`), audio lifecycle/loudness hooks (`TC-AUD-*`), animation timelines/reduced motion (`TC-ANI-*`), analytics consent gate (`TC-ANL-*`), accessibility (`TC-A11Y-*`), localization layout (`TC-LOC-*`).
- **Device matrix (`ASM`):** low-tier Android (e.g., 4 GB RAM, mid-2020 SoC or emulator profile), mid/high Android, iPhone SE-class (small 16:9 / notch), modern iPhone, iPad 4:3, Windows desktop 1080p/1440p, macOS Apple Silicon; plus one 21:9 desktop and one Android 20:9.
- **CI:** build scripts from `unity-publishing-pipeline` configured at M0/M4 (`CW-PIPE-01`); per-commit EditMode + static checks (asmdef dependency guard: `CW.Domain` cannot reference `UnityEngine`); nightly PlayMode + device build; release build gate `TC-BLD-001..003` (no placeholder assets, no debug/dev scenes, version/build number, licence files present, privacy manifest/data safety updated, signing profiles, store metadata). Contamination audit: no leftover `TEMP-ASSET`, no dev cheats/hidden debug menu, no test scenes in release.
- **Determinism evidence at M1:** port `cw_core` fixtures; any mismatch is a P0 (`TC-GP-001..003`, `TC-DAT-002`).

---

## 7. Milestones, team and production plan (`ASM`, 16-week baseline)

| Milestone | Duration | Deliverables | Exit gate |
|---|---|---|---|
| **M0 — Setup** | Week 1 | Repo wired to Unity 6 LTS URP 2D; asmdefs; CI EditMode; pipelines configured from `unity-publishing-pipeline`; fonts licence files; core JSON loader skeleton; theme tokens | Empty project builds to Android/iOS/desktop; EditMode runs; no P0 blockers |
| **M1 — Vertical slice / prototype** | Weeks 2–4 | `CW.Domain` evaluator + EditOps + solver port; `SCR-PLAY-02` board/tray/ledger/Engage/Rewind/Speed/Hint with `TEMP-ASSET-001..020`; 4 prototype rooms (LVL-01-01, 01-03, 01-04, 02-03); HUD, step track, result chip; save basics; tutorial coach skeleton; 5-player moderated prototype Game Test (`test-notes.md` §3) | Gate 4: prototype pass thresholds (`OQ-013`); domain tests parity 24/24 rooms using JSON |
| **M2 — Systems complete** | Weeks 5–8 | All 19 screens; full settings/accessibility/reduced motion/keyboard/screen-reader labels; story overlay, Journal, Tower Map, Companion Card, Final Choice, Epilogues, Chapter cards; audio system with placeholder→generated SFX/MUS; save corruption/backup; analytics consent module; tutorial prompts 15 | All screens navigable; save/flow/accessibility/analytics PlayMode tests pass in editor; content pipeline ready |
| **M3 — Content complete** | Weeks 9–12 | Generate/review/import 245 visual outputs + 126 SFX + 16 MUS + 7 HAP; all 24 rooms built with real art/audio/animations; 35 beats + Journal; landmarks; playtest Round 2 (15–20 target players, full game) | Feature/content complete; 0 open P0/P1; Round 2 data recorded and targets updated by DEC |
| **M4 — Polish & beta** | Weeks 13–15 | Device performance/soak pass; flash/photosensitivity frame review; 150 % text & layout audit; localization string freeze (English); store assets + 6 screenshots; closed beta on 1 Android + 1 iOS track; privacy policy and store listings; pipeline dry-run | All budgets met on matrix; 0 P0/P1; policy register re-checked; Gate 6 release checklist green |
| **M5 — Launch & 90-day** | Week 16 + 90 days | Store submission windows; launch; 90-day live content/patch plan per `release-legal.md` §6 (no live-ops events planned; bug-fix and accessibility patches only unless scope changes) | Launch criteria in `release-legal.md` §7 |

**Team roles (`ASM-015`):** Producer/designer (0.8–1 FTE) owns design, narrative text, levels, registers, playtests; Unity programmer/tech artist (1 FTE) owns domain, UI, ports, builds, performance; 2D artist/animator (1 FTE, can be contract) owns generated art review, sprite atlases, animation polish; audio composer/sound designer (contract ~0.2 FTE) owns music/SFX production and mix; shared QA/legal/account admin from WaterWheelSite. If team is solo, M2–M3 stretch ~1.5× (`RSK-013`).

**Dependencies/critical path:** M0 pipeline → M1 domain+solver parity → M1 prototype Gate 4 (parallel art prompt generation can start during M1 but placeholder-first) → M2 systems → M3 content/art import + Round 2 → M4 device/beta/legal → M5 launch. Art generation/review is the longest external pole; audio generation second. No network/backend dependency for gameplay.

---

## 8. Risks and technical mitigations

| Technical risk | Mitigation | Tests |
|---|---|---|
| C# port diverges from `cw_core` rules (funding order, halving, chains, optional) | Pure `CW.Domain` with fixture tables generated from Python; port first, UI later; CI parity on all 24 rooms and edge fixtures | `TC-GP-001..010`, `TC-DAT-002` |
| Solver hint slower on mobile than design (10,770 rigs worst case) | C# solver + precomputed next-edit lookup tables per room; cap 500k; profile on low-end; solver never blocks UI >50 ms | `TC-GP-022/023` |
| Memory/GC from 245 images + 17 sheets + audio | Chapter atlases + budgets + pooled UI/particles; 0 B/frame GC target; 30-min soak | `TC-BLD-001/002`, `TC-ANI-007` |
| Input confusion between workspace editing actions | One-command controller path for pointer+keyboard, in-hand status text, typed tooltips, 7 layout cases, test matrix `TC-INP-*` | `TC-INP-001..005`, `TC-UI-*` |
| Save corruption on kill during write | Atomic temp+replace + `.bak`, checkpoint writes at room boundaries, corrupt fallback dialog | `TC-SAV-001..006` |
| Accessibility/reduced motion missed in animations | `TweenRunner` requires a reduced-motion substitute per registered animation; PlayMode audit checks every `ANM-*` row implemented | `TC-ANI-001..008`, `TC-A11Y-*` |
| Store/legal policy drift | Policy register re-check at M4/M5; data safety matches analytics runtime | `TC-PL-*`, `TC-ANL-*` |

---

## 9. Acceptance checklist (Technical Plan module)

- [x] Engine/stack chosen (Unity 6 LTS URP 2D, C#, IL2CPP; mobile landscape + desktop) with platform, orientation, package and network assumptions labeled `ASM`.
- [x] Layered architecture with assemblies, responsibilities, data/event flow and strict rule: no rule code in views; `CW.Domain` pure C#.
- [x] Deterministic `RigEngine` port specified (canonical state, integer Evaluate pseudocode, link validation, EditOps and typed reason codes) matching `mechanics.md` and `cw_core.py`.
- [x] Solver/tier-3 hint adapter specified (BFS cap 500,000, determinism, performance fallback lookup tables, parity tests).
- [x] Data loader/validator and JSON schema mapping defined; validation failure flow to `SCR-SYS-05`.
- [x] Scene/lifecycle, room loading/unloading, pause/focus handling, rendering/atlas/pool budgets, draw calls, shader/texture rules.
- [x] Quantified performance budgets (FPS, memory, texture/audio memory, boot/room load, resolve duration, 0 B/frame GC, soak, install size) labeled `ASM` with verification plan.
- [x] Input architecture (Input System maps, focus/router, pointer+keyboard parity, no drag-only/timing inputs) and screen-reader label hooks.
- [x] Save system schema, atomic write/backup, field list, progress/unlock rules, corrupt fallback, reset and consent storage.
- [x] TDD/CI strategy, device matrix, build pipeline configure, contamination audit and milestone plan M0–M5 with exit gates and owners.
- [x] Honest status: no Unity project exists yet; all implementation, device and performance claims marked `HOLD` until builds exist.

**Compliance note:** This file owns technical architecture, budgets, milestones and CI. Rule semantics belong to `mechanics.md`; UI layout to `screens-and-ui.md`; asset budgets to `art-assets.md`; test cases to `test-notes.md`; privacy behaviour to `analytics-privacy.md`; store/legal gates to `release-legal.md`.
