# Energy

A tactical real-time network strategy game for mobile (portrait). The whole game is one
HTML file in [`web/index.html`](web/index.html); this repo wraps it in a tiny Android app.

## Get the APK

Every push to `main` builds the app on GitHub Actions and publishes it under
**Releases** (`energy-<build>.apk`). On your Android phone:

1. Open this repo's **Releases** page and download the latest `.apk`.
2. Open it; if asked, allow your browser to *install unknown apps*.
3. Since build 12 every build is signed with the same key (repo secrets `KEYSTORE_B64`
   and `KEYSTORE_PASS`), so a new build installs over the old one and keeps settings,
   stats and badges. Builds 1–11 used throwaway keys: uninstall those once before
   installing build 12 or later.

You can also start a build by hand: **Actions → Build APK → Run workflow**.

## Updating the game

Replace `web/index.html` and push — a new APK appears under Releases a few minutes later.
