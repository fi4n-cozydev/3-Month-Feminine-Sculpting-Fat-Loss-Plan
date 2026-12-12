# Technical Architecture & Engineering Design (v13.3.1) 🌸

## 1. Single-File Zero-Build Architecture
- **Self-Contained `index.html`:** Combines semantic HTML5, Tailwind CSS (via CDN), and modular vanilla ES6+ JavaScript in one file with zero external build tools or bundlers required.
- **Cross-Platform PWA Support:** Dynamically generates an inline SVG app icon (`180x180`) and Web App Manifest (`Blob` URL) at runtime for iOS Safari, Android Chrome/Edge, and HarmonyOS Browser.

## 2. Core Engines
1. **Real-Time Workout Timer, Prescription HUD & Bilingual Female Voice Coach:**
   - Displays structured **Sets**, **Target Reps**, and **Duration** pills directly inside `#timer-studio` synchronized with Screen Wake Lock (`navigator.wakeLock`).
   - Synthesizes zero-asset Web Audio ticks and completion chimes alongside a Bilingual Female TTS Coach (`window.speechSynthesis`, `th-TH` & `en-US`) with automatic female voice selection (`pickBestFemaleVoice`) and mid-set motivational encouragement.
2. **Dual-Layer Illustration-Only Auto-Cropper & Vector Pose Fallback Engine:**
   - Loads 8 vertical infographic posters from `images/` (`day1.jpg`–`day7.jpg` and `slideboard_guide.jpg`) and crops pure character artwork bounding boxes (`x, y, w, h`) onto an offscreen `<canvas>` with zero text bleed.
   - Automatically falls back to proportional CSS `background-position` / `background-size` cropping (`cssFallbackPoseMap`) when opened via local `file://` URLs where browsers taint `<canvas>` exports, and renders crisp inline SVG vector pose diagrams whenever source images are absent.
3. **Hybrid Draft-to-Lock Nutrition Engine & Legacy State Migration:**
   - Stores daily selected meals, hydration count, and lock flags inside `localStorage` (`feminine_sculpt_v13_state`) keyed by local date (`YYYY-MM-DD`), with automatic migration from legacy keys (`v10`–`v12`).
4. **84-Day Challenge & HTML5 Canvas Trend Chart:**
   - Tracks weekly weight, waist, hip, and neck measurements and plots responsive HiDPI line charts directly on `<canvas>`.