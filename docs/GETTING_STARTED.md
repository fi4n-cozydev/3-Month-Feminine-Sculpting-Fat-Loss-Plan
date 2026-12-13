# Getting Started & Deployment Guide (v13.5.0) 🌸

## 1. Local Preview

1. Download or clone the repository files (`index.html`, `README.md`, `CHANGELOG.md`, `docs/`, and `images/`).
2. Double-click `index.html` to open it in **Google Chrome**, **Apple Safari**, **Microsoft Edge**, or **Huawei Browser**.
3. On first launch, complete the **โปรไฟล์ & สัดส่วนเริ่มต้น** modal so the app can calculate your daily calorie budget and hydration target.

## 2. Folder `images/` Setup (8 Vertical Infographic Files)

Place these **8 vertical poster files** inside the `images/` folder (supports `.jpg`, `.png`, or `.jpeg`):
* `images/day1.jpg` through `images/day7.jpg` — 7-day vertical workout infographic posters (including the updated `day5.jpg` featuring **Single-Leg Glute Bridge**). The app automatically crops out all text and displays only the character pose illustrations.
* `images/slideboard_guide.jpg` — 4-pose vertical **บอร์ดสไลด์พิลาทิส (Auto-Rebound Pilates Slide Board)** poster for Days 1, 2, 5, and 6.

## 3. Active Week Selector & Dashboard Sync (`📆 สัปดาห์ที่ 1–12`)

* Use the **`📆 สัปดาห์ที่ 1 / 12`** dropdown at the top of the 7-Day Workout section to select which week of the 3-month challenge you are currently training.
* Completing all exercises for the day or tapping **`✅ บันทึกว่าฝึกครบทั้งวันแล้ว`** records your progress strictly into that active week (`w{week}_d{day}`) on the 84-day Dashboard grid.

## 4. Deploying to GitHub Pages

1. Commit and push `index.html`, `README.md`, `CHANGELOG.md`, `docs/`, and `images/` to your GitHub repository (you may safely delete the legacy `docs/MERACH_SKI_TRAINER_GUIDE.md` file).
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.