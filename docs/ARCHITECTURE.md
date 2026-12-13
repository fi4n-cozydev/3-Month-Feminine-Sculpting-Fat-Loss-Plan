# Technical Architecture & Engineering Design (v13.7.2) 🌸

## 1. Single-File Zero-Build Architecture
- **Self-Contained `index.html`:** Combines semantic HTML5, Tailwind CSS (via CDN), and modular vanilla ES6+ JavaScript in one file with zero external build tools or bundlers required.
- **Cross-Platform PWA Support:** Dynamically generates an inline SVG app icon (`180x180`) at runtime for iOS Safari, Android Chrome/Edge, and HarmonyOS Browser.

## 2. Core Engines
1. **3-Layer Data Persistence & Recovery Vault (`localStorage` + `IndexedDB` + Portable Backup):**
   - Mirrors `appState` into both `localStorage` (`feminine_sculpt_v13_state`) and `IndexedDB` (`FeminineSculptVaultDB`), requests `navigator.storage.persist()`, automatically restores from `IndexedDB` if `localStorage` is evicted, and provides `.json` file + `FS13_` Base64 backup code export/import.
2. **Week-Locked 84-Day Challenge & HTML5 Canvas Trend Chart:**
   - Binds daily workout completions directly to `appState.currentWeek` (`w{currentWeek}_d{day}`) via `recordCurrentWeekDayCompletion()` with idempotent daily logging (`dailyCheckinLog`).
3. **Smart Dual-Mode Workout Timer & Warm Bilingual Female Voice Coach:**
   - Supports per-exercise timer mode persistence (`appState.exerciseTimerModes`) for switching between quick pacing rounds and full-duration cardio/mobility timers (`15–50 mins`) alongside a warm Bilingual Female TTS Coach (`th-TH` & `en-US`).
4. **Pixel-Calibrated Illustration-Only Auto-Cropper (`<canvas>` + Inline `<svg viewBox>`):**
   - Crops pixel-exact character bounding boxes (`POSE_CROP_MAP` v13.7.2) from `images/day1.jpg`–`day7.jpg` and `images/slideboard_guide.jpg` using `<canvas>` on HTTP/HTTPS and Inline `<svg viewBox>` `<image>` rendering on `file://` so images never distort or hit CORS blocks.