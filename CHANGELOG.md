# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [12.0.1] - 2026-12-11
### Fixed
- **JavaScript Syntax & Data Completion:** Removed stray markdown wrappers inside `index.html` and restored the complete `WORKOUT_PLAN` array for Days 5, 6, and 7 (all 20 exercises across 7 days now render without errors).

## [12.0.0] - 2026-12-11
### Added
- **Daily Meal Randomizer & Lock System:** Added 16 curated low-sodium fat-loss meals across 4 daily meal slots with full-day shuffle (`🎲 สุ่มเมนูทั้งวัน`) and per-meal shuffle (`🎲 เปลี่ยนมื้อนี้`).
- **Anti-Overwrite Daily Lock & Midnight Countdown:** Confirming a daily meal plan (`🔒 ยืนยันแผนอาหารวันนี้`) locks the day's snapshot in `localStorage` and shows a live countdown timer until the next day (`00:00`).
- **Unified Top Progress Bars on Every Tab:** Added dynamic completion progress bars with motivational cues at the top of the **Workout**, **Dashboard**, and **Nutrition** screens.

## [11.0.0] - 2026-12-11
### Added
- **Thai Voice Coach (Web Speech API):** Automatic Thai audio cues for exercise start, 5-second countdown alerts, rest interval announcements, and set completion celebrations.
- **Customizable Rest Timer:** Selectable rest durations (`15s`, `30s`, `45s`, `60s`) persisted in `localStorage` alongside `+15s` quick extensions.
- **Custom Vector Exercise Illustrations:** Built-in anatomical vector pose illustrations rendered automatically whenever local `images/day1.jpg`–`day7.jpg` files are absent.

## [10.0.0] - 2026-12-10
### Added
- **Personalized Onboarding & BMR/TDEE Calculator:** Custom profile modal calculating BMI, daily calorie targets, and personalized water intake goals.
- **84-Day Challenge Tracker & Measurement Chart:** Interactive 12-week check-in grid, weekly weight/waist/hip/neck logger, HTML5 Canvas trend chart, and JSON backup/restore.