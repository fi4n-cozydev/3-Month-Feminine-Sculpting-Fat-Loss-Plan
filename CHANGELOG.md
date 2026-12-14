# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.9.4] - 2026-12-14
### Fixed & Calibrated
- **Restored Exact 7-Day Workout Plan Alignment (`v13.8.0` Parity):**
  - Removed unintended `sumo_squat` from Day 3 and restored the exact 4 exercises matching `images/day3.jpg` (`neck_stretch`, `chin_tucks`, `cat_cow`, and `clamshells`).
  - Restored exact exercise ordering across Days 1–7 to match `images/day1.jpg` through `images/day7.jpg` 100%.
- **Pixel-Accurate Auto-Crop Calibration (`POSE_CROP_MAP`):**
  - Calibrated bounding boxes (`[rx, ry, rw, rh]`) across all 11 vertical poster files (`day1.jpg`–`day7.jpg`, `slideboard_guide.jpg`, `kettlebell.jpeg`, `ab_crunch.jpeg`, and `sliding ab glider machine.jpeg`) based on exact poster row counts (2-row, 3-row, 4-row, and Day 7's side-by-side pairs) with zero text overlap.

## [13.9.3] - 2026-12-14
### Added & Fixed
- Added dedicated custom SVG vector illustrations for all 11 equipment poses and prioritized `.jpeg`/`.jpg` loading with `encodeURI()`.

## [13.9.0] - 2026-12-14
### Added
- Added 3 toggleable home equipment modes: `useKettlebell` (`🏋️‍♀️ เคตเทิลเบลล์ 8 กก.`), `useAbCrunch` (`🪑 เครื่องซิตอัพ AB Crunch`), and `useAbGlider` (`🛷 เครื่องไถหน้าท้องและขา`).