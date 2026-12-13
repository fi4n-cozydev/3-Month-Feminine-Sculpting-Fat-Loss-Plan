# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.7.3] - 2026-12-13
### Fixed
- **Universal Native `<img>` Aspect-Ratio Auto-Cropper (`file://` & Mobile Safe):**
  - Replaced `<svg><image>` fallback cropping with native HTML `<img>` aspect-ratio viewport cropping alongside `<canvas>` so images from `images/` render reliably across all mobile/desktop browsers and local `file://` sessions without CORS or SVG subresource restrictions.
  - Cleaned stray markdown fence wrappers from `index.html` and removed blocking `confirm()` dialogs.

## [13.7.2] - 2026-12-13
### Fixed
- **Pixel-Calibrated Illustration-Only Auto-Crop (All 24 Poses):**
  - Fine-tuned bounding boxes in `POSE_CROP_MAP` across all 8 vertical infographic posters (`day1.jpg`–`day7.jpg` and `slideboard_guide.jpg`) so every pose captures full limbs, footwear, yoga mats, and directional arrows without clipping or capturing adjacent text columns.

## [13.6.0] - 2026-12-13
### Added
- **3-Layer Data Protection & Auto-Recovery Vault:** Parallel `IndexedDB` mirroring, `navigator.storage.persist()`, `.json` export/import, `FS13_` backup codes, and Smart Storage Guard.