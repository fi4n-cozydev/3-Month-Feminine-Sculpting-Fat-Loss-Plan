# Getting Started & Deployment Guide (v13.9.4) 🌸

## 1. Local Preview & Data Safety

1. Download or clone the repository files (`index.html`, `README.md`, `CHANGELOG.md`, `GITHUB_UPDATE_GUIDE.md`, `docs/`, and `images/`).
2. Double-click `index.html` to open it in **Google Chrome**, **Apple Safari**, **Microsoft Edge**, or **Huawei Browser**.
3. On first launch, complete the **โปรไฟล์ & สัดส่วนเริ่มต้น** modal so the app can calculate your daily calorie budget and hydration target.
4. **Preventing Data Loss:** On iPhone/iPad (Safari), tap **Share → Add to Home Screen** so iOS treats the app as standalone and never evicts storage after 7 days. You can also download a `.json` backup or copy your `FS13_` backup code anytime from the **Dashboard** tab.

## 2. Folder `images/` Setup (11 Vertical Infographic Files)

Keep these **11 vertical poster files** inside your `images/` folder (the app loads, URL-encodes spaces if present, and crops them automatically using calibrated `POSE_CROP_MAP` coordinates):
* `images/day1.jpg` through `images/day7.jpg` — 7-day vertical workout infographic posters matching the exact 7-day routine (`day3.jpg` contains all 4 neck/posture/clamshell exercises; `day5.jpg` features Single-Leg Glute Bridge & Fire Hydrants).
* `images/slideboard_guide.jpg` — 4-pose vertical **บอร์ดสไลด์พิลาทิส** poster.
* `images/kettlebell.jpeg` — 4-pose vertical **ท่าฝึกเคตเทิลเบลล์ 8 กก.** poster.
* `images/ab_crunch.jpeg` — 4-pose vertical **ท่าฝึกเครื่องซิตอัพหน้าท้อง AB Crunch** poster.
* `images/sliding ab glider machine.jpeg` — 3-pose vertical **ท่าฝึกเครื่องไถหน้าท้องและขา (เซฟหลังและข้อต่อ)** poster.

## 3. Deploying to GitHub Pages

1. Commit and push `index.html`, `README.md`, `CHANGELOG.md`, `GITHUB_UPDATE_GUIDE.md`, `docs/`, and `images/` to your GitHub repository.
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.