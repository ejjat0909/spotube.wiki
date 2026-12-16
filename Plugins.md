# Plugins

Spotube has no built-in music source. Everything it plays or shows comes from **plugins**, which are JavaScript bundles run by [Zipline](https://github.com/cashapp/zipline) inside the app.

## What a plugin can do

A plugin declares its **abilities** in `plugin.json`:

| Ability | Meaning |
| --- | --- |
| `METADATA` | Search, playlists, albums, artists, the user's library |
| `AUDIO` | Resolves a track to a playable audio stream |
| `LYRICS` | Provides lyrics |
| `SCROBBLE` | Reports listening history |

and the **capabilities** it needs: `PERSISTENT_STORAGE`, `NETWORK_REQUESTS`, `WEBVIEW` (for sign-in pages). `cookieDomains` lists the domains whose cookies it may use.

Example manifest (`js_plugin_example/plugin.json`):

```json
{
  "name": "js_plugin_example",
  "version": "1.0.0",
  "description": "A simple JavaScript plugin example.",
  "apiVersion": "0.2.0",
  "author": "Kingkor Roy Tirtho",
  "capabilities": ["PERSISTENT_STORAGE", "NETWORK_REQUESTS", "WEBVIEW"],
  "cookieDomains": ["example.com", "*.example.com"],
  "abilities": ["METADATA", "AUDIO", "LYRICS", "SCROBBLE"]
}
```

## Writing a plugin

1. Start from the `:js_plugin_example` module. Its entry point is `mainFunction = "org.spotube.js_plugin_example.main"` in `js_plugin_example/build.gradle.kts`.
2. Implement the contracts from `:plugin_interfaces`.
3. Package it:

```bash
./gradlew :js_plugin_example:packageDevelopmentPlugin
./gradlew :js_plugin_example:packageProductionPlugin
```

The output is a `.smplug` file in `js_plugin_example/build/distributions/`.

4. Test the plugin API contracts with `:plugin_interfaces:jvmTest`, `:plugin_interfaces:jsTest` and `:js_plugin_example:jsTest`.

## Installing and managing

Plugins are installed from the plugin manager inside the app. Installing a `.smplug` goes through the safe archive reader (`core/zip/SafeZip.kt`): entry names are normalised, the target is re-checked to be inside the destination and size/count limits are enforced on decompressed bytes, so a malicious archive cannot escape the plugin folder or exhaust memory. Install only plugins you trust: a plugin runs code and can make network requests.

## HTTP from plugins

A plugin's unauthenticated GET requests to GitHub go through the app's cached `GitHubClient`, so they share its rate-limit handling.

## Where plugins show up

- Library tabs (Playlists, Albums, Artists) merge online items from the selected plugin with [local ones](Local-Library). If no plugin is selected or it is logged out, the tab shows a hint instead of loading forever.
- Lyrics, scrobbling and audio resolution use the plugin that provides that ability.
