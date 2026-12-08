# Safetech Auto — Releases

Installers and update files for **Safetech Auto**. The app checks this repository for new versions and updates itself.

The source code lives in a separate private repository. Releases here are published automatically by its CI when a version tag (`v*`) is pushed.

## Download

Open the [latest release](../../releases/latest) and pick:

| System | File |
|---|---|
| Windows (installer, auto-updates) | `Safetech-Auto-Setup-<version>.exe` |
| Windows (portable, no install) | `Safetech-Auto-Portable-<version>.exe` |
| Mac with Apple Silicon (M1 and later) | `Safetech-Auto-<version>-arm64-mac.dmg` |
| Mac with Intel | `Safetech-Auto-<version>-x64-mac.dmg` |

Do not delete or rename `latest.yml`, `latest-mac.yml` or the `.blockmap` files: the app reads them to update.
