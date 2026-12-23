# Analytics and Privacy — Counterweight Escape — The City That Pulled the Sky

Owner of: the 30-event analytics plan `ANL-001..030` (`GAME-ANALYTICS-01`), consent model `GAME-CONSENT-01`, data minimisation rules, event schema, local queue/withdrawal behaviour, KPI definitions, retention and privacy-policy outline. Save data is owned by `technical-plan.md`; consent UI is owned by `screens-and-ui.md` (`SCR-SYS-03`, `SCR-SYS-07`); legal/store copy is owned by `release-legal.md`.

Evidence labels follow `SKILL.md`. All thresholds, buckets and KPI targets are `ASM` starting values; there is no live telemetry, no backend and no measured result. Runtime consent tests (`TC-ANL-001..006`) are `HOLD` until a build exists. This plan exists to validate difficulty curve, rig comprehension, hint effectiveness and pacing with the smallest possible, privacy-respecting footprint.

---

## 1. Principles

1. **Consent default off.** No analytics event is created, queued or sent before the player enables optional analytics on `SCR-SYS-03`. The game is fully playable, and all progress/journal/endings work, with analytics off forever. There is no consent wall, no nag, no pre-ticked box, and declining takes the same single tap as accepting.
2. **No personal data, no accounts, no ads.** No names, email, phone, contacts, precise location, photos, microphone, camera, health data, UGC or free text. No advertising ID, no IDFA/GAID, no cross-app tracking, no ad SDK, no social login, no third-party trackers, no crash-report PII. User-facing story choice and any customer-support correspondence are never attached to analytics.
3. **Local-only pseudonymous install key.** When analytics is enabled, the client creates a random installation key (UUID v4) stored only in the local save. It is sent only with consent, never linked to an account or device advertising ID, and is deleted on withdrawal/reset progress. Session events carry a random per-launch `session_key` (not persisted) plus the installation key so return use can be measured without personal data.
4. **Minimum events, enum-only payloads.** Exactly 30 `snake_case` events (`ANL-001..030`), each with a fixed allowlist of enum/number/bucket properties. No arbitrary strings, no scene dumps, no stack traces, no free-text error messages, no player-entered content. Every property listed below is validated against the allowlist at emission; unknown keys are dropped.
5. **Honest purposes only.** Analytics is used to check whether the prototype/game is understood and fair (room first-try rates, time, hint usage, drop-off, error counts) and to prioritise polish. It is never used for ads, profiling, personalised pricing, sale to third parties, engagement pressure or re-engagement notifications. No notifications exist.
6. **Easy withdrawal.** The same toggle on `SCR-SYS-03` turns analytics off in one tap; the local queue and installation key are deleted immediately; a toast confirms "Analytics turned off."; gameplay and save progress are unaffected. Re-enabling later creates a new installation key.
7. **Local queue and silent failure.** Enabled events are queued locally (max 200 events FIFO; oldest dropped) and sent in batches at app pause/quit/room-complete when network is available; failures retry later or drop after 7 days. Analytics never blocks gameplay, never shows network errors, and never asks for connectivity. Game is 100% offline-completable.
8. **Data minimisation and retention.** Raw events are retained by the controller for **13 months** maximum (`ASM`), aggregate statistics for **24 months**; then deleted. No sale or sharing with advertisers. Processor/region will be recorded in the privacy policy before launch (`OQ-003`/release checklist); no backend exists at design stage.
9. **Age and families.** Target audience 13+ (`ASM-004`, `OQ-008`). No child-directed features, no kid-account or parental-consent flow; if the age band changes, a COPPA/GDPR-K review is required before launch and this plan is re-audited. Analytics is never required for any feature.
10. **Accessibility.** Consent toggle has a plain-language description, visible On/Off text, focus ring, screen-reader label, and no time-out; the decision is persisted locally.

---

## 2. Event catalogue (`ANL-001..ANL-030`)

All events use `snake_case` names. “Bucket” means a coarse enum range (e.g., `0_15s`, `16_45s`, `46_120s`, `121_300s`, `301s_plus`); exact timestamps beyond a session-relative sequence and local date bucket are not sent. No event fires before consent is enabled.

