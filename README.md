# 3-Month Feminine Sculpting & Fat Loss Plan (v13.4.0) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.4.0

1. **Smart Dual-Mode Timer (`Pacing Check-In` vs. `Full Real-Time Duration 15–50 Mins`):**
   * For long cardio and mobility sessions (**Day 2 Incline Walk**, **Day 4 Outdoor Walk**, **Day 4 Child's Pose Mobility**, and **Day 6 Low-Impact Cardio**), users can now toggle directly inside the Training Studio between **Quick Pacing Mode (`3 rounds × 50–60s`)** and **Full Real-Time Duration Mode (`15 / 18 / 40 / 50 mins`)** with automatic 5-minute milestone encouragement and silent ticks during long intervals.
2. **Alternating-Side & Multi-Pose Transition Voice Cues:**
   * Added automatic halfway voice reminders from the **Bilingual Female AI Coach (`🇹🇭 TH` / `🇬🇧 EN`)** to switch left/right sides on all 7 unilateral exercises (`Donkey Kicks`, `Curtsy Lunges`, `Upper Trapezius Stretch`, `Clamshells`, `Fire Hydrants`, `Squat-Hold Side Slide`, `Bird-Dog`) plus a 30-second pose transition prompt on Day 7 (`Seated Forward Fold → Child's Pose`).
3. **Dual-Layer Illustration-Only Auto-Crop (`Zero Text Overlap`) & Training HUD Pills:**
   * Extracts pure character pose illustrations from `images/day1.jpg`–`images/day7.jpg` and `images/slideboard_guide.jpg` via Canvas + CSS Background fallback, paired with clear `Sets • Reps • Duration • Real Goal` prescription pills inside the Training Studio.
4. **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board) Optional Mode:**
   * Toggle **`🎿 บอร์ดสไลด์พิลาทิส: เปิด/ปิด`** to integrate 4 MTF-safe exercises (Days 1, 2, 5, 6), with automatic `localStorage` migration from `v10`–`v12`.

## 📁 GitHub Repository Structure

```
├── index.html                           # Complete standalone Web App + PWA (v13.4.0)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 8 vertical infographic files (day1-day7 + slideboard_guide)
```