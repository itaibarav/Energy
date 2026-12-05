# Energy

A tactical real-time network strategy game for mobile (portrait). The whole game is one
HTML file in [`web/index.html`](web/index.html); this repo wraps it in a tiny Android app.

## Get the APK

Every push to `main` builds the app on GitHub Actions and publishes it under
**Releases** (`energy-<build>.apk`). On your Android phone:

1. Open this repo's **Releases** page and download the latest `.apk`.
2. Open it; if asked, allow your browser to *install unknown apps*.
3. Each build is signed with a fresh debug key, so **uninstall the previous build first**
   when updating.

You can also start a build by hand: **Actions → Build APK → Run workflow**.

## Updating the game

Replace `web/index.html` and push — a new APK appears under Releases a few minutes later.
