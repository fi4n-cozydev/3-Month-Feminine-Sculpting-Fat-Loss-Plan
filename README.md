# 3-Month Feminine Sculpting & Fat Loss Plan (v13.9.5) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.9.5

1. **Precision Auto-Crop Calibration for Day 5 & Pilates Slide Board (`POSE_CROP_MAP`):**
   * Refined bounding boxes (`[rx, ry, rw, rh]`) for all 4 Pilates Slide Board exercises (`sb_inner_thigh`, `sb_ski_glide`, `sb_squat_slide`, `sb_forearm_ab`) in `images/slideboard_guide.jpg` and both Day 5 glute poses (`hip_thrusts`, `fire_hydrant`) in `images/day5.jpg` so full character heads, raised feet, and slider rails appear cleanly inside the frame with zero text overlap.
2. **Exact Poster-Aligned 7-Day Workout Plan (`v13.8.0` Parity):**
   * Matches every exercise across Days 1–7 with your fixed infographic posters (`day1.jpg`–`day7.jpg`), including all 4 poses of `day3.jpg` (`neck_stretch`, `chin_tucks`, `cat_cow`, `clamshells`).
3. **4 Toggleable Home Equipment Modes:**
   * **`🎿 บอร์ดสไลด์พิลาทิส`** (`slideboard_guide.jpg`), **`🏋️‍♀️ เคตเทิลเบลล์ 8 กก.`** (`kettlebell.jpeg`), **`🪑 เครื่องซิตอัพ AB Crunch`** (`ab_crunch.jpeg`), and **`🛷 เครื่องไถหน้าท้องและขา`** (`sliding ab glider machine.jpeg`).
4. **3-Layer Data Protection & Week-Locked Dashboard (`📆 สัปดาห์ที่ 1–12`):**
   * Mirrors `appState` across `localStorage` + `IndexedDB` + portable `.json` / `FS13_` backup codes, includes a Dual-Mode Timer (`15–50 mins`), Bilingual Female Coach (`🇹🇭 TH` / `🇬🇧 EN`), and a 4-Slot Meal Randomizer & Lock engine.

## 📁 GitHub Repository Structure

```text
├── index.html                           # Complete standalone Web App + PWA (v13.9.5)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── GITHUB_UPDATE_GUIDE.md               # Step-by-step GitHub web & CLI update checklist
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 11 vertical infographic files (day1-day7 + 4 equipment guides)
```