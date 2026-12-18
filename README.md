# Roz Ka Hisab – Smart Income & Expense Manager

Offline personal finance Android app (Capacitor). Daily earnings, salary, petrol,
household expenses, udhar (loans), budgets, savings goals and reports.
Hindi/English, light/dark theme, INR ₹, DD/MM/YYYY.

- All data is stored **on the phone only** (localStorage inside the app). No server, no login, works fully offline.
- App ID: `com.rozka.hisab` · Version 1.0 (versionCode 1)
- The whole app is one self-contained file: `www/index.html` (no build step, no CDN).

## Build APK (GitHub Actions)
Push to `main` (or run the workflow manually): `.github/workflows/build-apk.yml`
installs Capacitor 7, generates the Android project, copies the custom icon from
`android-res/`, builds a debug APK and uploads it as artifact `roz-ka-hisab-apk`
(`Roz-Ka-Hisab.apk`).

## Signing note
CI currently produces a **debug-signed** APK — fine for installing on your own phone.
Before Play Store release, add a permanent release keystore (like the Holy Bible app)
so updates install over previous versions without data loss, and build a signed AAB.

## Local preview
Open `www/index.html` in any browser, or serve the folder:
`python3 -m http.server -d www 8080`
