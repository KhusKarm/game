# Publishing Orbit to Google Play Store (Cloud Build — No Android Studio Needed)

Your Android project in `android/` is configured with **GitHub Actions** ([build-android.yml](.github/workflows/build-android.yml)) to build both a test `.apk` and a Play Store `.aab` in the cloud.

---

## 1. Push This Project to GitHub
Create a new repository on GitHub (private is recommended), then run in `c:\Users\hp\Downloads\Game`:
```powershell
git init
git add .
git commit -m "Initial Orbit Android project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```
As soon as you push, go to your GitHub repo → **Actions** tab → download **`orbit-debug-apk`** to test on your Android phone!

---

## 2. Set Up Signing for Google Play Store (One-Time)
To upload `app-release.aab` to Google Play Console, it must be signed with your upload key.

1. Generate your keystore locally (you already have `keytool` via Java):
   ```powershell
   keytool -genkey -v -keystore orbit-upload-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias orbit
   ```
   *(Keep `orbit-upload-key.jks` and your passwords safe—never commit them to Git!)*

2. Convert the keystore to Base64 so GitHub Actions can use it securely:
   ```powershell
   [Convert]::ToBase64String([IO.File]::ReadAllBytes("orbit-upload-key.jks")) | Set-Clipboard
   ```

3. In your GitHub repo, go to **Settings → Secrets and variables → Actions → New repository secret** and add these 4 secrets:
   - `KEYSTORE_BASE64` → paste the Base64 text from your clipboard
   - `KEYSTORE_PASSWORD` → your keystore password
   - `KEY_ALIAS` → `orbit`
   - `KEY_PASSWORD` → your key password

4. Re-run the workflow in the **Actions** tab (or push a commit), then download **`orbit-release-aab`** (`app-release.aab`)—it is now signed and ready for Google Play!

---

## 3. Upload to Google Play Console
1. Open **Google Play Console** → **Create app** (*Game*, *Free*).
2. Add your **App Icon** (512×512 PNG), **Feature Graphic** (1024×500 PNG), and **Screenshots**.
3. Complete **App content** (Privacy Policy & Data Safety — the game collects no personal data and stores high scores locally).
4. Upload `app-release.aab` under **Testing → Internal testing** (or **Production**).
