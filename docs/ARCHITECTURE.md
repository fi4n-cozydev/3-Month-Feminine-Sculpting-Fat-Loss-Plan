# Technical Architecture

## 1. Zero-Build Single-File Design
The entire application lives inside `index.html` using semantic HTML5, Tailwind CSS (via CDN), and vanilla ES6+ JavaScript. This eliminates bundler complexity and ensures instant loading on GitHub Pages and mobile devices.

## 2. Dual Visual Pose Pipeline
1. **Primary Infographic Auto-Cropper:** On `window.onload`, `autoLoadAndCropAllDayCards()` attempts to load `images/day1.jpg` through `images/day7.jpg`. Each loaded image is sliced via offscreen `<canvas>` using normalized bounding coordinates (`INFOGRAPHIC_POSE_CROPS`) into high-resolution PNG data URLs.
2. **Vector Pose Fallback:** If `images/dayX.jpg` is missing, `renderVectorPoseIllustration()` renders clean, color-coded SVG exercise posture guides so every card remains visually informative.

## 3. Dual Audio & Voice Engine
- **Synthesized Web Audio (`AudioContext`):** Generates zero-latency clock ticks (`820Hz` normal, `1050Hz` final 5 seconds) and a 4-note major chord completion chime without external MP3 dependencies.
- **Thai Speech Synthesis (`window.speechSynthesis`):** Provides spoken coaching cues in `th-TH` while keeping Screen Wake Lock active (`navigator.wakeLock`).

## 4. Client-Side Storage Schema (`localStorage`)
State is persisted under key `mtf_sculpt_plan_v11` and supports full JSON export/import backup from the Dashboard tab.