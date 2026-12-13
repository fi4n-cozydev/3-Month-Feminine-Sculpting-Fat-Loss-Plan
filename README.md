# 3-Month Feminine Sculpting & Fat Loss Plan (v13.8.0) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.8.0

1. **100% Automatic Illustration-Only Auto-Crop (`images/day1.jpg`–`day7.jpg` & `images/slideboard_guide.jpg`):**
   * Built directly on the proven `v13.4.0` automatic image loader and dual-layer Canvas + CSS Background cropper — zero manual file-picker buttons needed.
   * Updated Day 5 (`images/day5.jpg`) to **Single-Leg Glute Bridge (สะพานสะโพกขาเดียว)** with alternating left/right coach cues.
2. **3-Layer Data Protection & Auto-Recovery Vault (`localStorage` + `IndexedDB` + `.json` / `FS13_` Backup Codes):**
   * Mirrors all workout check-ins, body measurements, and nutrition logs into **`IndexedDB`** alongside **`localStorage`**, requests **`navigator.storage.persist()`**, and supports one-click `.json` export/import or `FS13_` portable backup codes inside the Dashboard.
3. **Week-Locked Dashboard Check-In (`📆 สัปดาห์ที่ 1–12`):**
   * Explicit active week selector (`appState.currentWeek`) ensures daily check-ins always map accurately to the chosen week without duplicate multi-week counting.
4. **Full `v13.4.0` Studio Features Preserved:**
   * Smart Dual-Mode Timer (`Pacing Check-In` vs. `Full Real-Time 15–50 Mins`), Bilingual Female AI Coach (`🇹🇭 TH` / `🇬🇧 EN`), **บอร์ดสไลด์พิลาทิส (`🎿 เปิด/ปิด`)**, and Draft-to-Lock 4-Slot Meal Randomizer.

## 📁 GitHub Repository Structure

```text
├── index.html                           # Complete standalone Web App + PWA (v13.8.0)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 8 vertical infographic files (day1-day7 + slideboard_guide)
```