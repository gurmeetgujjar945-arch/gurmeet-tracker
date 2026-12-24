GURMEET TRACKER – INSTALLABLE PWA PACKAGE

Files:
- index.html: your tracker app
- manifest.webmanifest: app name, icon and install settings
- sw.js: offline cache support
- icon.svg: home-screen icon

IMPORTANT:
This package must be hosted on an HTTPS website before Chrome offers "Install app" / "Add to Home screen".
Opening index.html directly from Downloads will NOT install it as a normal app.

Free hosting option (GitHub Pages):
1. Sign in or create a free account at https://github.com/
2. Create a new public repository, e.g. gurmeet-tracker.
3. Upload all four files from this folder to the repository root.
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
6. Wait for GitHub Pages to publish. Open the provided https://...github.io/... link in Chrome on Android.
7. Chrome menu (three dots) > Install app (or Add to Home screen) > Install.

Data note:
The tracker stores records in this browser's local storage. It does not sync between devices or automatically back up. Export CSV regularly. Avoid clearing Chrome site data if you want to keep records.
