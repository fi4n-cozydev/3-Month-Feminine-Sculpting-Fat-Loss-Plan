# 3-Month Feminine Sculpting & Fat Loss Plan (v13.2) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.2

1. **Exact Vertical Row-by-Row Infographic Auto-Crop (`day1.jpg`–`day7.jpg` + `slideboard_guide.jpg`):**
   * Calibrated the `POSE_CROP_MAP` coordinates to match the vertical stacked layout of all 7 daily workout posters and the matching 4-pose vertical **`slideboard_guide.jpg`** infographic.
   * Synchronized all 20 bodyweight exercises and 4 **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board)** exercises directly with the original poster sequences.
2. **Automatic Legacy Storage Migration (`v10` / `v11` / `v12` → `v13.2`):**
   * Automatically detects and migrates existing user profiles, 84-day challenge check-ins, body measurements, and meal logs when upgrading from older versions so zero progress is ever lost.
3. **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board) Optional Mode:**
   * Toggle **`🎿 บอร์ดสไลด์พิลาทิส: เปิด/ปิด`** above the 7-day schedule to add 4 MTF-safe exercises (Days 1, 2, 5, and 6). Full routine guide: [`docs/PILATES_SLIDE_BOARD_GUIDE.md`](docs/PILATES_SLIDE_BOARD_GUIDE.md).
4. **Daily Meal Randomizer & Lock System + Unified Progress Bars:**
   * 16 low-sodium fat-loss meals across 4 daily slots (`🎲 สุ่มเมนูทั้งวัน`, `🎲 เปลี่ยนมื้อนี้`, `🔒 ยืนยันแผนอาหารวันนี้`), top progress bars on every screen, and Thai Voice Coach (TTS).

## 📁 GitHub Repository Structure

```
├── index.html                           # Complete standalone Web App + PWA (v13.2)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 8 vertical infographic files (day1-day7 + slideboard_guide)
```

## 🚀 Quick Start

1. Upload all updated files (`index.html`, `README.md`, `CHANGELOG.md`, `docs/`) and your 8 vertical infographic images (`day1.jpg`–`day7.jpg` + `slideboard_guide.jpg`) into `images/` on your GitHub Repository.
2. Deploy via **GitHub Pages** (`Settings → Pages → main / root`) or open `index.html` directly in any browser.
3. Tap **📲 ติดตั้ง** in the top header to install it onto your iOS, Android, or HarmonyOS home screen.