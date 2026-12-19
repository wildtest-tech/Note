# Daybook — Android APK Build Guide

This folder packages **Daybook** (personal diary & notes app) with **Capacitor** and a **GitHub Actions** workflow so GitHub builds your `.apk` in the cloud — no Android Studio or heavy local SDK installs required.

## Project Structure

- `www/index.html` — The complete Daybook app (works offline, saves entries in `localStorage`)
- `package.json` — Minimal Capacitor 7 dependencies
- `capacitor.config.json` — App name (`Daybook`), package ID (`com.daybook.diary`), and web folder (`www`)
- `.github/workflows/build-apk.yml` — Cloud build workflow that generates `daybook-debug-apk`

## How to Get Your APK

1. **Create a new GitHub repository** (for example, `daybook-diary`, public or private).
2. **Upload or push all files in this folder** to the `main` branch — **make sure to include the hidden `.github/workflows/build-apk.yml` file**.
   - Using Git from Termux:
     ```bash
     cd /data/user/0/ai.antigem/files/home/projects/daybook
     git init -b main
     git add .
     git commit -m "Initial Daybook app"
     git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
     git push -u origin main
     ```
3. **Wait for the build**:
   - Open your repo on GitHub → tap the **Actions** tab.
   - Wait for **Build Android APK** to turn green (usually ~3–5 minutes on the first run).
   - You can also re-run it anytime manually via **Actions → Build Android APK → Run workflow**.
4. **Download & install**:
   - Open the finished workflow run → scroll to **Artifacts** → download **`daybook-debug-apk`**.
   - Extract the `.zip` file to get `app-debug.apk`.
   - Tap `app-debug.apk` on your Android phone to install (allow "Install unknown apps" for your file manager/browser if prompted).

## Moving Existing Entries

If you already wrote entries inside the chat preview:
1. Open the chat preview → tap the **Download / Export** icon → copy **JSON Backup**.
2. Open the installed **Daybook** APK → **Download / Export** icon → paste → **Import JSON**.

## Customizing

- **App name / ID**: Edit `appName` and `appId` in `capacitor.config.json`.
- **App code**: Edit `www/index.html` and push again to trigger a fresh APK build.
