# Getting Started & Deployment Guide (v13.4.0) 🌸

## 1. Local Preview

1. Download or clone the repository files (`index.html`, `README.md`, `CHANGELOG.md`, `docs/`, and `images/`).
2. Double-click `index.html` to open it in **Google Chrome**, **Apple Safari**, **Microsoft Edge**, or **Huawei Browser**.
3. On first launch, complete the **โปรไฟล์ & สัดส่วนเริ่มต้น** modal so the app can calculate your daily calorie budget and hydration target.

## 2. Folder `images/` Setup (8 Vertical Infographic Files)

Place these **8 vertical poster files** inside the `images/` folder (supports `.jpg`, `.png`, or `.jpeg`):
* `images/day1.jpg` through `images/day7.jpg` — 7-day vertical workout infographic posters (the app automatically crops out the text and displays only the character pose illustrations via Canvas or CSS Background fallback).
* `images/slideboard_guide.jpg` — 4-pose vertical **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board)** poster (automatically cropped to character illustrations for Days 1, 2, 5, and 6).

## 3. Smart Dual-Mode Timer & Bilingual Female Coach (`🇹🇭 TH` / `🇬🇧 EN`)

* **Dual-Mode Timer:** When training on **Day 2 (Incline Walk)**, **Day 4 (Outdoor Walk / Mobility)**, or **Day 6 (Low-Impact Cardio)**, use the mode pills inside the Training Studio to switch between **3-Round Pacing Check-In** and **Full Real-Time Countdown (`15–50 mins`)**.
* **Alternating-Side Alerts:** On unilateral exercises (such as Donkey Kicks, Curtsy Lunges, Clamshells, Fire Hydrants, and Bird-Dog), the Female Coach automatically announces when to switch sides at the halfway mark.
* **Language Toggle:** Tap **`🇹🇭 TH`** / **`🇬🇧 EN`** in the header or Training Studio to switch between Thai and English Female Coach voices anytime.

## 4. Deploying to GitHub Pages

1. Commit and push `index.html`, `README.md`, `CHANGELOG.md`, `docs/`, and `images/` to your GitHub repository (you may safely delete the legacy `docs/MERACH_SKI_TRAINER_GUIDE.md` file).
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.