# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.3.1] - 2026-12-12
### Fixed
- **Initial Load Blank Screen & Truncated Script Repair:** Restored the complete initialization block (`updateAllTopProgressBars()`, `showToast()`, and `window.onload`) in `index.html` so all tabs, exercise cards, and timers render immediately upon opening.
- **Dual-Layer Auto-Crop (`Canvas` + `CSS Background Fallback`):** Added `cssFallbackPoseMap` and flexible filename resolution (`day1.jpg`, `day1.png`, `slideboard_guide.jpg`) so exercise illustrations render reliably even when opened directly from local storage (`file://`) where browsers restrict `<canvas>` pixel extraction.

## [13.3.0] - 2026-12-12
### Added
- **Bilingual Female AI Coach (`TH` / `EN` Switchable):** Added a language switcher (`🇹🇭 TH` / `🇬🇧 EN`), smart female voice matching (`Premwadee`/`Kanya` for Thai, `Samantha`/`Victoria`/Female voices for English), and friendly mid-set motivational cues.
- **Training Studio Prescription HUD:** Added dedicated badges displaying **Sets (`🔁`)**, **Target Reps (`🎯`)**, and **Duration per Set (`⏱️`)** directly inside the top Training Studio panel.

### Fixed
- **Illustration-Only Auto-Crop (`POSE_CROP_MAP`):** Tightened crop bounding boxes for `day1.jpg`–`day6.jpg` + `slideboard_guide.jpg` (left-column artwork only) and `day7.jpg` (top-half artwork only) so zero poster text bleeds into exercise cards or the timer display.
- **Instant 5-Second Demo Toggle Sync:** Checking or unchecking `เทส 5วิ` now immediately updates the countdown clock display when paused.

## [13.2.0] - 2026-12-12
### Fixed
- **Vertical Infographic Auto-Crop & Legacy Storage Migration:** Aligned row-by-row coordinates for all 8 vertical infographics and added automatic `localStorage` migration from `v10`–`v12`.