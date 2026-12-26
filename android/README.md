# Android app (TWA)

A Trusted Web Activity: a thin Android wrapper that opens https://mandm.mambz.com
full screen. App updates come from the website, so a new APK/AAB is only needed
to change the wrapper itself (name, icon, colours, version).

- Package name: `com.mambz.littlenoor` (permanent once on Google Play)
- Version: `appVersionCode` / `appVersionName` in `twa-manifest.json` and `app/build.gradle` — raise the code for every Play upload
- Generated with `@bubblewrap/core` 1.24.1 from the site's web manifest; `jcenter()` replaced with Google's Maven Central mirror

## Signing key

The upload key `little-noor-upload.keystore` (alias `littlenoor`) is **not in the repo**. The owner keeps it and its password. Losing it means asking Google Play support for an upload-key reset.

Its SHA-256 fingerprint is in `public/.well-known/assetlinks.json`, which lets the app open without a browser bar.

## Build on GitHub (Google Play)

`.github/workflows/android-play.yml` builds a signed `app-release.aab` (artifact `little-noor-play-aab`) on pushes to `main` and pull requests that touch `android/`, and on demand (Actions → Android Play bundle → Run workflow). A manual run takes `version_code` (default 10); other runs use the workflow run number. Nothing is published unless a manual run has `publish` ticked, which sends the APK to mambz.com and the bundle to the `play-build` branch. It needs these repository secrets:

- `LITTLENOOR_UPLOAD_KEYSTORE_BASE64`: the keystore file, base64-encoded on one line
- `LITTLENOOR_UPLOAD_KEYSTORE_PASSWORD`: the keystore password
- `LITTLENOOR_UPLOAD_KEY_PASSWORD`: only if the key password differs from the keystore password

Without them the workflow still checks that the project builds (unsigned).

## Build by hand

Needs JDK 17+ and the Android SDK (platform 36, build-tools 35).

```bash
cd android
echo "sdk.dir=/path/to/android-sdk" > local.properties
./gradlew assembleRelease bundleRelease
BT=/path/to/android-sdk/build-tools/35.0.0
$BT/zipalign -f -p 4 app/build/outputs/apk/release/app-release-unsigned.apk aligned.apk
$BT/apksigner sign --ks ../little-noor-upload.keystore --ks-key-alias littlenoor --out LittleNoor.apk aligned.apk
jarsigner -keystore ../little-noor-upload.keystore app/build/outputs/bundle/release/app-release.aab littlenoor
```

## Publishing to Google Play later

1. Upload the signed `.aab` and turn on **Play App Signing** (the default).
2. In Play Console → Setup → App signing, copy the **app signing key** SHA-256 and **add it** as a second fingerprint in `public/.well-known/assetlinks.json` (keep the upload key's one). Without it, the Play version shows a browser bar.
3. Fill in the Families policy, data safety form and privacy policy (the app has no ads, no sign-in and collects no personal data; Vercel Web Analytics is cookieless).
4. The Play version is signed by Google, so a phone with the sideloaded APK has to uninstall it before installing from Play.
