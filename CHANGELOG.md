# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.8.0] - 2026-12-14
### Added & Fixed
- **100% Automatic Project Image Auto-Cropper (Zero Manual Upload Buttons):**
  - Restored the clean `v13.4.0` automatic image loader (`tryLoadPosterImage` + `autoLoadAndCropAllDayCards`) that loads `images/day1.jpg`–`day7.jpg` (including the updated `day5.jpg` **Single-Leg Glute Bridge**) and `images/slideboard_guide.jpg` automatically with zero text bleed.
- **3-Layer Data Protection & Auto-Recovery Vault:**
  - Added silent background mirroring to **`IndexedDB`**, **`navigator.storage.persist()`**, Smart Storage Guard banner for iOS Safari / in-app browsers, and `.json` + `FS13_` backup code export/import inside the Dashboard.
- **Week-Locked Dashboard Check-In (`📆 สัปดาห์ที่ 1–12`):**
  - Added an explicit active week selector (`appState.currentWeek`) and idempotent daily check-in (`dailyCheckinLog`) so completing a workout marks the exact active week (`w{currentWeek}_d{day}`) without double-counting.
- **Preserved All `v13.4.0` Features:**
  - Keeps the exact `v13.4.0` UI, Dual-Mode Cardio/Mobility Timer (`15–50 mins`), Bilingual Female Coach (`TH` / `EN`), Pilates Slide Board mode (`🎿`), and 4-Slot Meal Randomizer & Lock engine.

## [13.4.0] - 2026-12-12
### Added
- **Smart Dual-Mode Timer for Long Cardio & Mobility Exercises** and **Unilateral Left/Right Switch & Day 7 Transition Coach Cues**.