# UPGRADE 2.0 — Setup & Android build

## What is included
- Responsive glassmorphism UI with animated transitions and reduced-motion support.
- Daily habits with edit/delete and completion tracking.
- XP, levels and optional daily social/wellbeing/productivity quests.
- Movement/activity logging, meal journal, daily reflections.
- Weekly consistency insights and focus timer.
- Local-first storage and JSON export.
- Firebase email/password authentication + Firestore cloud sync once configured.
- PWA manifest/service worker and Capacitor Android wrapper.
- GitHub Actions workflow that builds a debug APK.

## 1) Configure real email login and cloud sync (Firebase, not Supabase)
1. Create a project at https://console.firebase.google.com/.
2. Add a **Web app** to the Firebase project and copy its web configuration.
3. In Authentication → Sign-in method, enable **Email/Password**.
4. Create a Firestore database.
5. Paste the Web App config into `firebase-config.js` (and the copy in `www/firebase-config.js`).
6. In Firestore Rules, publish the contents of `firestore.rules`.
7. Deploy the site over HTTPS. Email registration, login, password reset and cloud sync then become available.

The app never asks for a password in local-only mode. Do not paste Firebase Admin SDK keys or service-account credentials into frontend files. Firebase web config is public by design; security comes from Authentication and Firestore rules.

## 2) Build the Android APK with GitHub Actions
This workspace does not contain the Android SDK or a configured Android signing key, so it cannot produce a verified APK locally. The repository includes an automated cloud build:
1. Create a GitHub repository and upload the contents of this project.
2. Ensure the default branch is named `main`.
3. Open the repository's **Actions** tab and run **Build UPGRADE Android APK** (or push a commit to `main`).
4. Open the completed workflow run, find **Artifacts**, and download `upgrade-debug-apk`.
5. Extract it and install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that source.

This is a debug APK for testing. A Play Store release needs a separately configured signing key and release workflow. Keep signing keys private.

## 3) Publish as a PWA
Deploy the web app root (or `www/`) to any HTTPS static host. Open the URL in Chrome on Android and choose Install app / Add to Home screen.

## Notifications and limitations
The reminder currently uses the browser notification permission and a timer while the app remains open. This is not a guaranteed background push notification. Reliable scheduled push requires Firebase Cloud Messaging, a VAPID key, service-worker messaging setup and a trusted server/Cloud Function to schedule sends. Android notification permission behavior also depends on Android version and browser/WebView.

The food diary deliberately does not invent calorie totals. Automatic nutrition lookup needs a chosen food database API, and photo-based food estimates are inherently uncertain. This build focuses on balanced routines rather than calorie targets or restrictive dieting.

## Notes
- Local mode saves data in this browser/device.
- Signed-in Firebase mode syncs the app data document to the user's own UID-protected Firestore path.
- Offline changes are stored locally; this starter does not yet implement a conflict-aware offline sync queue.
