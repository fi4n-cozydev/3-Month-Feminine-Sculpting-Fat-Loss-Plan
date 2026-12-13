# Technical Architecture & Engineering Design (v13.8.0) 🌸

## 1. Single-File Zero-Build Architecture
- **Self-Contained `index.html`:** Combines semantic HTML5, Tailwind CSS (via CDN), and modular vanilla ES6+ JavaScript in one file with zero external build tools or bundlers required.
- **Cross-Platform PWA Support:** Dynamically generates an inline SVG app icon (`180x180`) and Web App Manifest (`Blob` URL) at runtime for iOS Safari, Android Chrome/Edge, and HarmonyOS Browser.

## 2. Core Engines
1. **3-Layer Data Protection & Auto-Recovery Vault (`localStorage` + `IndexedDB` + Portable Backup):**
   - Mirrors `appState` into both `localStorage` (`feminine_sculpt_v13_state`) and `IndexedDB` (`FeminineSculptVaultDB`), requests `navigator.storage.persist()`, automatically restores from `IndexedDB` if `localStorage` is evicted, and provides `.json` file + `FS13_` Base64 backup code export/import.
2. **Week-Locked 84-Day Challenge & HTML5 Canvas Trend Chart:**
   - Binds daily workout completions directly to `appState.currentWeek` (`w{currentWeek}_d{day}`) with idempotent daily logging (`dailyCheckinLog`).
3. **Smart Dual-Mode Workout Timer & Bilingual Female Voice Coach:**
   - Supports per-exercise timer mode persistence (`appState.exerciseTimerModes`) allowing users to switch between quick pacing rounds and full-duration cardio/mobility timers (`15–50 mins`) alongside a Bilingual Female TTS Coach (`th-TH` & `en-US`).
4. **Automatic Dual-Layer Illustration-Only Auto-Cropper:**
   - Automatically loads the 8 vertical infographic posters from `images/` (`day1.jpg`–`day7.jpg` and `slideboard_guide.jpg`) and crops pure character artwork bounding boxes onto an offscreen `<canvas>` with automatic CSS `background-position` fallback (`cssFallbackPoseMap`).