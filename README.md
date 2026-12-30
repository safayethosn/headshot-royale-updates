# HEADSHOT ROYALE updates (OTA)

Public GitHub repo: `safayethosn/headshot-royale-updates` (to be created/pushed by Muse).
The game/admin APKs check, in order:
1. Private server: `/update/manifest?app=game|admin`
2. This repo: `https://raw.githubusercontent.com/safayethosn/headshot-royale-updates/main/game/manifest.json`
   (and `admin/manifest.json`)

Layout:
- `game/manifest.json` + `game/bundle-<version>.html`
- `admin/manifest.json` + `admin/bundle-<version>.html`

Manifest: app, channel, version, size, sha256, url (bundle filename,
relative to the manifest), Bengali notes, sig (sha256 keyed by the admin
claim-key hash). Clients reject forged manifests and sha256 mismatches,
keep the previous bundle, and roll back automatically if a new bundle
fails to boot.

First OTA test staged here: game v1.7.10, admin v1.3.2 (same code as
APK v1.7.9 / admin v1.3.1 with the version bumped, so Safayet can see
an update arrive inside the app without a new APK).
