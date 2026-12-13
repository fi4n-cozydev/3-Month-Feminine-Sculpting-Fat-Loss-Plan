# 3-Month Feminine Sculpting & Fat Loss Plan (v13.7.2) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.7.2

1. **Pixel-Calibrated Illustration-Only Auto-Crop (`POSE_CROP_MAP` v13.7.2) + Inline `<svg viewBox>` Engine:**
   * Calibrated all **24 exercise bounding boxes** across `images/day1.jpg`–`day7.jpg` (including the updated `day5.jpg` **Single-Leg Glute Bridge**) and `images/slideboard_guide.jpg` so every character pose renders 100% full-body (head-to-toe, mats, and directional arrows) with zero adjacent Thai/English text bleed.
   * Uses **Inline `<svg viewBox>` `<image>` cropping** alongside `<canvas>` so local `file://` usage never hits tainted-canvas blocks, plus case-insensitive file discovery (`.jpg`, `.JPG`, `.png`, `.PNG`, `.webp`) and a **`📁 โหลดรูป images/`** directory picker.
2. **3-Layer Data Protection & Auto-Recovery Vault (`localStorage` + `IndexedDB` + JSON/Code Export):**
   * Mirrors every check-in, body measurement, and nutrition log into **`IndexedDB`** alongside **`localStorage`**, requests **`navigator.storage.persist()`**, and supports `.json` file or `FS13_` backup code export/import.
3. **Exact Week-Locked Dashboard Check-In (`📆 สัปดาห์ที่ 1–12`) & Warm Bilingual Female Coach (`TH` / `EN`):**
   * Explicit active week selector (`appState.currentWeek`), idempotent daily check-in (`dailyCheckinLog`), dual-mode cardio/mobility timer (`15–50 mins`), and warm bilingual female voice cues across all 24 poses.

## 📂 Repository Structure

```text
├── index.html                           # Complete standalone v13.7.2 web app
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history up to v13.7.2
├── docs/
│   ├── GETTING_STARTED.md               # Local setup, images/ guide & GitHub Pages deployment
│   ├── ARCHITECTURE.md                  # Technical architecture & engineering notes
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # 4-pose Auto-Rebound Pilates Slide Board MTF guide
└── images/                              # 8 vertical infographic posters (day1.jpg..day7.jpg, slideboard_guide.jpg)
```