# Voxmir releases

Public host for **Voxmir** desktop installers and the Tauri auto-update manifest.

The main Voxmir application repository is private, so its release assets are not
publicly downloadable. This repository exists solely to host the signed Windows
installer (`.exe`), its minisign signature (`.sig`), and the updater manifest
(`latest.json`) for each release, which the in-app auto-updater and the
[voxmir.com](https://voxmir.com) download button fetch.

Installers are minisign-signed; the public key is embedded in the app and the
updater rejects any unsigned or tampered package.
