# Getting Started & Deployment Guide

## 1. Local Preview
No Node.js, npm, or build tools are required. Simply open `index.html` in any modern browser (Chrome, Safari, Edge, Firefox, or Huawei Browser).

> **Tip:** To allow the automatic `images/day1.jpg`–`day7.jpg` canvas cropper to read local image files without browser `file://` CORS restrictions, serve the folder using a lightweight local server (e.g., VS Code Live Server or `python3 -m http.server 8080`).

## 2. Deploying to GitHub Pages
1. Push all repository files (`index.html`, `README.md`, `CHANGELOG.md`, `docs/`, and optional `images/`) to the `main` branch on GitHub.
2. Navigate to **Repository Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Your app will be live within ~60 seconds at `https://<your-username>.github.io/<your-repo>/`.

## 3. Installing as a Mobile App (PWA)
- **iOS (Safari):** Tap the **Share** icon at the bottom → **Add to Home Screen**.
- **Android (Chrome):** Tap the **⋮** menu → **Install app** (or tap the **📲 ติดตั้ง** button in the top bar).
- **HarmonyOS (Huawei Browser):** Tap **⋮ / ☰** → **Add to Home screen**.