# Getting Started

## Download

- **Official builds:** https://spotube.org
- **Nightly builds:** https://spotube.org/downloads/nightly
- **Package managers:** the upstream project publishes to Flathub, the AUR (`spotube-bin`), WinGet, Chocolatey and a Homebrew tap (`team-spotube/homebrew-apps`).
- **This fork's Android builds:** `spotube.apk` is always the latest; `spotube_<version>.apk` files are kept for every release, in the [ejjat0909/spotube-download](https://github.com/ejjat0909/spotube-download) repository. The in-app updater reads from there.

### Android channels

Android has two product flavors that install side by side:

| Flavor | Application id | Purpose |
| --- | --- | --- |
| `stable` | the normal id | Regular releases |
| `nightly` | `.nightly` suffix | Beta channel with its own name and icons |

### Linux runtime libraries

The app needs VLC and a few system libraries:

| Distro | Command |
| --- | --- |
| Debian / Ubuntu | `sudo apt-get install libvlc5 vlc-plugin-base libwebkit2gtk-4.1-0 libgtk-3-0 libasound2 libgl1 libxtst6 libxi6 libxrender1` |
| Fedora | `sudo dnf install vlc-libs webkit2gtk4.1 gtk3 alsa-lib mesa-libGL libXtst libXi libXrender` (needs RPM Fusion for `vlc-libs`) |
| Arch / CachyOS / Manjaro | `sudo pacman -S vlc webkit2gtk-4.1 gtk3 alsa-lib libglvnd libxtst libxi libxrender` |
| openSUSE | `sudo zypper install libvlc5 libwebkit2gtk-4_1-0 libgtk-3-0 libasound2 Mesa-libGL1 libXtst6 libXi6 libXrender1` |

On Ubuntu 24.04+ and Debian 13, `libgtk-3-0` and `libasound2` are named `libgtk-3-0t64` and `libasound2t64`; apt resolves this itself. The AppImage bundles its own VLC, GTK and WebKitGTK.

## First run

1. Open Spotube. A welcome flow introduces the app.
2. **Install a plugin.** Spotube ships without a music source of its own: open the plugin manager, install a plugin (a `.smplug` file) and, if it needs it, sign in. See [Plugins](Plugins).
3. Search, open a playlist or album, and play. Music already on your device works without a plugin; see [Local Library](Local-Library).

## Useful settings

- **Settings > Playback:** equalizer, crossfade, loudness normalization, smart transitions, audio output.
- **Settings > Look & feel:** theme, accent colour, Light/Dark/System. See [Themes](Themes).
- **Group Jam server URL:** `UserSettings.jamServerUrl`, defaults to the public server. See [Group Jam](Group-Jam).

## Troubleshooting

| Symptom | Try |
| --- | --- |
| No sound on Linux | Check that VLC libraries are installed (table above). |
| Library tabs show a hint instead of content | No plugin is selected or it is signed out; pick one and sign in. |
| Update check says "rate limited" | GitHub allows 60 unauthenticated requests per hour per IP; wait and retry. |
| Android refuses to install an update | The new build must have a higher `buildNumber` than the installed one. |

If something is still wrong, see [Contributing](Contributing) for how to file a good bug report.
