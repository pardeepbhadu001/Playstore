# Mobile-Only Guide: Build & Upload to Google Play (No PC Needed)

You can complete every single step below using **Chrome on your Android phone**.

---

## Step 1: Unzip the Kit on Your Phone
1. Download `HaryanaTaxCalc_MobilePlayStoreKit.zip` to your phone.
2. Open your phone's **Files** app and tap the `.zip` file → **Extract**.

---

## Step 2: Upload the Project to GitHub (From Chrome)
1. Open Chrome and go to **https://github.com** (sign up for a free account if you don't have one).
2. Tap **+** → **New repository** → name it `haryana-tax-calc` → keep it **Public** (needed for free GitHub Pages Privacy Policy) → tap **Create repository**.
3. On your new repository page, tap **uploading an existing file**.
4. Upload the extracted files keeping the folder structure (tip: in Chrome Desktop site mode, or using the **GitHub** / **MGit** / **Termux** app, you can upload the whole project cleanly).
   - **Easiest mobile tip**: Make sure `.github/workflows/build-playstore-aab.yml` is inside `.github/workflows/`.

---

## Step 3: Build Your Signed `.aab` in the Cloud (1 Tap)
1. In your GitHub repository, tap the **Actions** tab.
2. Tap **Build Signed Play Store AAB** → tap **Run workflow**.
3. Enter a keystore password you will remember (at least 6 characters) and tap **Run workflow**.
4. Wait ~3–5 minutes for the green checkmark ✅.
5. Open the completed run → scroll down to **Artifacts** → tap **PlayStore-Release-Files** to download the zip to your phone.
6. Extract it — inside you will find:
   - **`app-release.aab`** → Upload this to Google Play Console!
   - **`app-debug.apk`** → Tap to install directly on your own phone to test and take 2 screenshots!
   - **`release-keystore.jks`** → **Back this file up to your Google Drive immediately** (you need it if you ever release version 2).

---

## Step 4: Turn On Your Free Privacy Policy Link
1. In your GitHub repository, go to **Settings → Pages**.
2. Under **Branch**, select `main` and folder `/docs`, then tap **Save**.
3. Wait 1 minute — GitHub will show your live Privacy Policy link:
   `https://<your-github-username>.github.io/haryana-tax-calc/`
4. Copy this URL for Google Play Console.

---

## Step 5: Upload to Google Play Console (From Chrome on Phone)
1. Open **https://play.google.com/console** in Chrome.
2. Tap the **⋮ menu** (top-right of Chrome) → check **Desktop site**.
3. Register your Personal Developer Account ($25 one-time fee) and verify your ID.
4. Tap **Create app** → enter `Haryana Salary Tax Calc` → fill out the store listing using `play_store_assets/PLAY_STORE_LISTING.txt`.
5. Upload:
   - **App icon**: `play_store_assets/app_icon_512x512.png`
   - **Feature graphic**: `play_store_assets/feature_graphic_1024x500.png`
   - **Screenshots**: 2 screenshots taken from your phone after installing `app-debug.apk`
   - **Privacy Policy URL**: your GitHub Pages link from Step 4
6. Go to **Testing → Closed testing → Create new release** → upload **`app-release.aab`**.
7. Add at least **12 testers** (colleagues/friends with Gmail) and share the opt-in link. Keep them opted in for **14 continuous days**, then tap **Apply for production** to publish on the Play Store!
