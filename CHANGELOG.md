# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.9.5] - 2026-12-14
### Fixed & Calibrated
- **Fine-Tuned Auto-Crop Coordinates (`POSE_CROP_MAP`):**
  - Updated all 4 Pilates Slide Board bounding boxes in `images/slideboard_guide.jpg` (`sb_inner_thigh`, `sb_ski_glide`, `sb_squat_slide`, `sb_forearm_ab`) to eliminate top head clipping, bottom rail clipping, and right-edge text bleed.
  - Updated Day 5 bounding boxes in `images/day5.jpg` (`hip_thrusts` for Single-Leg Glute Bridge and `fire_hydrant` for Fire Hydrants) so elevated feet are completely visible without bleeding into right-hand Thai/English text.

## [13.9.4] - 2026-12-14
### Fixed & Calibrated
- Restored exact 7-day workout plan alignment (`v13.8.0` parity) and calibrated auto-crop coordinates across all 11 vertical poster files.

## [13.9.3] - 2026-12-14
### Added & Fixed
- Added dedicated custom SVG vector illustrations for all 11 equipment poses and prioritized `.jpeg`/`.jpg` loading with `encodeURI()`.

## [13.9.0] - 2026-12-14
### Added
- Added 3 toggleable home equipment modes: `useKettlebell` (`🏋️‍♀️ เคตเทิลเบลล์ 8 กก.`), `useAbCrunch` (`🪑 เครื่องซิตอัพ AB Crunch`), and `useAbGlider` (`🛷 เครื่องไถหน้าท้องและขา`).