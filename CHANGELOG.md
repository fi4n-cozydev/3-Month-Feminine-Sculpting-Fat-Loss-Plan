# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [11.0.0] - 2026-12-11
### Added
- **Thai Voice Coach (Web Speech API):** Automatic Thai audio cues for exercise start, 5-second countdown alerts, rest interval announcements, and set completion celebrations.
- **Customizable Rest Timer:** Selectable rest durations (`15s`, `30s`, `45s`, `60s`) persisted in `localStorage`.
- **Quick Time Extension (`+15วิ`):** Instant +15 second button next to the main timer start button.
- **Custom Vector Pose Fallback:** Crisp anatomical pose diagrams automatically displayed whenever local `images/day1.jpg`–`day7.jpg` files are absent.
- **Phase Focus Tips:** Dynamic phase guidance pill when switching between Month 1, Month 2, and Month 3.
- **Documentation Suite:** Added `CHANGELOG.md`, `docs/GETTING_STARTED.md`, and `docs/ARCHITECTURE.md`.

## [10.0.0]
### Added
- **Automatic 7-Day Infographic Card Cropping:** Automatically crops all 19 exercise illustrations from `images/day1.jpg`–`images/day7.jpg` into their display cards without manual user upload prompts.

## [5.0.0 - 9.1.0]
### Added
- Smartphone-first one-thumb bottom navigation bar (`ตารางฝึก 7 วัน`, `Dashboard ผลลัพธ์`, `อาหาร & น้ำดื่ม`).
- First-time user onboarding modal calculating BMI, BMR/TDEE calorie target, and daily water goal.
- Mobile Web Audio unlock and Screen Wake Lock support during active timers.

## [1.0.0 - 3.0.0]
### Added
- Initial release with 7-day workout schedule, Web Audio countdown timer, 84-day (12-week) challenge grid, body measurement chart, meal checklist, and cross-platform PWA manifest.