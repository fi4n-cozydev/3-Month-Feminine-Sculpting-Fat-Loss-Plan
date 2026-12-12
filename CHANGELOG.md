# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.1.0] - 2026-12-12
### Removed
- **Temporary PNG Generator UI (`🖼️ ภาพท่าสไลด์`):** Removed the standalone PNG download button and modal now that the Pilates Slide Board poses use the unified **Auto-Crop Infographic Engine** (`images/slideboard_guide.jpg` / `.png` / `.jpeg`), matching `day1.jpg`–`day7.jpg`.

### Changed
- **Streamlined Header Bar:** Cleaned up the 7-day schedule toolbar for faster thumb access on smartphones.

## [13.0.0] - 2026-12-12
### Changed
- **Brand-Free Equipment Naming:** Replaced all brand-specific references with **`บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board)`** across the Web App UI, exercise titles, and repository documentation.
- **Documentation Update:** Replaced `docs/MERACH_SKI_TRAINER_GUIDE.md` with [`docs/PILATES_SLIDE_BOARD_GUIDE.md`](docs/PILATES_SLIDE_BOARD_GUIDE.md).

### Added
- **4-Pose Pilates Slide Board Routine & Auto-Crop Support:** Integrated 4 MTF-safe exercises into the optional **`🎿 บอร์ดสไลด์พิลาทิส: เปิด/ปิด`** mode (Days 1, 2, 5, and 6) with automatic quadrant cropping from `images/slideboard_guide.jpg` (or `.png` / `.jpeg`).

## [12.0.1] - 2026-12-11
### Fixed
- **JavaScript Syntax & Data Completion:** Removed stray markdown wrappers inside `index.html` and restored the complete `WORKOUT_PLAN` array for Days 5, 6, and 7.

## [12.0.0] - 2026-12-11
### Added
- **Daily Meal Randomizer & Lock System:** Added 16 curated low-sodium fat-loss meals across 4 daily meal slots with full-day shuffle, per-meal shuffle, daily confirmation lock, and midnight countdown.
- **Unified Top Progress Bars on Every Tab:** Added dynamic completion progress bars at the top of the **Workout**, **Dashboard**, and **Nutrition** screens.

## [11.0.0] - 2026-12-11
### Added
- **Thai Voice Coach (Web Speech API) & Customizable Rest Timer (`15s–60s`):** Added spoken Thai cues and custom vector pose illustrations.