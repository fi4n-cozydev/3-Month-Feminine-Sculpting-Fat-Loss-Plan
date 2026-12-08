# 3-Month Feminine Sculpting & Fat Loss Plan 🌸

A lightweight, smartphone-first single-file (`index.html`) interactive web application designed for a **3-Month (12-Week / 84-Day)** feminine body sculpting, belly fat loss, waist trimming, and trapezius/neck slimming journey.

Automatically crops and displays the **exact exercise illustrations from your 7-day Infographic cards** (`images/day1.jpg` – `images/day7.jpg`), paired with a real-time exercise countdown timer with synthesized Web Audio clock ticks and completion chimes, personalized onboarding & body measurement dashboard, and cross-platform PWA installation support (**iOS, Android, and HarmonyOS**).

## ✨ Key Features

1. **Automatic 7-Day Infographic Card Cropping (Zero User Upload Required)**

   * Automatically loads your 7 day card images (`images/day1.jpg` through `images/day7.jpg`) and crops every single one of the 19 exercise illustrations cleanly into its card and timer view—with zero user upload prompts or vector drawings.

2. **Smartphone-First One-Thumb UX Layout**

   * Fixed bottom navigation bar for effortless one-thumb switching between **7-Day Workout**, **Personal Dashboard**, and **Daily Nutrition**.

   * Large touch-friendly buttons (`≥ 44px`), sticky workout timer with side-by-side countdown clock, and full-width exercise cards optimized for mobile screens.

3. **First-Time Personalization & Custom Dashboard**

   * Prompts first-time users to enter their **name, age, height, starting weight, goal weight, and initial body measurements (waist, hip, neck)**.

   * Automatically calculates **BMI**, **Waist-to-Hip Ratio (WHR)**, personalized **daily calorie target**, and **daily water intake target**.

4. **Real-Time Workout Timer & Synthesized Web Audio Cues**

   * Tap any exercise card to load its cropped infographic pose, sets, reps, and timer automatically.

   * Includes automatic rest countdowns between sets, **Screen Wake Lock**, synthesized **second-by-second clock ticks**, final 5-second warning ticks, and **completion chimes**.

5. **Cross-Platform PWA Installable (iOS, Android & HarmonyOS)**

   * Dynamically generates app icons, favicon, and web app manifest for home-screen installation on **iOS Safari**, **Android Chrome**, and **HarmonyOS Huawei Browser**.

## 📁 GitHub Repository Structure

```
your-repo/
├── index.html          # Main smartphone-first web app (v10.0)
├── README.md           # Documentation & setup guide
└── images/             # Your 7 infographic day card images
    ├── day1.jpg        # Day 1 card (Glutes & Lower Body)
    ├── day2.jpg        # Day 2 card (Cardio & Waist Slimming)
    ├── day3.jpg        # Day 3 card (Neck Slimming & Posture)
    ├── day4.jpg        # Day 4 card (Active Recovery & Walking)
    ├── day5.jpg        # Day 5 card (Hip & Booty Sculpt)
    ├── day6.jpg        # Day 6 card (Belly Burn & Core Toning)
    └── day7.jpg        # Day 7 card (Rest, Neck Stretch & Recovery)
```

## 🚀 How to Deploy on GitHub Pages

1. Upload `index.html`, `README.md`, and the `images/` folder (`day1.jpg` – `day7.jpg`) to your GitHub repository.

2. Go to **Settings** → **Pages**, select **Deploy from a branch** (`main` / `/root`), and click **Save**.

3. Open your GitHub Pages link on your smartphone and tap **"📲 ติดตั้ง"** to add the app to your home screen.

## 📋 Changelog

### Version 10.0 Automatic Infographic Crop Edition (Latest)

* **Zero User Upload UI & Automatic Pose Cropping:** Removed all user-facing file-upload buttons and boxes. The app automatically loads `images/day1.jpg`–`images/day7.jpg` and crops all 19 exercises directly into their display slots.

### Version 5.0 – 9.1

* Added Smartphone-First one-thumb bottom navigation bar, mobile audio unlock (`Web Audio API`), Screen Wake Lock fallback, and first-time user onboarding modal.

### Version 1.0 – 3.0

* Initial release with 7-day workout schedule, Web Audio countdown timer, 12-week progress dashboard, daily meal checklist, and PWA installability.