| ANL ID | Event name | Trigger | Properties (enum/number/bucket only) | Purpose / KPI | Fires before consent? |
|---|---|---|---|---|---|
| `ANL-001` | `session_start` | First gameplay frame after launch/resume with consent on | `session_source`: `launch` \| `resume`; `app_version`; `build_channel` | Sessions, version mix, crash-free-session proxy | No |
| `ANL-002` | `session_end` | App pause/quit/background with consent on | `duration_bucket`: `0_60s`..`1800s_plus`; `rooms_completed_in_session`: 0–24; `end_reason`: `background` \| `quit` \| `pause_menu` | Session length, session completion pacing | No |
| `ANL-003` | `consent_decision` | Player turns analytics ON (the only transmitted consent event; turning OFF deletes queue and sends nothing) | `enabled`: `true` | Consent rate (locally counted only after enable) | Only on enabling |
| `ANL-004` | `menu_shown` | Main Menu becomes visible | `save_state`: `fresh` \| `in_progress` \| `completed_once`; `rooms_completed`: 0–24 | First-session funnel entry | No |
| `ANL-005` | `tower_map_opened` | Tower Map opens | `rooms_completed`: 0–24; `chapter_unlocked`: 1–4; `entry`: `menu` \| `complete` \| `epilogue` | Map usage, progression visibility | No |
| `ANL-006` | `room_started` | Room Intro Continue / room loaded | `room_id` (LVL-01-01..LVL-04-06); `chapter_id` (CHP-01..04); `tier`; `type`; `from_map`: bool; `replay`: bool; `best_stars`: 0–3 | Funnel start, replay rate, difficulty context | No |
| `ANL-007` | `room_restarted` | Restart Room confirmed or room reopened fresh | `room_id`; `edits_before_restart`: 0–20 bucket cap 20; `engage_before_restart`: 0–10 cap | Confusion/friction signal | No |
| `ANL-008` | `rig_edit_made` | Successful rig edit (place/move/remove weight or kit, attach/redirect/detach rope, add/remove/redirect link, clear, undo) | `room_id`; `edit_type`: `weight_place` \| `weight_move` \| `weight_remove` \| `pulley_place` \| `pulley_move` \| `pulley_remove` \| `rope_attach` \| `rope_redirect` \| `rope_detach` \| `link_add` \| `link_redirect` \| `link_remove` \| `clear` \| `undo`; `item_type`: `weight` \| `pulley` \| `rope` \| `link` \| `none`; `edit_count_in_room`: 1–99 cap | How players build rigs; which edits are used | No |
| `ANL-009` | `invalid_edit` | Rejected edit with tooltip/nudge | `room_id`; `edit_type`; `reason_code`: `basket_full` \| `pulley_slot_full` \| `no_free_kit_slot` \| `port_busy` \| `no_free_port` \| `fixed_rope` \| `out_linked` \| `in_linked` \| `self_link` \| `cycle_link` \| `nothing_to_undo` \| `nothing_to_detach` \| `locked_target`; `hint_open`: bool | Confusion points; UI clarity | No |
| `ANL-010` | `engage_pressed` | Engage Brake accepted | `room_id`; `engage_index`: 1–20 cap; `edit_count_since_prev`: 0–50 cap; `time_in_edit_bucket`: bucket; `weights_placed`: 0–5; `kits_placed`: 0–3; `ropes_attached`: 0–6; `links_count`: 0–5; `hint_tier_open`: 0–3; `from_undo`: bool | Attempt structure, time-to-first-engage, rig complexity | No |
| `ANL-011` | `solve_resolved` | Evaluation completes | `room_id`; `result`: `complete` \| `incomplete`; `engage_index`; `downed_required_count`: 0–4; `optional_down_count`: 0–1; `hubs_used`: 0–4; `transfer_used`: bool; `funded_kinds_count`: 0–4 | Outcome per attempt, rule comprehension | No |
| `ANL-012` | `room_incomplete` | Result chip INCOMPLETE shown (auto-return starts) | `room_id`; `engage_index`; `downed_required_count`; `downed_kinds`: enum list limited to first 4 from `lift,bridge,garden,homes,gate,pump,workshop,signal`; `consequence_shown`: bool | Which structures players leave down; whether consequences are seen | No |
| `ANL-013` | `room_completed` | Room COMPLETE reached (first time or replay) | `room_id`; `chapter_id`; `engage_count`: 1–20 cap; `edit_count`: 0–99 cap; `hints_used`: 0–20 cap; `clears_used`: 0–10 cap; `first_try`: bool (completed on Engage 1); `seconds_in_room_bucket`; `stars_awarded`: 1–3; `clean_rig`: bool; `replay`: bool | First-try rate, attempts, time, star mix, hint use | No |
| `ANL-014` | `stars_awarded` | Room Complete computes stars | `room_id`; `stars`: 1–3; `previous_best`: 0–3; `improved`: bool; `criteria`: `complete` \| `one_hint_or_clear` \| `clean` | Star distribution, replay improvement | No |
| `ANL-015` | `hint_opened` | Hint tapped / tier revealed | `room_id`; `tier`: 1–3; `context`: `editing` \| `after_incomplete`; `engage_count`: 0–20 cap | Hint need by room/tier | No |
| `ANL-016` | `hint_show_me` | Tier-3 highlight (or Show-me action) displayed | `room_id`; `tier`: 3; `target_type`: `weight` \| `pulley` \| `structure` \| `port` \| `link` \| `basket` \| `pulley_slot` \| `none` | Whether Tier-3 is used and on what | No |
| `ANL-017` | `auto_assist_shown` | Auto-assist idle pulse or 3-incomplete nudge shown | `room_id`; `kind`: `idle_pulse` \| `three_incomplete`; `seconds_since_input_bucket`: bucket | Stuck signals without forcing hints | No |
| `ANL-018` | `edit_comfort_used` | Undo, Rewind, or Clear Rig accepted | `room_id`; `action`: `undo` \| `rewind` \| `clear`; `edit_count_in_room`: 0–99 cap; `result_phase`: `editing` \| `resolving` \| `result` | Error-tolerance usage | No |
| `ANL-019` | `room_replayed` | Replay chosen from Room Complete or Tower Map for a completed room | `room_id`; `best_stars`: 1–3; `entry`: `complete` \| `map` \| `journal` | Replay interest | No |
| `ANL-020` | `tutorial_prompt_event` | TUT prompt shown, skipped, or completed | `room_id`; `tut_id` (TUT-001..015); `event`: `shown` \| `completed` \| `skipped`; `shown_ms_bucket`: bucket (skip/complete) | Tutorial comprehension and skip rate | No |
| `ANL-021` | `story_beat_shown` | Story beat overlay opens | `beat_id` (STB-001..035); `chapter_id`; `source`: `room_complete` \| `room_intro` \| `chapter_card` \| `finale` | Story reach (pairs with skip) | No |
| `ANL-022` | `story_beat_skipped` | Beat skipped or closed before natural advance | `beat_id`; `chapter_id`; `visible_ms_bucket`: bucket | Story pacing/skip rate | No |
| `ANL-023` | `companion_joined` | Companion Card shown/continued | `companion_id`: `pim` \| `bram`; `room_id` | Companion milestone reach | No |
| `ANL-024` | `mystery_answered` | Mystery tab/beat reveals answer | `mystery_id`: `MYS-001`..`MYS-004`; `chapter_id` | Story discovery reach | No |
| `ANL-025` | `chapter_completed` | Chapter closer card reaches Continue | `chapter_id`; `rooms_completed_in_chapter`: 6; `hints_used_in_chapter`: 0–99 cap; `clean_rooms_in_chapter`: 0–6; `seconds_in_chapter_bucket` | Chapter pacing, completion funnel | No |
| `ANL-026` | `final_choice_shown` | Final Choice screen opens | `seconds_since_room_complete_bucket`: bucket; `viewed_before`: bool | Final Choice reach | No |
| `ANL-027` | `final_choice_made` | Confirm pressed on Final Choice | `choice`: `open` \| `hold`; `seconds_on_screen_bucket`: bucket; `selection_changes`: 0–20 cap | Ending balance (no preference target, no profiling) | No |
| `ANL-028` | `epilogue_viewed` | Epilogue screen shown | `ending`: `open` \| `hold`; `source`: `confirm` \| `view_other`; `other_viewed_before`: bool | Epilogue reach and other-ending curiosity | No |
| `ANL-029` | `settings_changed` | Settings value changed | `setting_key`: `master_volume` \| `music_volume` \| `sfx_volume` \| `ui_volume` \| `character_volume` \| `sound_on` \| `music_on` \| `haptics_on` \| `text_size` \| `high_contrast` \| `colourblind_palette` \| `reduced_motion` \| `tutorial_prompts` \| `auto_assist` \| `default_speed` \| `analytics_on` \| `language`; `value_bucket`: enum (`off`, `on`, `0_20`, `21_50`, `51_80`, `81_100`, `100`, `125`, `150`, `x1`, `x2`, `x4`, `en`) | Accessibility adoption (aggregate) | No |
| `ANL-030` | `error_shown` | Player-facing recoverable error shown | `surface`: `save_load` \| `room_load` \| `audio_init` \| `other`; `code_category`: `io` \| `parse` \| `missing_asset` \| `permission` \| `unknown`; `recoverable`: bool | Quality; no raw messages or stack traces | No |

