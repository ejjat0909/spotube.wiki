# Releases and Packaging

## Versioning

`version` (currently 6.2.9) and `buildNumber` are set in `composeApp/build.gradle.kts`. **Bump both for every release**, or Android refuses to install the new APK over the old one. Nightly builds use the CI run number as `buildNumber` (`-PbuildNumber`).

## Release workflow

`.github/workflows/spotube-release-binary.yml` is started manually (`workflow_dispatch`) with a `release_type` of `stable` or `nightly`.

- `prepare-deps` publishes ComposeNativeWebview to `mavenLocal`.
- Build jobs per platform: Android (signed APK), Linux, Windows and macOS (GraalVM native installers: `.deb`, `.rpm`, `.exe`, `.dmg`, AppImage).
- macOS builds on two runners (Apple silicon and Intel) because native-image cannot cross-compile. The Intel build is on borrowed time: GraalVM CE stopped shipping `macos-x64` after 25.0.1 and GitHub's last Intel image retires in 2027.
- **Stable:** tag `v{version}`, draft release. **Nightly:** version name `nightly`, tag `nightly` (updated in place), prerelease. A beta is a stable build tagged `v<version>-beta.N`.
- `create-release` attaches every artifact to the GitHub release.
- Android signing: the workflow decodes the `KEYSTORE` secret into `composeApp/upload-keystore.jks` and writes the signing config into `local.properties`.

## Publishing to the download repo (this fork)

The in-app updater reads the [ejjat0909/spotube-download](https://github.com/ejjat0909/spotube-download) repository:

```bash
GH_TOKEN=... tools/publish-download.sh <apk> <version> ["one change" ["another" ...]]
```

Each note is one line of the `notes` list in `version.json`, shown as bullets in the update dialog. `spotube.apk` is always the latest and `version.json` points at it; every `spotube_<version>.apk` stays.

The update logic is in `modules/update/` (`AppUpdateService`, with the Android installer in `androidMain`). It bypasses GitHub's 5-minute cache and re-checks after 15 seconds.

## Installing a signed build on a phone

```bash
tools/install-release-android.sh            # the one connected phone
tools/install-release-android.sh --device SERIAL
tools/install-release-android.sh --dry-run  # only checks
```

It needs `release.signing.*` in `composeApp/local.properties` and a pinned Rust (`rustup override set 1.99.1`). It never uninstalls an existing copy.

## Package managers

Templates live in `packaging/<target>` (`linux`, `aur`, `flatpak`, `winget`, `chocolatey`, `homebrew`) and are rendered by `:composeApp:renderPackaging<Target>` into `composeApp/build/packaging/<target>`. Never hand-write versions, checksums or release notes into them.

- Checksums come from the release assets given in `-PpackagingArtifactsDir=<dir>`.
- Release notes come from `git-cliff` with `cliff.toml` (needs full git history). Pass `-Pnightly=false` for a stable render.
- `packaging/package-linux-tarball.sh` makes the `spotube-linux-<version>-<arch>.tar.xz` used by the AUR and Flathub.
- `.github/workflows/spotube-publish-binary.yml` (input `tag`) pushes to Flathub, the AUR, WinGet, Chocolatey and the Homebrew tap.
- The Homebrew cask picks `Spotube-macos-{apple-silicon,intel}.dmg`; keep those asset names in sync with the release workflow.
