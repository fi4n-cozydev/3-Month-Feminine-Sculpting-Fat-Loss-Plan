# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.2.0] - 2026-12-12
### Fixed
- **Vertical Infographic Auto-Crop Coordinates (`POSE_CROP_MAP`):** Recalibrated all crop rectangles for `images/day1.jpg`–`images/day7.jpg` and `images/slideboard_guide.jpg` to use full-width vertical row slicing instead of 2×2 grid slicing, eliminating clipped illustrations and text overlap.
- **Workout Schedule Alignment:** Aligned all 20 bodyweight exercises across Days 1–7 to match the exact titles, sequences, and rep prescriptions on the original vertical posters.

### Added
- **Legacy `localStorage` Auto-Migration:** Added `migrateLegacyStorageIfNeeded()` so users upgrading from `v10`, `v11`, or `v12` automatically retain their profile, measurements, 84-day check-ins, and daily meal logs.

## [13.1.0] - 2026-12-12
### Removed
- **Temporary PNG Generator UI:** Removed the standalone PNG download modal after adopting the unified Auto-Crop infographic pipeline (`images/slideboard_guide.jpg`).

## [13.0.0] - 2026-12-12
### Changed
- **Brand-Free Equipment Naming:** Standardized equipment naming to **`บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board)`** and added 4 MTF-safe slide board exercises on Days 1, 2, 5, and 6.