**Property guardrails:** all IDs (`room_id`, `beat_id`, `tut_id`) are validated against the fixed design lists; no free text; no timestamps other than a monotonic session-relative `event_seq` and a coarse `days_since_install`: 0–365 cap (no clock time or time-zone data); `app_version` semver; `build_channel`: `dev` \| `beta` \| `store`. User-supplied names never exist in the game. No device model, OS version, locale, IP address logging by the client (server may see IP in transit but it is not stored or joined to events; processor config to confirm before launch).

---

## 3. Consent lifecycle and offline queue

| Step | Behaviour | Test |
|---|---|---|
| First launch | No analytics SDK/event initialized; `analytics_enabled = false`; Main Menu shows no consent wall. | `TC-ANL-001` |
| Enabling (`SCR-SYS-03` toggle) | Description + Privacy link visible; toggle changes to On; save writes `analytics_enabled = true`; installation key generated (UUID v4); `ANL-003 consent_decision` queued; subsequent events allowed. | `TC-ANL-002` |
| Disabling | One tap; save writes `analytics_enabled = false`; local queue and installation key deleted immediately; no further events created; toast "Analytics turned off."; withdrawal confirm only if queue non-empty ("Turn off analytics? Unsent events will be deleted. Your game progress is not affected."). | `TC-ANL-003` |
| Queue | Max 200 events FIFO in memory/local file; enabled only; batch send at pause/quit/room-complete when online; failed sends retry with backoff, dropped after 7 days; queue cleared on consent off. | `TC-ANL-004` |
| Offline / failure | Game never blocks; no error dialogs; `error_shown` not fired for analytics failures; queue respects cap. | `TC-ANL-004` |
| Reset progress | Clears save progress, stars, story flags, landmarks, settings; analytics consent is reset to Off and queue/key deleted (with confirm noting this). | `TC-ANL-005` |
| Data deletion request (support) | No account exists; support can delete events matching an installation key if the player shares it from `SCR-SYS-07` (optional "Analytics ID" display under consent On). No PII needed beyond the pseudonymous key. | `TC-ANL-006` |
| No consent before play | Events emitted only from controllers that check `analytics_enabled`; a debug instrumentation test asserts zero emissions with consent off across full room flow. | `TC-ANL-001` |

