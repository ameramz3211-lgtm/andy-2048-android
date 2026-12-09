# Candy 2048 – Android app

A candy-coloured 2048 merge puzzle. Offline, no ads, no permissions, no data collected.

- Package name: `com.sweetmerge.candy2048`
- Target SDK: 36 (Android 16), required by Google Play since 31 Aug 2026
- Min SDK: 24 (Android 7.0)
- Built automatically by GitHub Actions into a signed `.aab` (for Play) and `.apk` (for testing)

## Project layout

```
app/src/main/assets/www/      the game (HTML, CSS, JS) + bundled Fredoka font
app/src/main/java/...         MainActivity: a full-screen WebView that loads the game
app/src/main/res/             app name, theme, launcher icons
.github/workflows/build.yml   builds and signs the AAB on every push to main
store-listing/                Play Store text, icon, feature graphic, screenshots
docs/privacy-policy.html      privacy policy page (host with GitHub Pages)
```

## Step 1 – Push to GitHub

```bash
cd andy-2048-android
git init
git add .
git commit -m "Candy 2048 v1"
git branch -M main
git remote add origin https://github.com/ameramz3211-lgtm/andy-2048-android.git
git push -u origin main
```

The keystore and passwords are **not** in this folder, and `.gitignore` blocks them. Keep it that way.

## Step 2 – Add 4 secrets in GitHub

Repo → **Settings → Secrets and variables → Actions → New repository secret**

| Name | Value |
|---|---|
| `KEYSTORE_BASE64` | the whole contents of `candy2048-upload.jks.base64.txt` |
| `KEYSTORE_PASSWORD` | from `SIGNING-SECRETS.txt` |
| `KEY_ALIAS` | `candy2048` |
| `KEY_PASSWORD` | from `SIGNING-SECRETS.txt` (same as the keystore password) |

## Step 3 – Build

Repo → **Actions → Build signed AAB → Run workflow** (it also runs on every push to `main`).
When it finishes (about 3–5 minutes), open the run and download:

- `candy2048-aab-vN` → the `.aab` you upload to Google Play
- `candy2048-apk-vN` → an `.apk` you can install on your own phone to test

Every run gets a higher `versionCode` automatically (the run number), so each new upload to Play is accepted.

## Step 4 – Google Play Console

1. Create app → name **Candy 2048: Sweet Merge**, Game, Free.
2. Fill the store listing from `store-listing/LISTING.md` and upload the images in `store-listing/`.
3. Turn on GitHub Pages (Settings → Pages → main, `/docs`) and use the privacy policy URL. Put your email in `docs/privacy-policy.html` first.
4. Testing → Closed testing (new personal developer accounts must run a closed test with testers before production) → Create release → upload the `.aab`.
5. Accept **Play App Signing**. The key in this project is your *upload key*; Google keeps the final signing key.

## Change the package name (optional, only before the first upload)

The package name can never change after the first upload. To use your own, change `com.sweetmerge.candy2048` in `app/build.gradle` (`namespace` and `applicationId`), and move `MainActivity.java` to the matching folder and update its `package` line.

## Update the game

Edit `app/src/main/assets/www/index.html`, commit and push. GitHub Actions builds a new signed AAB with a higher version.

Font: Fredoka, SIL Open Font License (see `app/src/main/assets/www/fonts/OFL-LICENSE.txt`).
