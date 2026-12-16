# Features

## Core

- **Plugin powered.** Music metadata, audio, lyrics and scrobbling all come from plugins, so any platform or custom service can be supported. See [Plugins](Plugins).
- **Cross-platform.** One codebase for desktop, Android and iOS.
- **Downloads.** Tracks can be downloaded with tagged metadata.
- **Synced lyrics.** Time-synced lyrics regardless of whether the plugin provides them.
- **Local playback control.** Playback runs on the device, not on a server.
- **Small and fast.** Desktop builds are GraalVM native images; the Rust analysis library is size-optimised in release builds.
- **No telemetry.** No diagnostics or user data collection. See the [privacy policy](https://github.com/ejjat0909/spotube/blob/master/PRIVACY_POLICY.md).

## Sound

- 10-band **equalizer** with presets, saved presets and per-output profiles.
- **Crossfade** between tracks, with optional **smart transitions** that follow each track's own fade-out and skip silence.
- **Loudness normalization** (EBU R128) so tracks play at a similar volume.
- **Audio output selection** on every platform.

Details: [Audio Features](Audio-Features).

## Social and connected

- **Group Jam:** listen in sync with friends in a shared room. See [Group Jam](Group-Jam).
- **Android Auto and CarPlay.** See [Car Integration](Car-Integration).
- **Discord** rich presence integration (`core/discord`) and **scrobbling** (`core/scrobble`).

## Library

- Online playlists, albums and artists from your plugins, plus **on-device** playlists, albums and artists built from local files. See [Local Library](Local-Library).
- Source filter (All, Online, Local) on each Library tab.

## Look and feel

- Built-in **Millennium** look (Blue, Orange or Lime accent) and the bundled **Modern** theme.
- Installable **theme packages** (`.zip`) with colours, shapes, fonts, icons and per-component styling. See [Themes](Themes).
- Light, Dark and System modes.

## Updates

- In-app update check with a dialog listing the changes. Android installs the downloaded APK. See [Releases and Packaging](Releases-and-Packaging).
- The app is translated into many languages (about 20 languages, one folder each under `composeApp/src/commonMain/composeResources`).
