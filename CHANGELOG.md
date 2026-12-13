# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.5.0] - 2026-12-13
### Fixed
- **Dashboard Multi-Week Double Check-In Bug:** Replaced the legacy loop that scanned across weeks 1–12 with an explicit `appState.currentWeek` selector (`📆 สัปดาห์ที่ 1–12`) and `recordCurrentWeekDayCompletion()`, preventing the app from marking both Week 1 and Week 2 on the same day.
- **Day 5 Single-Leg Glute Bridge Auto-Crop Coordinates:** Added `single_leg_bridge` (`[0.02, 0.21, 0.45, 0.24]`) to `POSE_CROP_MAP` to match the updated `images/day5.jpg` illustration cleanly without text overlap.
- **Startup HTML/Script Integrity:** Cleaned up stray wrapper tags and verified complete DOM & JavaScript initialization across all tabs and modals.

### Improved
- **Warm, Playful Female AI Coach (`TH` & `EN`):** Tuned speech synthesis pacing (`rate: 0.95`, `pitch: 1.15`), added natural pause phrasing, randomized encouraging voice prompts, added a 2-second pre-warning before unilateral side switches, and displayed a `🔄 สลับซ้าย-ขวา` badge on unilateral exercise HUDs.

## [13.4.0] - 2026-12-12
### Added
- **Smart Dual-Mode Timer for Long Cardio & Mobility Exercises:** Added an instant mode toggle (`⚡ โหมดเช็กจังหวะ` vs. `⏱️ โหมดจับเวลาจริงเต็มจำนวน`) for Day 2 Incline Walking (`40 mins`), Day 4 Brisk Outdoor Walking (`50 mins`), Day 4 Full-Body Mobility (`15 mins`), and Day 6 Low-Impact Cardio (`18 mins`).
- **Unilateral Left/Right Switch & Day 7 Transition Coach Cues:** Added `isAlternatingSide` halfway voice reminders (`TH` & `EN`) and a 30-second pose transition cue on Day 7 (`Seated Forward Fold` → `Child's Pose`).