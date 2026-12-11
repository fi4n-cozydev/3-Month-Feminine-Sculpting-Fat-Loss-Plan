# 3-Month Feminine Sculpting & Fat Loss Plan (v12.0.1) 🌸

[![Version](https://img.shields.io/badge/version-12.0.1-f43f5e.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/PWA-iOS%20%7C%20Android%20%7C%20HarmonyOS-0d9488.svg)](docs/GETTING_STARTED.md)
[![Single File](https://img.shields.io/badge/Architecture-Zero--Build%20Single%20HTML-7c3aed.svg)](docs/ARCHITECTURE.md)

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v12.0.1

1. **Hotfix & Complete 7-Day Exercise Data (`v12.0.1`):**
   * Fixed syntax parsing issues and restored all 20 exercises across Days 1–7 so every workout day, timer, and infographic illustration loads cleanly.
2. **Daily Meal Randomizer & Lock System (Hybrid Draft-to-Lock):**
   * Curated database of 16 low-sodium, fat-loss friendly meals across 4 daily slots (Breakfast, Lunch, Afternoon Snack, Dinner).
   * Randomize all 4 meals at once (`🎲 สุ่มเมนูทั้งวัน`) or swap individual slots (`🎲 เปลี่ยนมื้อนี้`) before locking.
   * Once confirmed (`🔒 ยืนยันแผนอาหารวันนี้`), the daily snapshot is locked to prevent retroactive data overwrites, displaying a live countdown until midnight (`00:00`) when the next day's meal plan unlocks.
3. **Unified Top Progress Bars Across All Tabs:**
   * Real-time visual progress bars at the top of **Workout**, **Dashboard**, and **Nutrition** tabs to boost daily motivation and habit completion.
4. **Thai Voice Coach (Web Speech Synthesis TTS) & Customizable Rest Timer:**
   * Speaks exercise names, 5-second warnings, rest cues, and set completion celebrations in Thai, paired with selectable rest durations (`15s–60s`) and `+15s` quick extensions.

## 📁 GitHub Repository Structure

```text
├── index.html               # Complete standalone Web App + PWA (v12.0.1)
├── README.md                # Repository overview & quick-start guide
├── CHANGELOG.md             # Full version history & release notes
├── docs/
│   ├── GETTING_STARTED.md   # Local preview, GitHub Pages deploy & PWA install guide
│   └── ARCHITECTURE.md      # Technical architecture, state schema & audio/crop engines
└── images/                  # (Optional) Original 7-day infographic cards (day1.jpg - day7.jpg)
```

## 🚀 Quick Start

1. Download or clone this repository.
2. Open `index.html` directly in any modern mobile or desktop browser, or deploy via **GitHub Pages** (`Settings → Pages → main / root`).
3. Tap **📲 ติดตั้ง** in the app header to install it onto your iOS, Android, or HarmonyOS home screen.