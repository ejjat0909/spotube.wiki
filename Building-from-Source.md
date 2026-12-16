# Building from Source

Spotube is a Compose Multiplatform app. Always use the Gradle wrapper (`./gradlew`, or `gradlew.bat` on Windows).

## Prerequisites

- **JDK 21** to run Gradle (the Gradle daemon JDK, a JetBrains JDK 21, and GraalVM are provisioned automatically).
- **Rust** (`rustup` and `cargo`) for the library built through [Gobley](https://gobley.dev). Gobley 0.3.7 breaks on Cargo 1.100+, so pin Rust with `rustup override set 1.99.1`.
- **Android SDK**, only for Android builds.
- **[ComposeNativeWebview](https://github.com/kdroidFilter/ComposeNativeWebview)**, not yet on Maven Central. Clone it at the commit pinned as `COMPOSE_WEBVIEW_COMMIT` in `.github/workflows/spotube-release-binary.yml` and run `./gradlew publishToMavenLocal` in it.
- **Linux only:** the runtime libraries from [Getting Started](Getting-Started), including VLC.

## Run in development

Desktop (JVM), the fastest edit/run loop:

```bash
./gradlew :composeApp:run
```

Android debug APK:

```bash
./gradlew :composeApp:assembleStableDebug
```

Use `assembleNightlyDebug` for the nightly channel. To install a local debug build over an installed nightly, put `buildNumber=<that nightly's number or higher>` in `composeApp/local.properties`.

Development builds skip the release-only optimisations, so they stay fast.

> Do not rebuild with Gradle while the desktop app is running from the same checkout: the resource jar is replaced and the app crashes with `ZipException: invalid LOC header`.

## iOS

- Audio uses MobileVLCKit from CocoaPods (`iosApp/Podfile`), driven by `iosApp/iosApp/VlcPlayerEngine.swift`.
- Open and build **`iosApp/iosApp.xcworkspace`** (not the `.xcodeproj`) with the shared `iosApp` scheme. Its build pre-action runs `iosApp/scripts/ensure-pods.sh`, which runs `pod install` when `Pods/` is missing or stale.
- A per-user `iosApp` scheme in `xcuserdata` shadows the shared one and skips that step; delete it.
- Android Studio's own Xcode run configuration can crash with newer Xcode. Use the committed `iosApp (Simulator)` shell run configuration (`.run/`, runs `iosApp/scripts/run-simulator.sh`) or Xcode itself.
- CarPlay on a device needs an entitlement; see [Car Integration](Car-Integration).

## Build the desktop app

A native build takes about **10 minutes**, uses **every CPU core** and peaks at **about 15 GB of RAM**.

| OS | Requirements |
| --- | --- |
| Linux | `gcc`, `zlib` headers, `patchelf`; `rpm` for `.rpm`, `fuse` and `zstd` for `.AppImage` |
| macOS | Xcode Command Line Tools (`xcode-select --install`) |
| Windows | Visual Studio Build Tools with "Desktop development with C++" |

Nucleus downloads GraalVM CE on the first build; set `GRAALVM_HOME` to use your own.

```bash
./gradlew :composeApp:createGraalvmNativeDistributable
```

Output: `composeApp/build/compose/binaries/main/graalvm-app/`. Keep the `spotube` binary next to the libraries it was built with.

Build and launch in one step:

```bash
./gradlew :composeApp:runGraalvmNativeDistributable
```

### Installers

Each OS builds only its own.

| OS | Command |
| --- | --- |
| Linux | `./gradlew :composeApp:packageGraalvmDeb :composeApp:packageGraalvmRpm` |
| Linux (AppImage) | `./gradlew :composeApp:packageGraalvmAppImage -PappImage=true` |
| Windows | `./gradlew :composeApp:packageGraalvmExe` (or `packageGraalvmMsi`) |
| macOS | `./gradlew :composeApp:packageGraalvmDmg` |

Output: `composeApp/build/compose/binaries/main/graalvm-<format>`. Add `-Pnightly=true` for the nightly channel.

## When the native build breaks but the JVM works

A native image is a closed world: everything reached through reflection, JNI or JNA (vlcj, Zipline, NewPipe, ktor, datastore) must be declared at build time. Symptoms are `ClassNotFoundException`, `NoSuchMethodException` or `MissingReflectionRegistrationError` in the native binary while `:composeApp:run` works.

1. Run `./gradlew :composeApp:runWithNativeAgent` (the JVM with GraalVM's tracing agent).
2. Use the broken feature, then **close the window normally**. Ctrl+C discards the recording.
3. Commit the updated JSON in `composeApp/graalvm/` and rebuild.

`./gradlew :composeApp:runGraalvmNative` is a faster debug loop with a quick `-Ob` build that names the missing registration. Keep the hand-written `uk.co.caprica.vlcj.binding.lib.LibVlc` entry in `reachability-metadata.json`, or playback fails to initialise.

## Production vs development

Production mode turns on automatically for `package*`, `create*`, `notarize*` and `nativeImageCompile` tasks. Force it with `-Pproduction=true|false`.

| Area | Development | Production |
| --- | --- | --- |
| Rust library | fast `debug` profile | `release` with LTO and stripping |
| Desktop app | hot-reloadable JVM app | size-optimised (`-Os`) GraalVM native image |
| Native libs | all | host OS/CPU only |

## Checks and tests

There are no lint or formatter tasks; `:composeApp:check` is the one aggregated check.

```bash
./gradlew :composeApp:check
./gradlew :composeApp:jvmTest
./gradlew :composeApp:iosSimulatorArm64Test
./gradlew :plugin_interfaces:jvmTest :plugin_interfaces:jsTest
./gradlew :js_plugin_example:jsTest
```

Rust tests: run `cargo test` inside `composeApp/`.

Gradle prints a "Default Kotlin Hierarchy Template Not Applied Correctly" warning because `composeApp` uses custom source sets (`mobileMain`, `androidJvmMain`). That is expected.
