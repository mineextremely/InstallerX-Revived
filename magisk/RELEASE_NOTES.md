> [!NOTE]
> This is a **rolling pre-release**. The release asset is rebuilt and replaced
> on every successful build of `main`. Stable app releases live in a separate
> release and are not affected by this one.

InstallerX Revived packaged as a **Magisk module** for AOSP-based ROMs, built
from the latest `main`. It installs the app as the system package installer
(`com.android.packageinstaller`) so the system uses it in place of the stock
Package Installer.

## Requirements

- Magisk, KernelSU, or APatch
- An AOSP-based ROM whose package installer component is
  `com.android.packageinstaller`
- Module installation only; no other installer backend is required

## Installation

1. Download `InstallerX-Revived-AOSP.zip` from the assets below.
2. Flash it in the Magisk / KernelSU / APatch app.
3. Reboot.

The module replaces `/system/priv-app/PackageInstaller/PackageInstaller.apk`
and clears `/data/system/package_cache` on install and on uninstall, so you
normally never need to wipe caches by hand.

## Updates

- After each build this release uploads the module under the fixed name
  `InstallerX-Revived-AOSP.zip`; the tag itself never moves.
- The module carries an `updateJson`, so Magisk (and managers that support it)
  can update the module from inside the app.
- `versionCode` is the git commit count, so every build is newer than the
  previous one.
- `version` is `<YY.MM>.<short sha>` of the build commit (for example
  `26.12.a9bc339`), so you can always tell which commit you are running.

## Notes

- The rolling asset is only published when the repository can sign with its
  release keystore. Builds without `KEYSTORE_BASE64` stay as workflow
  artifacts and do not appear here.
- Do not upload or edit assets in this release manually; the next build
  replaces them, and only `InstallerX-Revived-AOSP.zip` is consumed by updates.
- If the module is installed from a differently signed build, uninstall it
  first — Android will not install over a mismatched signature.

## Links

- Update manifest: [magisk/aosp/update.json](https://github.com/mineextremely/InstallerX-Revived/blob/main/magisk/aosp/update.json)
- Changelog: [magisk/aosp/changelog.md](https://github.com/mineextremely/InstallerX-Revived/blob/main/magisk/aosp/changelog.md)
- Module template: [magisk/aosp](https://github.com/mineextremely/InstallerX-Revived/tree/main/magisk/aosp)
- Build workflow: [manual-magisk-build.yml](https://github.com/mineextremely/InstallerX-Revived/blob/main/.github/workflows/manual-magisk-build.yml)
