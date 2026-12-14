# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.9.3] - 2026-12-14
### Added & Fixed
- **Full Single-File Integrity & Custom SVG Vector Fallbacks (`v13.9.3`):**
  - Verified and restored complete standalone `index.html` integrity across all UI tabs (`ตารางฝึก 7 วัน`, `สัดส่วน & กราฟ`, `โภชนาการ & น้ำ`), Onboarding profile modal, and 3-Layer Data Protection Vault.
  - Added dedicated custom SVG vector illustrations for all 11 new equipment poses (`kb_goblet_squat`, `kb_hip_swing`, `kb_single_deadlift`, `kb_plank_drag`, `ac_assisted_situp`, `ac_isometric_hold`, `ac_oblique_twist`, `ac_slow_crunch`, `ag_short_tuck`, `ag_gentle_glide`, `ag_low_hold`) so every exercise displays accurate visual guidance even before `images/` posters finish loading.
  - Prioritized `.jpeg` and `.jpg` extensions in `tryLoadPosterImage()` with automatic `encodeURI()` support for filenames containing spaces (`images/sliding ab glider machine.jpeg`).

## [13.9.0] - 2026-12-14
### Added
- **3 New Toggleable Home Equipment Modes (Matching `PILATES_SLIDE_BOARD` Architecture):**
  - Added `useKettlebell` (`🏋️‍♀️ เคตเทิลเบลล์ 8 กก.`), `useAbCrunch` (`🪑 เครื่องซิตอัพ AB Crunch`), and `useAbGlider` (`🛷 เครื่องไถหน้าท้องและขา`) alongside `useSlideBoard` (`🎿 บอร์ดสไลด์พิลาทิส`) with `localStorage` + `IndexedDB` persistence.
  - Mapped exact illustration-only Auto-Crop bounding boxes for `images/kettlebell.jpeg` (4 poses), `images/ab_crunch.jpeg` (4 poses), and `images/sliding ab glider machine.jpeg` (3 back-safe short-range poses).

## [13.8.0] - 2026-12-14
### Added & Fixed
- **100% Automatic Project Image Auto-Cropper**, **3-Layer Data Protection & Auto-Recovery Vault**, and **Week-Locked Dashboard Check-In (`📆 สัปดาห์ที่ 1–12`)**.