**No third-party ad/analytics SDK in initial build.** The transport endpoint is selected at M4 (owned by producer; privacy policy updated before launch). If a processor is added, the event allowlist and retention stay unchanged and a DPA is recorded in `release-legal.md`.

---

## 4. KPIs, questions and decision rules (`ASM` targets)

| Area | KPI definition | Target (`ASM`) | Decision rule / use | Source events |
|---|---|---|---|---|
| Funnel | `room_started → room_completed` per room; chapter completion rate | Chapter 1 ≥ 85 %, Chapter 4 ≥ 45 % (calibrated in playtests; not a promise) | Rooms with low start→complete and high incomplete attempts get hint/visual/clarity review, not harder gating | `ANL-006`, `ANL-010`, `ANL-012`, `ANL-013`, `ANL-025` |
| First-try rate | Share of room completions with `first_try = true` (completed on Engage 1) | Within ±15 points of per-room `firstTryTargetPct` (54–96 %) after Round 2 playtest | If >15 points easier → reduce hints/highlighting or raise demand; if harder → add teaching prompt or relief; changes logged as DEC | `ANL-010`, `ANL-013` |
| Attempts per room | Median Engages per first completion | ≤ 2.5 for Tutorial/Easy, ≤ 4 for Hard/Expert | High attempts with high hint use = confusing rules; high attempts with low hint use = player persistence/ difficulty acceptable or too opaque (qual study) | `ANL-010`, `ANL-013` |
| Time in room | Median `seconds_in_room_bucket` vs `expectedTimeSec` | ±50 % of authored target after Round 2 | Outliers reviewed against invalid-edit and hint events | `ANL-013`, `ANL-008`, `ANL-009` |
| Consequence comprehension | Rate of `room_incomplete` followed by `room_completed` without hint within 2 attempts; playtest verbal check | ≥ 60 % after Round 1 (qualitative question is primary) | If low, improve Ledger copy/visuals or TUT-005/011 | `ANL-012`, `ANL-015`, `ANL-013` |
| Hint effectiveness | Share of rooms completed after `hint_opened` within 3 attempts; Tier-3 rate | ≥ 65 % (watch for overuse > 40 % of rooms) | Tier-3 overuse → Tier-1/2 stronger, not taken away; hints stay free | `ANL-015`, `ANL-016`, `ANL-013` |
| Invalid-edit confusion | `invalid_edit` per 100 edits; top reason codes | ≤ 8 per 100 edits; no single reason > 40 % | Fix tooltip/affordance for top reason | `ANL-008`, `ANL-009` |
| Auto-assist | `auto_assist_shown` per room start | ≤ 10 % of first attempts after polish | High idle pulse on tutorial rooms → clarify goal strip/controls | `ANL-017` |
| Story pacing | Share of beats skipped; `visible_ms_bucket` | Skip rate ≤ 25 % overall; critical beats (STB-032/033) ≤ 15 % | Shorten/rewrite lines if high skip; never block skip | `ANL-021`, `ANL-022` |
| Final Choice | Share reaching `final_choice_made`; open/hold split; `view_other` rate | Reach ≥ 80 % of players who complete LVL-04-06; no target split; no preference judgement | Both choices reviewed for equal framing; split only for QA balance of bugs/copy | `ANL-026`, `ANL-027`, `ANL-028` |
| Accessibility adoption | `settings_changed` rates for text size, contrast, colour-blind, reduced motion, haptics | Monitor only; no target | Ensure options discoverable; never gate | `ANL-029` |
| Quality | `error_shown` rate per session; crash-free sessions (platform console) | < 1 % sessions with player-facing error; crash-free ≥ 99.5 % at launch candidate | Block release on unresolved P0 error paths | `ANL-030`, session pairs |

