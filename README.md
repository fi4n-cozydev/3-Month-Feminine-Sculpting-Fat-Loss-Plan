# 3-Month Feminine Sculpting & Fat Loss Plan (v13.6.0) 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

## ✨ What's New in v13.6.0

1. **3-Layer Data Protection & Vault Backup (`localStorage` + `IndexedDB` + JSON/Code Export):**
   * Automatically mirrors every check-in, body measurement, and nutrition log into **`IndexedDB`** alongside **`localStorage`**, requests **`navigator.storage.persist()`** protection, and auto-recovers data if `localStorage` is ever cleared.
   * Added a **Backup & Restore Vault** inside the Dashboard allowing one-tap **`.json` file download/import** and **copyable backup codes (`FS13_...`)** for effortless device transfers.
   * Added a **Smart Storage Guard** banner that warns users when opening inside temporary chat browsers (LINE / Facebook) or non-standalone iOS Safari.
2. **Exact Week-Locked Dashboard Check-In (`📆 สัปดาห์ที่ 1–12`):**
   * Explicit active week selector (`appState.currentWeek`) and idempotent daily logging (`dailyCheckinLog`) prevent cross-week double check-ins.
3. **Updated `day5.jpg` Single-Leg Glute Bridge & Warm Bilingual Female Coach (`TH` / `EN`):**
   * Precision illustration-only auto-cropping across all 24 poses and natural, encouraging female voice prompts with 2-second side-switch pre-warnings.

## 📁 GitHub Repository Structure

```
├── index.html                           # Complete standalone Web App + PWA (v13.6.0)
├── README.md                            # Repository overview & quick-start guide
├── CHANGELOG.md                         # Full version history & release notes
├── docs/
│   ├── GETTING_STARTED.md               # Local preview, GitHub Pages deploy & PWA install guide
│   ├── ARCHITECTURE.md                  # Technical architecture, state schema & audio/crop engines
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # Dedicated 4-pose MTF routine for Pilates Slide Board
└── images/                              # 8 vertical infographic files (day1-day7 + slideboard_guide)
```