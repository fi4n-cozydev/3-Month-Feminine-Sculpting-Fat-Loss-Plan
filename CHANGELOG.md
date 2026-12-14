# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.9.6] - 2026-12-14
### Fixed & Calibrated
- **Fine-Tuned Day 6 Pilates Slide Board Auto-Crop (`sb_forearm_ab`):**
  - Updated bounding box in `images/slideboard_guide.jpg` from `[0.05, 0.765, 0.37, 0.185]` to `[0.045, 0.785, 0.39, 0.165]` for **ท่าคุกเข่าตั้งศอกสไลด์หน้าท้อง (Kneeling Forearm Ab-Slide)** to remove the bottom slider rail of Row 3 from the top edge and frame the full slider board cleanly without touching right-hand text.

## [13.9.5] - 2026-12-14
### Fixed & Calibrated
- Updated bounding boxes in `images/slideboard_guide.jpg` (`sb_inner_thigh`, `sb_ski_glide`, `sb_squat_slide`) and `images/day5.jpg` (`hip_thrusts`, `fire_hydrant`).

## [13.9.4] - 2026-12-14
### Fixed & Calibrated
- Restored exact 7-day workout plan alignment (`v13.8.0` parity) and calibrated auto-crop coordinates across all 11 vertical poster files.