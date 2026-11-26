# CYMIND launcher — setup (about 10 minutes, once)

The launcher is a tiny page that shows your inventory app full screen, lets it use
the phone camera, and can be installed as an app. Your data stays in Google — the
launcher only holds the app link.

## 1. Put your app link in
1. Open `index.html` in a text editor (Notepad is fine).
2. Find this line near the top:
   `const APP_URL = 'PASTE_YOUR_WEB_APP_URL_HERE';`
3. Replace `PASTE_YOUR_WEB_APP_URL_HERE` with your web app link — the one ending in
   `/exec` (Apps Script → Deploy → Manage deployments → Web app URL). Keep the quotes.
4. Save.

## 2. Put it on GitHub Pages (free)
1. Make a free account on https://github.com (if you don't have one).
2. Top right **+** → **New repository**. Name it e.g. `inventory`. Choose **Public**
   (Pages is free for public repos — there's nothing secret in these files). Create it.
3. On the new repo page: **Add file → Upload files**, drag in all 7 files:
   `index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png,
   icon-maskable-512.png, SETUP.md` → **Commit changes**.
4. **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main**, folder
   **/ (root)** → **Save**.
5. After a minute the address shows at the top of that page, like
   `https://YOURNAME.github.io/inventory/`.

## 3. Install it on the phone (Android, Chrome)
1. Make sure Chrome on the phone is logged into the same Google account as the app.
2. Open the address from step 2.5 in Chrome. The app should open inside it.
3. Chrome menu **⋮ → Install app** (or "Add to Home screen → Install").
4. It's now in the app drawer as **CYMIND**, opens full screen, no browser bar.
5. First time you tap 📷, allow the camera.

## If something's off
- **"The app didn't open here"** → you're not logged into Google in Chrome. Tap
  "Log in to Google", log in, come back, tap "Try again".
- **📷 doesn't show** → Settings (in the app) → "Scan with the camera" → Phones only / On.
- **Camera says no access** → phone Settings → Apps → CYMIND (or Chrome) → Permissions → Camera → Allow.
- **Updating the launcher later** → upload the changed file to the repo again (same name).
  The app itself updates as always (Apps Script) — the launcher doesn't need touching.
- **Own address** (e.g. `lager.cymind.dk`): Settings → Pages → Custom domain. The app
  accepts launchers on `*.github.io`, `*.pages.dev`, `*.netlify.app` and `cymind.dk`.
