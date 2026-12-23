# Protocol 2099

A fitness app in a dark red-and-blue 2099 style. It has a food log, a weekly fat-loss workout plan with set tracking and how-to links, weight tracking toward a goal date, and progress photos. It runs as an Android app built from the web page in `www/index.html`.

All data stays on the phone.

## Install on an Android phone (no computer needed)

1. Upload this project to a GitHub repository (see below). The first build starts by itself and takes about 5 to 10 minutes.
2. On your phone, open the repository in a browser, tap **Releases**, then **Protocol 2099 (latest build)**.
3. Tap **Protocol2099.apk** to download it, then open the file.
4. If Android asks, allow installs from your browser (Settings > Apps > Special access > Install unknown apps), then tap **Install**.

Every time you change a file and commit to `main`, a new APK is built and replaces the release. New builds install over the old one and keep your data, because every build uses the same signing key.

If a build fails, open the repository's **Actions** tab, tap the failed run and read the red step.

## Change the app

The whole app is one file: `www/index.html`. Edit it in GitHub (pencil icon), commit, and wait for the build.

## Build it yourself

Needs Node 22 or newer, JDK 21 and the Android SDK.

```
npm ci
npx cap sync android
cd android && ./gradlew assembleDebug
```

The APK is at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- `android/app/debug.keystore` is a throwaway signing key for personal installs. It is not a secret and the app is not for Google Play.
- Calorie and exercise numbers are estimates and are not medical advice.
