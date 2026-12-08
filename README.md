# Little Brain Adventures 🦊

A colourful, mobile-first adventure puzzle game for children ages **5–8**.

## What's included

- Four worlds: Jungle Jumble, Shape Shore, Memory Meadow and Number Mountain
- Three levels per world
- Pattern, shape, memory and number/logic puzzles
- Hints, retries and positive feedback
- Stars, level unlocks, badges and progress screen
- Local progress saving with `localStorage`
- Parent corner protected by a simple arithmetic check
- Responsive layout for phones, tablets and desktop
- PWA manifest and app icon
- Capacitor configuration for Android and iOS
- GitHub Actions workflows for web build, Android debug APK and iOS Simulator build

## Run locally

Requirements: Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Build for the web

```bash
npm run build
npm run preview
```

The production files are generated in `dist/`.

## Upload to GitHub

1. Create a new empty repository on GitHub.
2. Extract this ZIP file.
3. Open a terminal in the extracted `little-brain-adventures` folder.
4. Run:

```bash
git init
git add .
git commit -m "Initial Little Brain Adventures app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your own GitHub repository URL.

## Android

The GitHub Actions workflow `.github/workflows/android-build.yml` builds a **debug APK** when manually triggered or when a `v*` tag is pushed.

To build locally:

```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```

Build/run from Android Studio. A debug APK is not suitable for Play Store release. For publishing, configure a secure release signing key and a signed Android App Bundle (AAB); never commit signing keys or passwords to GitHub.

## iPhone / iOS

iOS builds require macOS and Xcode. The included workflow creates an iOS Simulator build, not an App Store-signed IPA.

```bash
npm install
npm run build
npx cap add ios
npx cap sync ios
npx cap open ios
```

Use Xcode with an Apple Developer account to configure signing and prepare an App Store release.

## Important notes

- This starter stores progress on the current device/browser. Clearing browser/app data can erase progress.
- No account, cloud sync, advertising SDK, chat, or external API is included.
- The parent arithmetic gate is a basic convenience barrier, not a secure parental-control system.
- Review the game with children and guardians before public release.
