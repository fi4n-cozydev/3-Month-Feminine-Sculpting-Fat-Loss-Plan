# 3-Month Feminine Sculpting & Fat Loss Plan (v13.3.1) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.3.1

1. **Dual-Layer Safe Image Rendering & Illustration-Only Auto-Crop (`Zero Text Overlap`):**
   * Recalibrated `POSE_CROP_MAP` across all 8 vertical infographics (`day1.jpg`–`day7.jpg` + `slideboard_guide.jpg`) to extract **pure character pose illustrations only**—cropping the left illustration column for Days 1–6 & Slide Board, and the centered top pose art for Day 7.
   * Added automatic **CSS Background-Crop Fallback** (`cssFallbackPoseMap`) alongside HTML5 `<canvas>` cropping so pose illustrations render cleanly both on GitHub Pages (`https://`) and local offline files (`file://`), plus instant SVG vector fallbacks if `images/` is empty.
2. **Bilingual Female AI Coach Engine (`🇹🇭 TH` / `🇬🇧 EN` Switchable + Encouragement):**
   * Added instant one-tap language switching between **Thai Female Coach** and **English Female Coach**, automatic female voice selection (`Premwadee`, `Kanya`, `Samantha`, `Victoria`, `Google Female`), and randomized mid-set encouragement cues.
3. **Training HUD Prescription Pills (`Sets • Reps • Duration`):**
   * Added high-contrast prescription badges (`🔁 3 เซต`, `🎯 15–20 ครั้ง/เซต`, `⏱️ 45 วินาที/เซต`) directly inside the active Training Studio box so users never need to scroll down mid-workout.
4. **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board) Optional Mode & Legacy Storage Migration:**
   * Toggle **`🎿 บอร์ดสไลด์พิลาทิส: เปิด/ปิด`** to integrate 4 MTF-safe exercises (Days 1, 2, 5, 6), with automatic `localStorage` migration from `v10`–`v12`.

## 📁 GitHub Repository Structure

```
├── index.html                           # Complete standalone Web App + PWA (v13.3.1)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 8 vertical infographic files (day1-day7 + slideboard_guide)
```