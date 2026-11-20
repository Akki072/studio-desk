# Studio Desk

An Android app for running an interior design studio: projects, rooms and measurements, selections with pricing and order tracking, tasks and punch lists, site notes and photos, and paint, wallpaper, flooring and rug calculators.

Everything is saved on the phone. Use **Studio → Save backup file** regularly, and **Restore from a backup** to move to a new phone.

## Getting the app
Open the latest release on this repository's **Releases** page from your Android phone, download `StudioDesk.apk`, and open it. Android will ask you to allow installs from your browser the first time.

## Changing the app
The whole app is `www/index.html`. Edit it and push to `main`; GitHub Actions builds a new signed APK and publishes it as a new release. Installing the new APK updates the app and keeps its data.

The signing key lives in the repository secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`). Keep a private copy of the keystore: without the same key, Android can't update the installed app and it would have to be uninstalled, which erases its data.
