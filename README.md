# Checkout Tracker — Dashboard

Live ops dashboard for sneaker / card bot checkout webhooks. Reads in realtime from Firestore.

Deployed via GitHub Pages — `index.html` is the entire app (no build step, no bundler).

## Before you push

1. In Firebase Console → **Project Settings → Your apps → Web app (`</>`)**, register a web app.
2. Copy the `firebaseConfig` object Firebase shows you.
3. Open `index.html` in a text editor.
4. Find the `firebaseConfig` block (around line 685) and paste your real values over the `PASTE_*` placeholders.
5. Commit and push.

## Deploy to GitHub Pages

1. Create a new public repo on GitHub (e.g. `checkout-dashboard`).
2. From this `github-ready/` folder:

   ```
   git init
   git add .
   git commit -m "checkout dashboard"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```

3. In the repo on GitHub: **Settings → Pages → Source: `main` / `(root)` → Save**.
4. Wait ~1 minute. Your dashboard will be live at `https://<your-username>.github.io/<repo>/`.

## What's NOT in this folder (and shouldn't be)

`firebase.json`, `firestore.rules`, `firestore.indexes.json`, `functions/` — all backend stuff. Keep those in a private repo or local-only. They have no business in the public Pages repo.
