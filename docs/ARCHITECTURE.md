# Technical Architecture & Engineering Design (v13.2) 🌸

## 1. Single-File Zero-Build Architecture
- **Self-Contained `index.html`:** Combines semantic HTML5, Tailwind CSS (via CDN), and modular vanilla ES6+ JavaScript in one file with zero external build tools or bundlers required.
- **Cross-Platform PWA Support:** Dynamically generates an inline SVG app icon (`180x180`) and Web App Manifest (`Blob` URL) at runtime for iOS Safari, Android Chrome/Edge, and HarmonyOS Browser.

## 2. Core Engines
1. **Real-Time Workout Timer & Web Audio Synthesizer:**
   - Uses `setInterval` synchronized with Screen Wake Lock (`navigator.wakeLock`) so the phone display stays awake during sets.
   - Generates zero-asset sound cues (start chime, per-second clock ticks, 5-second urgent countdown ticks, and 4-note completion arpeggio) using the native `AudioContext` API, paired with Thai Voice Coach cues (`window.speechSynthesis`, `th-TH`).
2. **Vertical Row-by-Row Infographic Auto-Cropper & Vector Pose Fallback Engine:**
   - Loads 8 vertical infographic posters from `images/` (`day1.jpg`–`day7.jpg` and `slideboard_guide.jpg`, supporting `.jpg`, `.png`, and `.jpeg`) and slices each horizontal exercise row by normalized coordinates `(x, y, w, h)` onto an offscreen `<canvas>`.
   - Renders crisp inline SVG vector pose diagrams as an automatic fallback for all 20 bodyweight exercises and 4 **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board)** exercises whenever source images are absent.
3. **Hybrid Draft-to-Lock Nutrition Engine & Legacy State Migration:**
   - Stores daily selected meals, hydration count, and lock flags inside `localStorage` (`feminine_sculpt_v13_state`) keyed by local date (`YYYY-MM-DD`), with automatic migration from legacy keys (`v10`–`v12`).
4. **84-Day Challenge & HTML5 Canvas Trend Chart:**
   - Tracks weekly weight, waist, hip, and neck measurements and plots responsive HiDPI line charts directly on `<canvas>`.