# Publishing & Monetizing Orbit on Indus Appstore (Free — ₹0 / $0)

Your project is now wired with **Google AdMob (`@capacitor-community/admob`)** for Rewarded Video monetization ("Continue (+1 Life)") and configured to build a **Release APK** in GitHub Actions.

---

## 1. Add Your Real AdMob IDs (For Real Ad Revenue)
Currently, the app uses Google's **official test AdMob IDs** so you can test safely without getting banned. Before publishing to Indus Appstore:
1. Create a free account at https://admob.google.com and add your Android app (**Orbit**).
2. Copy your **AdMob App ID** (`ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy`) into:
   - `android/app/src/main/AndroidManifest.xml` → `com.google.android.gms.ads.APPLICATION_ID`
3. Create a **Rewarded** Ad Unit in AdMob and copy its **Ad Unit ID** (`ca-app-pub-xxxxxxxxxxxxxxxx/zzzzzzzzzz`) into:
   - `index.html` → `ADMOB_REWARDED_ID` (and copy `index.html` to `www/index.html`).

---

## 2. Sign Your Release APK (Required for Indus Appstore)
1. Generate your keystore once in PowerShell (you already have `keytool` via Java):
   ```powershell
   keytool -genkey -v -keystore orbit-upload-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias orbit
   ```
2. Convert it to Base64:
   ```powershell
   [Convert]::ToBase64String([IO.File]::ReadAllBytes("orbit-upload-key.jks")) | Set-Clipboard
   ```
3. In your GitHub repo (**Settings → Secrets and variables → Actions**), add:
   - `KEYSTORE_BASE64`
   - `KEYSTORE_PASSWORD`
   - `KEY_ALIAS` (`orbit`)
   - `KEY_PASSWORD`
4. Push or re-run the workflow in **Actions**, then download **`orbit-release-apk`** (`app-release.apk`).

---

## 3. Publish on Indus Appstore
1. Sign up (free) at **Indus Appstore Developer Console** (https://developer.indusappstore.com).
2. Create a new app → upload your signed **`app-release.apk`**.
3. Upload your logo (`logo.png` / 512×512), phone screenshots, and a Privacy Policy URL (mentioning AdMob).
4. Submit for review!
