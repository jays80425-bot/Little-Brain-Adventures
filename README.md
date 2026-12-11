# Little Brain Adventures 🦊

A cheerful, mobile-first adventure puzzle game for children ages **5–8**, designed to run in a browser and be packaged for Android and iOS with Capacitor.

## Game contents

- **Jungle Jumble** — visual pattern puzzles
- **Shape Shore** — shape recognition challenges
- **Memory Meadow** — matching-card game
- **Number Mountain** — counting and simple logic puzzles
- Three levels per world, stars, unlockable worlds, hints, retries and a progress screen
- Child-friendly feedback, large touch targets and responsive layouts
- Local progress saved on the device using `localStorage`
- No login, ads, chat, external APIs or tracking SDKs

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Production web build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`.

## GitHub Actions

Workflows are stored in `.github/workflows/`:

- **Web build** runs on pushes and pull requests to `main`. It uploads the production `dist/` folder as an artifact.
- **Android debug APK** runs manually from the Actions tab or when a `v*` tag is pushed. It uploads a debug APK artifact.
- **iOS Simulator** runs manually from the Actions tab on a macOS runner. It uploads the simulator build.

Open the repository's **Actions** tab to view workflow runs and download artifacts.

## Android with Capacitor

For a local Android project:

```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```

Use Android Studio to run the app or create a release. The included GitHub workflow creates a **debug APK**, not a Play Store release. Publishing requires a securely configured release signing key and a signed Android App Bundle (AAB). Never commit signing keys or passwords.

## iPhone / iOS with Capacitor

iOS builds require macOS and Xcode:

```bash
npm install
npm run build
npx cap add ios
npx cap sync ios
npx cap open ios
```

The included workflow builds for the iOS Simulator only. App Store distribution requires Xcode signing and an Apple Developer account.

## Data and child-safety notes

- Progress is stored locally on the device. Clearing app/browser data can erase it.
- There is no cloud sync or child account in this starter.
- The parent arithmetic check is a basic convenience barrier, not a secure parental-control system.
- Review the content and test the experience with parents/guardians before public release.
