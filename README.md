# 3-Month Feminine Sculpting & Fat Loss Plan (v13.5.0) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.5.0

1. **Exact Week-Locked Dashboard Check-In (`Fixes Week 1 + Week 2 Double Recording`):**
   * Added an explicit **Active Week Selector (`📆 สัปดาห์ที่ 1–12`)** directly inside the 7-Day Workout header (`appState.currentWeek`) and idempotent daily check-in tracking (`dailyCheckinLog`), ensuring completing a workout records strictly into `w{currentWeek}_d{day}` without ever jumping or double-marking the next week.
2. **Updated `day5.jpg` Auto-Crop for Single-Leg Glute Bridge (`สะพานสะโพกขาเดียว`):**
   * Added precision illustration bounding coordinates (`single_leg_bridge: [0.02, 0.21, 0.45, 0.24]`) so the bodyweight mat exercise crops cleanly without clipping the raised foot or bleeding into text.
3. **Warmer, Playful & Natural Bilingual Female AI Coach (`🇹🇭 TH` / `🇬🇧 EN`):**
   * Refined prosody (`rate: 0.95`, `pitch: 1.15`) with gentle breathing pauses, randomized encouraging cheer phrases, a 2-second pre-cue before switching sides on all 8 unilateral exercises, and a **`🔄 สลับซ้าย-ขวา`** HUD pill.
4. **Smart Dual-Mode Timer (`Pacing Check-In` vs. `Full Real-Time Duration 15–50 Mins`):**
   * Toggle between quick pacing rounds and full countdown timers (`15 / 18 / 40 / 50 mins`) on long cardio and mobility days.

## 📁 GitHub Repository Structure

```
├── index.html                           # Complete standalone Web App + PWA (v13.5.0)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 8 vertical infographic files (day1-day7 + slideboard_guide)
```