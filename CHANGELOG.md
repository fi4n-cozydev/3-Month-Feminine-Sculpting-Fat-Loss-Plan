# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.4.0] - 2026-12-12
### Added
- **Smart Dual-Mode Timer for Long Cardio & Mobility Exercises:** Added an instant mode toggle (`⚡ โหมดเช็กจังหวะ` vs. `⏱️ โหมดจับเวลาจริงเต็มจำนวน`) for Day 2 Incline Walking (`40 mins`), Day 4 Brisk Outdoor Walking (`50 mins`), Day 4 Full-Body Mobility (`15 mins`), and Day 6 Low-Impact Cardio (`18 mins`), complete with a `🏁 เป้าหมายจริง` HUD badge and 5-minute milestone voice check-ins.
- **Unilateral Left/Right Switch & Day 7 Transition Coach Cues:** Added `isAlternatingSide` halfway voice reminders (`TH` & `EN`) across all 7 single-side exercises and a 30-second transition cue on Day 7 (`Seated Forward Fold` → `Child's Pose`).

### Fixed
- **Clean State & Helper Restoration:** Verified full initialization of `appState` (including `measurements`, `completedExercises`, `challengeDays`, `dailyMeals`, and `exerciseTimerModes`) and `getTodayKey()` with zero syntax or runtime errors.

## [13.3.1] - 2026-12-12
### Fixed
- **Initial Load Blank Screen & Truncated Script Repair:** Restored the complete initialization block (`updateAllTopProgressBars()`, `showToast()`, and `window.onload`) in `index.html`.
- **Dual-Layer Auto-Crop (`Canvas` + `CSS Background Fallback`):** Added `cssFallbackPoseMap` and flexible filename resolution so exercise illustrations render reliably on both GitHub Pages (`https://`) and local offline files (`file://`).

## [13.3.0] - 2026-12-12
### Added
- **Bilingual Female AI Coach (`TH` / `EN` Switchable):** Added a language switcher (`🇹🇭 TH` / `🇬🇧 EN`), female voice selection, and mid-set motivational cues.
- **Training Studio Prescription HUD:** Added dedicated badges displaying **Sets (`🔁`)**, **Target Reps (`🎯`)**, and **Duration per Set (`⏱️`)** inside `#timer-studio`.