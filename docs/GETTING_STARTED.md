# Getting Started & Deployment Guide (v13.3.1) 🌸

## 1. Local Preview

1. Download or clone the repository files (`index.html`, `README.md`, `CHANGELOG.md`, `docs/`, and `images/`).
2. Double-click `index.html` to open it in **Google Chrome**, **Apple Safari**, **Microsoft Edge**, or **Huawei Browser**.
3. On first launch, complete the **โปรไฟล์ & สัดส่วนเริ่มต้น** modal so the app can calculate your daily calorie budget and hydration target.

## 2. Folder `images/` Setup (8 Vertical Infographic Files)

Place these **8 vertical poster files** inside the `images/` folder (supports `.jpg`, `.png`, or `.jpeg`):
* `images/day1.jpg` through `images/day7.jpg` — 7-day vertical workout infographic posters (the app automatically crops out the text and displays only the character pose illustrations via Canvas or CSS Background fallback).
* `images/slideboard_guide.jpg` — 4-pose vertical **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board)** poster (automatically cropped to character illustrations for Days 1, 2, 5, and 6).

*(Note: Even if `images/` is empty, the app automatically renders inline SVG vector illustrations for all 24 exercises.)*

## 3. Bilingual Female Voice Coach (`🇹🇭 TH` / `🇬🇧 EN`)

* Tap **`🇹🇭 TH`** / **`🇬🇧 EN`** in the top header or inside the Training Studio box to switch between **Thai Female Coach** and **English Female Coach** at any time.
* Tap **`🔔 เทสเสียง`** to warm up your browser's speech engine and hear a live encouragement greeting.

## 4. Deploying to GitHub Pages

1. Commit and push `index.html`, `README.md`, `CHANGELOG.md`, `docs/`, and `images/` to your GitHub repository.
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.
4. Open the generated GitHub Pages URL on your phone and tap **📲 ติดตั้ง** to add the app to your Home Screen.