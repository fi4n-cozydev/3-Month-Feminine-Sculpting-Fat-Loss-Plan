# 3-Month Feminine Sculpting & Fat Loss Plan (v13.9.4) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.9.4

1. **Exact Poster-Aligned 7-Day Workout Plan & Calibrated Auto-Crop (`images/`):**
   * Aligned every single exercise in Days 1–7 with your fixed infographic posters (`day1.jpg`–`day7.jpg`), removing `sumo_squat` from Day 3 and matching the exact 4 poses of `day3.jpg` (`neck_stretch`, `chin_tucks`, `cat_cow`, `clamshells`).
   * Calibrated all `POSE_CROP_MAP` bounding boxes across all **11 vertical infographic posters** (`day1.jpg`–`day7.jpg`, `slideboard_guide.jpg`, `kettlebell.jpeg`, `ab_crunch.jpeg`, and `sliding ab glider machine.jpeg`) so character illustrations render full-body without clipping heads/feet or bleeding into Thai/English text columns.
2. **4 Toggleable Home Equipment Modes:**
   * **`🎿 บอร์ดสไลด์พิลาทิส`** (`slideboard_guide.jpg`): 4 pelvic floor, inner-thigh & core moves injected into Days 1, 2, 5, and 6.
   * **`🏋️‍♀️ เคตเทิลเบลล์ 8 กก.`** (`kettlebell.jpeg`): 4 glute, hip & core moves injected into Days 1, 5, and 6.
   * **`🪑 เครื่องซิตอัพ AB Crunch`** (`ab_crunch.jpeg`): 4 neck-supported core & oblique waist moves injected into Days 2, 3, and 6.
   * **`🛷 เครื่องไถหน้าท้องและขา`** (`sliding ab glider machine.jpeg`): 3 back-safe short-range gliding core moves injected into Days 2, 4, and 6.
3. **3-Layer Data Protection & Week-Locked Dashboard (`📆 สัปดาห์ที่ 1–12`):**
   * Mirrors `appState` across `localStorage` + `IndexedDB` + portable `.json` / `FS13_` backup codes, includes a Dual-Mode Timer (`15–50 mins`), Bilingual Female Coach (`🇹🇭 TH` / `🇬🇧 EN`), and a 4-Slot Meal Randomizer & Lock engine.

## 📁 GitHub Repository Structure

```text
├── index.html                           # Complete standalone Web App + PWA (v13.9.4)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── GITHUB_UPDATE_GUIDE.md               # Step-by-step GitHub web & CLI update checklist
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 11 vertical infographic files (day1-day7 + 4 equipment guides)
```