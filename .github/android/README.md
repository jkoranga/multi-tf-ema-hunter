# Multi TF EMA Hunter for Android

Bundles the web client from `dist/.`. Remote APIs and sign-in still require network access. The WebView uses https://multi-tf-ema-hunter.vercel.app as its origin.

Open **Actions → Build Android APK → Run workflow** on `main`. Download **multi-tf-ema-hunter-android** from Artifacts and extract `multi-tf-ema-hunter.apk`. Pushes to `main` also trigger builds. Artifacts expire after 30 days.

Android 7+ with current System WebView. Package `com.jkoranga.multitfemahunter`. This is a WebView client. Browser-only features such as OAuth popups, background push, local blob downloads and media capture need device testing. Server code stays on the server.

The default test key is temporary. Installing a later build may require uninstalling the old one, clearing local data. For consistent updates, set Actions secrets `APK_KEYSTORE_BASE64` (a base64 encoded, single-key PKCS12 file) and `APK_KEYSTORE_PASSWORD` (same store and key password). Keep the private key out of Git.

To build locally on Linux, use JDK 21 and Android SDK 36 with build tools 36.0.0. Set ANDROID_HOME. Run the frontend step from the workflow, then run `bash .github/android/build.sh` from the repository root.
