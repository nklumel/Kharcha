# Kharcha – expense tracker for iPhone

A private expense tracker that installs on your iPhone Home Screen. All your data stays on the phone.

## Install (about 5 minutes, works from Windows)

1. Create a new **public** GitHub repo, e.g. `kharcha`.
2. Upload all files from this folder to the repo root
   (`index.html`, `sw.js`, `manifest.webmanifest`, the three `.png` icons).
   From Git Bash:
   ```
   cd kharcha
   git init && git add . && git commit -m "Kharcha v1"
   git branch -M main
   git remote add origin https://github.com/<your-username>/kharcha.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root) → Save**.
   After a minute your app is live at `https://<your-username>.github.io/kharcha/`.
4. On your iPhone, open that link in **Safari** (it must be Safari).
5. Tap **Share → Add to Home Screen → Add**.
6. Open **Kharcha from the Home Screen** (not from Safari), set your limits, then go to
   **Settings → Alerts → Turn on** to allow notifications (needs iOS 16.4 or later).

GitHub only hosts the app's code. Your expenses are never uploaded; they live in the
app's storage on your iPhone.

## Your data and the Files app

- **Settings → Back up** saves a `.json` backup. In the share sheet choose **Save to Files**.
- **Settings → Export** saves a CSV you can open in Excel or Numbers.
- **Settings → Restore** reads a backup from Files (merge or replace).
- Deleting the Home Screen icon deletes the app's data, so back up first.

## Good to know

- Limits reset automatically: daily at midnight, weekly on Monday, monthly on the 1st.
- iPhone web apps can't run in the background, so limit alerts fire when you add an
  expense or open the app, not at random times of day.
- Works offline after the first open.

## Updating the app

Change files, bump `CACHE` in `sw.js` (e.g. `kharcha-v1.0.1`), push. Open the app twice
on the phone to pick up the new version. Your data is not affected.
