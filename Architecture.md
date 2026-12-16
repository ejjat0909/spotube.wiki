# Architecture

## Gradle modules

| Module | What it is |
| --- | --- |
| `:composeApp` | The main app (Android, iOS, desktop JVM) |
| `:plugin_interfaces` | The plugin API contracts; exports `zipline.core` and `semver`; has JVM and JS targets |
| `:js_plugin_example` | A Zipline JavaScript plugin template |

Dependency versions live only in `gradle/libs.versions.toml`. Kotlin is 2.4.21 with JVM target 11.

## Entry points

| Platform | File |
| --- | --- |
| Desktop | `composeApp/src/jvmMain/kotlin/org/spotube/spotube/main.kt` |
| Android | `composeApp/src/androidMain/kotlin/org/spotube/spotube/MainActivity.kt` |
| iOS | `MainViewController.kt` (iosMain) and `iosApp/iosApp/ContentView.swift` |

## Source sets

`composeApp` has `commonMain`, `mobileMain`, `androidMain`, `androidJvmMain`, `jvmMain`, `iosMain`, plus `nightly` (flavor resources) and `commonTest`/`jvmTest`. Pure Compose/Material3 UI lives in `commonMain`; use `expect`/`actual` only when a platform API is truly required.

## Code layout (`org.spotube.spotube`)

- **`core/`**: infrastructure used everywhere: `audioplayer`, `db`, `di` (Koin), `network`, `jam`, `playback`, `remote`, `scrobble`, `discord`, `i18n`, `ui` (components and the theme engine), `zipline` (plugin runtime), `zip` (safe archive handling), `webview` and more.
- **`modules/`**: features, one folder each: `home`, `search`, `library`, `playlist`, `album`, `artist`, `lyrics`, `downloads`, `equalizer`, `jam`, `plugin`, `settings`, `shell`, `update`, `welcome`, `tutorial`, `support`, `devices`, `blacklist`, `saved_tracks`, `webview`.

## Conventions

- **ViewModels own all state and logic.** A composable collects one `StateFlow<UiState>` and forwards events back. No filtering, derivation or `LaunchedEffect` state syncing inside composables.
- **All user-facing strings** come from `composeResources/values/strings.xml` via `stringResource(Res.string.xxx)`. Outside composables, import `getString` from `org.spotube.spotube.core.i18n`, not from the Compose resources library (the library version makes a blocking D-Bus call on Linux that crashed the app from background threads).
- **Adaptive UI:** `AdaptiveDropdownBottomSheet` and `AdaptiveDialogBottomSheet` switch between a menu/dialog on large screens and a bottom sheet on small ones.
- **Networking:** never create an `HttpClient` directly; inject `HttpClientFactory`. Never call `api.github.com` directly; use `GitHubClient` (cached, rate-limit aware). Do not add `ktor-client-cio` (no TLS on Kotlin/Native).
- **Untrusted archives:** plugin and theme packages are read through `core/zip/SafeZip.kt` or the stricter in-memory theme reader. Never extract with a bare `ZipInputStream`.
- **Libraries needed by the desktop app:** JavaFX is required and the `--add-opens` JVM flags in `compose.desktop.application.jvmArgs` must be kept.

## Desktop specifics

- A transitive webview dependency registers a `Dispatchers.Main` that bypasses the Swing event thread. The app overrides it with `SwingMainDispatcherFactory` (`core/coroutines`, priority `Int.MAX_VALUE`). Do not remove it or its `META-INF/services` entry.
- Desktop ships as GraalVM native images. Reflection metadata lives in `composeApp/graalvm/reachability-metadata.json`.

## Audio stack

| Platform | Engine |
| --- | --- |
| Desktop | libVLC through vlcj |
| iOS | MobileVLCKit through a Swift `NativePlayerEngine` |
| Android | Media3 ExoPlayer |

Track analysis runs in a Rust library (`commonMain/rust/audio_analysis.rs`, uniffi, built through Gobley). See [Audio Features](Audio-Features).

## Testing reality

Tests exist for the equalizer, crossfade, normalization, themes, Group Jam sync, the local library and archive safety (see each feature page). Several suites are opt-in through environment variables (for example `JAM_TEST_URL`, `CROSSFADE_VLC_TEST`).
