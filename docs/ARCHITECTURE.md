# Technical Architecture (`v12.0.1`)

## 1. Zero-Build Single-File Design
The entire application is encapsulated within `index.html` using:
- **Tailwind CSS (CDN)** with custom theme tokens (`roseSoft`, `sageSoft`, `lavenderSoft`) and the `Prompt` Thai Google Font.
- **Vanilla ES6+ JavaScript** with zero external framework dependencies, ensuring instant offline-capable execution once cached.
- **Dynamic PWA Generator:** Generates a 512×512 PNG app icon and Web App Manifest `Blob` URL at runtime via HTML5 `<canvas>`, enabling native home-screen installation on iOS Safari, Android Chrome, and HarmonyOS Browser.

## 2. Core Engines
1. **Workout Timer & Wake Lock Engine:**
   - Uses `setInterval` (1,000 ms ticks) paired with `navigator.wakeLock.request('screen')` to prevent mobile screen sleep during active sets.
   - Synthesizes real-time clock ticks and completion chimes using the **Web Audio API** (`AudioContext`) alongside **Web Speech Synthesis (`th-TH`)** voice coaching.
2. **Infographic Auto-Cropper + Vector Fallback:**
   - Attempts to load `images/day1.jpg` through `images/day7.jpg` (`.jpg` or `.png`), cropping each exercise box by normalized coordinates `(x, y, w, h)` onto an offscreen canvas.
   - Gracefully falls back to inline SVG vector pose illustrations if local infographic images are not present.
3. **Hybrid Draft-to-Lock Nutrition Engine:**
   - Stores daily nutrition snapshots under `appState.dailyMeals["YYYY-MM-DD"]`.
   - Allows unlimited full-day or single-slot randomization while `isLocked === false`. Once `confirmAndLockTodayMeals()` sets `isLocked = true`, mutation controls are replaced by a live countdown until `00:00` local time.

## 3. `localStorage` Schema (`mtf_sculpt_plan_v12`)
```json
{
  "hasOnboarded": true,
  "restSeconds": 30,
  "voiceCoachEnabled": true,
  "profile": {
    "name": "โปรไฟล์ของฉัน",
    "age": 30,
    "height": 159,
    "startWeight": 70.0,
    "goalWeight": 60.0
  },
  "selectedDay": 1,
  "selectedPhase": 1,
  "completedExercises": { "2026-12-11_d1_e1": true },
  "challengeDays": { "w1_d1": true },
  "measurements": [
    { "week": 0, "date": "เริ่มต้นคอร์ส", "weight": 70.0, "waist": null, "hip": null, "neck": null }
  ],
  "dailyMeals": {
    "2026-12-11": {
      "water": 4,
      "isLocked": true,
      "selectedMeals": { "...": "..." },
      "meal_breakfast": true
    }
  }
}
```