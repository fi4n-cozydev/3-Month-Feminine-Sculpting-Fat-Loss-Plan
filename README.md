# 3-Month Feminine Sculpting & Fat Loss Plan (v13.1) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.1

1. **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board) + Auto-Crop Infographic Integration:**
   * Clean, streamlined UI with brand-free equipment naming (**`บอร์ดสไลด์พิลาทิส`**) and an optional **`🎿 บอร์ดสไลด์พิลาทิส: เปิด/ปิด`** toggle right above the 7-day schedule.
   * Integrates **4 MTF-safe exercises** analyzed from real workout demonstrations:
     * **Day 1:** คุกเข่าสไลด์หนีบต้นขาใน & อุ้งเชิงกราน (`Kneeling Inner-Thigh Glide`)
     * **Day 2:** ยืนสไลด์สกีเบิร์นไขมันหน้าท้อง (`Standing Ski-Glide Cardio Flow`)
     * **Day 5:** สควอตสไลด์ปั้นสะโพก & ก้น (`Squat-Hold Side Slide`)
     * **Day 6:** คุกเข่าตั้งศอกสไลด์หน้าท้องเลข 11 (`Kneeling Forearm Ab-Slide`)
   * **Unified Auto-Crop Image Engine (`8` files in `images/`):** Place `day1.jpg`–`day7.jpg` (or `.png`) and your 4-pose Pilates Slide Board infographic `slideboard_guide.jpg` (or `.png` / `.jpeg`) inside `images/`—the app automatically crops and displays every single pose across the schedule and timer studio (with crisp inline SVG vector fallbacks).
   * Routine guide available at [`docs/PILATES_SLIDE_BOARD_GUIDE.md`](docs/PILATES_SLIDE_BOARD_GUIDE.md).
2. **Daily Meal Randomizer & Lock System (Hybrid Draft-to-Lock):**
   * Curated database of 16 low-sodium, fat-loss friendly meals across 4 daily slots (`มื้อเช้า`, `มื้อกลางวัน`, `มื้อว่างบ่าย`, `มื้อเย็น`) with full-day shuffle (`🎲 สุ่มเมนูทั้งวัน`), single-slot swap (`🎲 เปลี่ยนมื้อนี้`), and daily confirmation lock (`🔒 ยืนยันแผนอาหารวันนี้`).
3. **Unified Top Progress Bars & Thai Voice Coach (TTS):**
   * Real-time progress bars at the top of **Workout**, **Dashboard**, and **Nutrition** tabs paired with spoken Thai audio cues and customizable rest timers (`15s–60s`).

## 📁 GitHub Repository Structure

```
├── index.html                           # Complete standalone Web App + PWA (v13.1)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 8 infographic source files (day1-day7 + slideboard_guide)
```

## 🚀 Quick Start

1. Upload all updated files (`index.html`, `README.md`, `CHANGELOG.md`, `docs/`) and your 8 infographic images (`day1.jpg`–`day7.jpg` + `slideboard_guide.jpg`) to your GitHub Repository.
2. Deploy via **GitHub Pages** (`Settings → Pages → main / root`) or open `index.html` directly in any browser.
3. Tap **📲 ติดตั้ง** in the top header to install it onto your iOS, Android, or HarmonyOS home screen.