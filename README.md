# Wind Turbine Design Tool – Android & iOS apps
Addis Ababa University · Center for Renewable Energy Technology
Native shells (Capacitor) around the same offline web app in `public/`. Bundle id: `edu.aau.windturbinedesign` (change in `capacitor.config.json` before store publishing).

## Fastest route – no store account, works on both phones today (PWA)
Host `public/` on HTTPS (see the WindTurbine-Deploy package), open the URL, then
- **Android (Chrome):** ⋮ → *Install app*.
- **iPhone/iPad (Safari):** Share → *Add to Home Screen*.
Installs with the AAU icon, full-screen, offline.

## Android app (APK / Play Store)
**Cloud build (no software needed):** push this folder to GitHub → Actions → *Android* → Run workflow → download `WindDesign-Android-debug-apk` → copy `app-debug.apk` to the phone and open it (allow "install unknown apps").
**Play Store:** create a keystore once (`keytool -genkey -v -keystore release.jks -alias wind -keyalg RSA -keysize 2048 -validity 10000`), add repo secrets `ANDROID_KEYSTORE_BASE64` (`base64 -w0 release.jks`), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`, run the workflow again and upload the signed `.aab` in Google Play Console (one-time US$25 developer fee).
**Local:** Node 20 + Android Studio → `npm install && npm run setup:android && npm run open:android` → Build ▸ Build Bundle(s)/APK(s).

## iOS app (iPhone / iPad)
Apple only allows building iOS apps on macOS, so use the macOS cloud runner or a Mac.
**Cloud build:** Actions → *iOS* → Run workflow → `WindDesign-iOS-simulator` (runs in Xcode Simulator; unsigned, cannot be installed on a real iPhone).
**Real device / TestFlight / App Store** (needs Apple Developer Program, US$99/yr): create an *Apple Distribution* certificate (.p12) and an *App Store* provisioning profile for `edu.aau.windturbinedesign`, add repo secrets `IOS_CERT_P12_BASE64`, `IOS_CERT_PASSWORD`, `IOS_PROVISION_PROFILE_BASE64`, `IOS_TEAM_ID`, `IOS_PROFILE_NAME`, run the workflow → `.ipa` artifact → upload with Transporter / Xcode to App Store Connect → TestFlight.
**On a Mac:** `npm install && npm run setup:ios && npm run open:ios` → pick your team under Signing & Capabilities → Run on your iPhone (free Apple ID works for 7-day personal testing).

## Updating
Edit `public/index.html`, bump version, rerun the workflows (or `npm run sync`). Icons/splash are generated from `assets/` by @capacitor/assets (replace `assets/icon-only.png` etc. to rebrand).
