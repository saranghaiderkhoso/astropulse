# 📦 AstroPulse → GitHub → APK

No Android Studio. No Mac. No local SDK. GitHub's servers compile the APK for you.

**Total time:** ~10 minutes of clicking + ~6–10 min of build.

---

## What you need

| Thing | Detail |
|---|---|
| GitHub account | Free tier is fine |
| A browser | Phone or laptop both work |
| Nothing else | No git, no JDK, no Android SDK |

---

## Step 1 — Create the repository

1. Go to **https://github.com/new**
2. **Repository name:** `astropulse`
3. **Visibility:** Public (or Private — Actions minutes are free either way for public; private gets 2,000 free min/month)
4. **Do NOT** check "Add a README", ".gitignore", or "license" — leave all three unchecked
5. Click **Create repository**

> Why no README? The workflow triggers on the first push to `main`. An auto-committed README is harmless, but starting empty keeps things clean.

---

## Step 2 — Add the 4 files

You need this **exact** structure at the repo root:

```
package.json
capacitor.config.json
www/index.html
.github/workflows/build-apk.yml
```

### Method A — drag & drop (easiest, no git)

1. On your new repo page click **"uploading an existing file"** (the link in the empty-repo box)
2. Drag in `package.json`, `capacitor.config.json`, and the **whole `www` folder**
3. Commit: message `AstroPulse initial`, click **Commit changes**

### ⚠️ The `.github` folder — this is where 90% of people fail

The web upload dialog **ignores folders that start with a dot**. So `.github/workflows/build-apk.yml` will *not* upload that way.

Do this instead:

1. Click **Add file → Create new file**
2. In the filename box type — *including the slashes*:

   ```
   .github/workflows/build-apk.yml
   ```

   Typing `/` automatically converts the name into folders. You'll see it become `.github / workflows / build-apk.yml`
3. Paste the full contents of `build-apk.yml`
4. **Commit changes**

If the workflow file is missing or mis-nested, you'll see no Actions run at all — that's the tell.

### Method B — git CLI (if you have git installed)

```bash
cd /path/to/your/astropulse-folder
git init
git add package.json capacitor.config.json www .github
git commit -m "AstroPulse: orbital mission control"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/astropulse.git
git push -u origin main
```

---

## Step 3 — Watch it build

1. Open your repo → **Actions** tab
2. You'll see **"Build AstroPulse APK"** running (yellow dot → green tick)
3. Click the run → click the **`build-apk`** job to watch live logs

**Expect 6–10 minutes on the first run.** Gradle downloads ~150 MB of Android dependencies; later runs are ~2–3 min.

---

## Step 4 — Download the APK

On the finished run page, scroll to the bottom — **Artifacts** section:

| Artifact | What it is |
|---|---|
| `astropulse-apk-N` | Versioned copy (N = run number) |
| `app-debug-apk` | Plainly-named copy of `app-debug.apk` |

Click to download → you get a `.zip` → unzip → `app-debug.apk`.

> **Note:** You must be signed in to GitHub to download artifacts.

---

## Step 5 — Install on your Android phone

**Pick one:**

### Option 1 — direct download (no cable)
1. Download the artifact zip **on the phone**, unzip it (Files app → tap zip → Extract)
2. Tap `app-debug.apk`
3. Android will say *"For your security, your phone is not allowed to install unknown apps from this source"*
4. Tap **Settings** → enable **Allow from this source** → back → **Install**
5. Play Protect may warn *"unsafe app"* — tap **More details → Install anyway**. This is normal for any self-signed APK.

### Option 2 — via USB + adb (if you have the SDK tools)
```bash
adb install -r app-debug.apk
```

On first launch, **grant** location + notification permissions when asked. Without them the AR compass and T-10m alarms degrade gracefully but stay silent.

---

## Step 6 — Rebuilding later

Every `git push` to `main` triggers a new build. Manually too:

**Actions → Build AstroPulse APK → Run workflow → Run workflow**

To ship a **release** build instead of debug: same button → tick **`assembleRelease`** in the dropdown.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **No Actions run appears at all** | `build-apk.yml` not at `.github/workflows/` | Recreate via *Add file → Create new file* and type the slashed path |
| **`No such file or directory: gradlew`** | `cap add android` failed | Check the *Add Android platform* step log |
| **`Unsupported class file major version`** | Wrong JDK | Confirm *Set up JDK 17* step ran before Gradle |
| **`SDK location not found`** | Android SDK step skipped | Confirm `android-actions/setup-android@v3` passed |
| **Build fails at *Inject permissions*** | Manifest path changed in a Capacitor major bump | This repo pins Capacitor 6; don't bump to 7 without checking `android/app/src/main/AndroidManifest.xml` |
| **`artifact name conflicts`** | Two runs racing | Workflow has `concurrency.cancel-in-progress: true`; just re-run |
| **APK installs but app is blank** | Assets not synced | The workflow runs `npx cap sync android` twice; check for a red step |

---

## About signing

The **debug APK** is signed with an auto-generated debug key. It installs fine on any phone for personal use.

It is **not** suitable for the Play Store or for Play Protect–whitelisted distribution. For that you need a release keystore:

```bash
keytool -genkey -v -keystore astropulse.keystore -alias astropulse \
  -keyalg RSA -keysize 2048 -validity 10000
```

Then add it to GitHub as **Settings → Secrets and variables → Actions** (base64 the keystore into `KEYSTORE_B64`, plus `KEY_ALIAS`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`) and add a `signingConfigs` block to `android/app/build.gradle` after the `cap add` step. That's a separate task — ask if you want it wired up.

---

## What you're shipping

**AstroPulse** — a native Android WebView app:

- 📡 Live spaceflight news (agency + keyword filters)
- 🔭 All-sky dome + ISS pass radar, AR sky-pointing compass
- 🛰️ Live ISS telemetry every 15 s + home-screen widget
- 🚀 Launch Library 2 countdowns with T-10m native alarms
- ☀️ NOAA Kp-index, solar wind, IMF Bz, NEO watch
- 🌌 NASA APOD + Mars rover raw downlinks
- 🌘 Offline field pack, NPF/FOV calculator, HAM Doppler solver
- 🔴 Scotopic red night-vision mode

App ID: `com.sarang.astropulse` · Capacitor 6 · minSdk 23 (Android 6.0+) · targetSdk 34
