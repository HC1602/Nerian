# WorkWorth – Android PWA

## Files
- `index.html`: the app
- `manifest.webmanifest`: install metadata
- `sw.js`: offline cache
- `icon-192.png` and `icon-512.png`: app icons

## Install on Android
A PWA must be served from an HTTPS website (or localhost) to be installable. The simplest free route is GitHub Pages:

1. Create or sign in to a GitHub account.
2. Create a new **public** repository named `workworth`.
3. Upload all files in this folder to the repository root (not inside another nested folder).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**; select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The site will be `https://YOUR-USERNAME.github.io/workworth/`.
7. Open that HTTPS address in Chrome on your Android phone.
8. Tap Chrome's three-dot menu → **Install app** (or **Add to Home screen**, depending on Chrome version), then confirm.

## Notes
- The app saves settings, wishlist and history in browser storage on that device.
- Clearing Chrome site data or uninstalling/clearing app storage can remove locally stored data. Use **Settings → Export my data** for a backup.
- This first version does not sync between devices or use an online account.
