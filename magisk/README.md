# Magisk module templates

Templates for the Magisk modules that replace the system package installer with
InstallerX Revived. They are build inputs for CI, not flashable modules by
themselves: the template trees contain everything except the APK, and
`module.prop` uses placeholders that CI fills in.

## Layout

```text
magisk/aosp/
├── module.prop                 # template; @VERSION_NAME@ / @VERSION_CODE@ are replaced by CI
├── update.json                 # update manifest read by the Magisk app (maintained by CI)
├── changelog.md                # changelog linked from update.json (maintained by CI)
├── customize.sh                # sets 0755/0644 permissions on the extracted system tree
├── action.sh                   # opens InstallerX settings from the Magisk app
├── service.sh                  # clears the package cache once after boot, then deletes itself
├── uninstall.sh                # clears app data and the package cache on module removal
├── launcher.png                # action button icon referenced by module.prop
└── system/priv-app/PackageInstaller/
    ├── lib/.replace            # hides the stock lib directory
    └── oat/.replace            # hides the stock oat directory
```

CI copies the `aosp/` tree (without `update.json` and `changelog.md`, which are
update-channel metadata), drops the freshly built APK at
`system/priv-app/PackageInstaller/PackageInstaller.apk`, substitutes the version
placeholders, rewrites `updateJson` to the building repository and zips the
result. The module ID (`com.android.packageinstaller`) must stay in sync with the
APK's application ID, which the workflow enforces.

`magisk/RELEASE_NOTES.md` holds the static description of the rolling
pre-release. The workflow prepends it to the per-build facts when it updates the
release body, so the published description can be reviewed like code instead of
living only in the workflow file.

## version / versionCode

`version` is `<versionName>.<short git hash>` (for example `26.12.a9bc339`), so
dev builds stay distinguishable; `versionCode` is the git commit count. Both are
derived from the built APK's `output-metadata.json` plus the checked-out commit,
and the `version_name` / `version_code` dispatch inputs override the Gradle
values. The module therefore always advertises the build it actually installs.

## Update channel

Every successful build of `main` (with the release signing key available) is
published to the rolling [`magisk-aosp-dev`](../../releases/tag/magisk-aosp-dev)
pre-release:

1. the asset `InstallerX-Revived-AOSP.zip` is replaced on each build;
2. `magisk/aosp/update.json` and `magisk/aosp/changelog.md` are regenerated and
   committed back to `main` by `github-actions[bot]` with `[skip ci]`;
3. `module.prop`'s `updateJson` points at `raw.githubusercontent.com/<repo>/main/
   magisk/aosp/update.json`, so the Magisk app compares `versionCode` and
   downloads `zipUrl` from the release.

The manifest commit itself bumps the commit count, so the next published
`versionCode` is always greater than the installed one. The pre-release tag is
never marked "latest", so normal stable releases are unaffected.

Requirements and caveats:

* The job needs `contents: write`; if the repository's default workflow
  permission is read-only, raise it under Settings → Actions → General →
  Workflow permissions.
* Publishing is skipped when `KEYSTORE_BASE64` is missing, because a
  debug-signed system installer must never reach the update channel.
* Branch protection that blocks bot pushes to `main` (or requires signed
  commits) makes the "Sync module update manifest" step fail; the release asset
  is still published in that case, but update checks point at a stale manifest.
* The workflow runs with `cancel-in-progress: false`, because a cancelled run
  must not interrupt the rolling asset replacement.

## Adding a variant

Create a sibling directory such as `magisk/miui/` with its own `module.prop`,
scripts, and `system/priv-app/<PackageDir>/` tree, then point the corresponding
workflow at it. Keep the per-variant package directory and module ID aligned with
the ROM's stock installer, and give each variant its own release tag and
`update.json`.

## Manual packaging

If you need to test a build by hand:

```bash
cp -a magisk/aosp /tmp/module
rm -f /tmp/module/update.json /tmp/module/changelog.md
cp path/to/app-stable-release.apk /tmp/module/system/priv-app/PackageInstaller/PackageInstaller.apk
sed -i -e 's/@VERSION_NAME@/26.12.a9bc339/' -e 's/@VERSION_CODE@/1618/' /tmp/module/module.prop
(cd /tmp/module && zip -r -9 ../InstallerX-Revived-AOSP-26.12.a9bc339.zip .)
```