**What we deliberately do not measure:** no ad clicks/placements (none exist), no purchases (none), no "engagement time" targets, no push/return notifications, no personal profiles, no location, no contacts, no precise per-device fingerprint. Return use (sessions across days) is computed only from the random installation key and only for aggregate D1/D7 quality signals, never for messaging or targeting.

---

## 5. Privacy policy outline (to publish before store submission)

1. **Who we are:** WaterWheelSite (controller details, contact email/URL to be inserted before launch — release checklist item).
2. **What the game stores locally (no network):** progress (rooms, stars, story flags, landmarks, companions, final choice, settings, tutorial seen), optionally the pseudonymous analytics installation key. Local saves stay on the device; deleting the app removes them.
3. **Optional analytics, off by default:** list of event categories (funnel/difficulty/hints/story/settings/errors), enum/number payloads only, purpose (improve clarity and fairness), legal basis (consent, GDPR Art. 6(1)(a); CCPA opt-out honoured), no sale, no ads, no personal data, no cross-app tracking.
4. **Data retention:** raw events 13 months, aggregates 24 months, deletion on withdrawal of the local queue/key; support deletion via installation key.
5. **Who processes it:** hosting/analytics processor (named before launch), region, DPA in place; no other third parties.
6. **Children:** not directed to children under 13; no accounts/chat/UGC/purchases; if age rating changes, policy and consent re-reviewed.
7. **Your choices/rights:** toggle analytics anytime in Settings → Accessibility & Motion (or Privacy); turning off deletes unsent events and key; access/deletion/portability contact; no discrimination for choosing off (the game is identical).
8. **Security:** TLS in transit, allowlisted fields, minimal local storage, no secrets in client.
9. **Changes:** policy version and date shown in `SCR-SYS-07`; material changes require fresh consent before new data collection.

Store data-safety answers derived from this policy are listed in `release-legal.md` §5.2; they must match the runtime behaviour exactly (`TC-ANL-001..006`).

---

## 6. Acceptance checklist (Analytics and Privacy module)

- [x] 30 analytics events `ANL-001..030` with `snake_case` names, triggers, enum/number/bucket-only properties, purpose/KPI and consent status; no event before consent.
- [x] Consent model default off (`GAME-CONSENT-01`), equal-effort accept/decline, no consent wall, withdrawal deletes queue and installation key, no effect on gameplay/save.
- [x] No PII, no free text, no advertising ID, no cross-app tracking, no accounts, no ads SDK, no sale; pseudonymous random installation key explained.
- [x] Local queue cap 200/FIFO, offline/retry/drop behaviour, silent failure; no network dependency for play.
- [x] KPI definitions with `ASM` targets and decision rules; no fabricated measurements or retention/revenue promises.
- [x] Privacy policy outline with controller, local vs optional data, purposes, retention, processor placeholder, children, rights, security and change process; store data-safety alignment noted.
- [x] Runtime tests `TC-ANL-001..006` defined in `test-notes.md`; status `HOLD — verification pending`.
- [x] Consent UI copy and controls exist in `screens-and-ui.md` (`SCR-SYS-03`, `SCR-SYS-07`, `SCR-SYS-05` withdrawal confirm) and are consistent with this file.

**Compliance note:** This file owns the analytics plan, consent lifecycle and privacy outline. It does not assert that any backend, policy page, DPA or store data-safety submission exists; those are release tasks with owners in `release-legal.md`.
