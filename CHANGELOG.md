# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.7.6] - 2026-12-14
### Added & Fixed
- **Restored `v13.4.0` Pilates Slide Board Bonus Mode (`🎿 บอร์ดสไลด์พิลาทิส`):**
  - Toggling `🎿 บอร์ดสไลด์พิลาทิส` now appends the 4 MTF-safe bonus exercises onto Days 1, 2, 5, and 6 (`d1_sb1`, `d2_sb1`, `d5_sb1`, `d6_sb1`) and displays the mint-green MTF Form Rules guidance card.
- **Fast Parallel Image Auto-Cropper (`Promise.any` + Progressive Render):**
  - Loads all candidate filenames (`./images/day1.jpg`..`day7.jpg`, `./images/slideboard_guide.jpg`) concurrently so every exercise card renders immediately upon load on GitHub Pages and mobile devices.
- **Clean HTML Output:**
  - Removed stray markdown code fence at line 1 of `index.html`.

## [13.7.4] - 2026-12-13
### Fixed
- **Proven Dual-Engine `<canvas>` + CSS `background-image` Auto-Cropper:**
  - Removed `img.crossOrigin = 'anonymous'` and paired `<canvas>` cropping with precision CSS `background-image` viewport cropping (`cssFallbackPoseMap`).

## [13.7.2] - 2026-12-13
### Fixed
- **Pixel-Calibrated Illustration-Only Auto-Crop (All 24 Poses):**
  - Calibrated bounding boxes in `POSE_CROP_MAP` across all 8 vertical infographic posters (`day1.jpg`–`day7.jpg` and `slideboard_guide.jpg`).

## [13.6.0] - 2026-12-13
### Added
- **3-Layer Data Protection & Auto-Recovery Vault:** Parallel `IndexedDB` mirroring, `navigator.storage.persist()`, `.json` export/import, `FS13_` backup codes, and Smart Storage Guard.