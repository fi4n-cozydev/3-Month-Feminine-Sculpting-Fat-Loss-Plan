# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.7.4] - 2026-12-13
### Fixed
- **Proven Dual-Engine `<canvas>` + CSS `background-image` Auto-Cropper:**
  - Removed `img.crossOrigin = 'anonymous'` from poster image loading so local servers, GitHub Pages, and preview servers without wildcard CORS headers never reject `images/day1.jpg`–`day7.jpg` or `images/slideboard_guide.jpg`.
  - Restored proven CSS `background-image` precision cropping (`cssFallbackPoseMap`) alongside `<canvas>` cropping for rock-solid rendering on `file://`, iOS Safari, Android Chrome, and desktop browsers.
  - Cleaned stray markdown fence text from `index.html`.

## [13.7.3] - 2026-12-13
### Fixed
- **Universal Aspect-Ratio Auto-Cropper (`file://` & Mobile Safe):**
  - Replaced `<svg><image>` fallback cropping with HTML viewport cropping alongside `<canvas>` and removed blocking `confirm()` dialogs.

## [13.7.2] - 2026-12-13
### Fixed
- **Pixel-Calibrated Illustration-Only Auto-Crop (All 24 Poses):**
  - Fine-tuned bounding boxes in `POSE_CROP_MAP` across all 8 vertical infographic posters (`day1.jpg`–`day7.jpg` and `slideboard_guide.jpg`) so every pose captures full limbs, footwear, yoga mats, and directional arrows without clipping or capturing adjacent text columns.

## [13.6.0] - 2026-12-13
### Added
- **3-Layer Data Protection & Auto-Recovery Vault:** Parallel `IndexedDB` mirroring, `navigator.storage.persist()`, `.json` export/import, `FS13_` backup codes, and Smart Storage Guard.