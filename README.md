# trix-builder

Builds the TRIX Android app from its private source repo with GitHub Actions.
This repo contains only the build workflow: no source code, keys or settings.

Run it from **Actions → Build TRIX APK → Run workflow** (optionally pick a source branch).
The APK is attached to the run as an artifact for 7 days.

Required secrets: `COUCOU_TOKEN` (read-only access to the source repo).
Optional, for a fixed signing key so updates install over each other:
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
