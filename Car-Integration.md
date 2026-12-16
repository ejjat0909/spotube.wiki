# Car Integration

## Android Auto

- `PlaybackService` is a `MediaLibraryService`; the browse tree is `media/MediaBrowseHelper.kt`.
- The car descriptor is `res/xml/automotive_app_desc.xml` (`media`) and the manifest has the `com.google.android.gms.car.application` meta-data.
- Voice requests ("play X", "play music") arrive as a `MediaItem` with a search query and no id and are handled by `MediaBrowseHelper.playFromSearch`.
- **Testing:** use Google's Desktop Head Unit. There is no automated test.

## CarPlay

- The scene is `iosApp/iosApp/CarPlaySceneDelegate.swift`, declared in `Info.plist`. Content comes from `carplay/CarPlayBridge.kt` in `iosMain`, so no user-facing string lives in Swift.
- Now Playing and the steering wheel buttons come from `IosMediaSession`; nothing is CarPlay-specific there.
- Keep the car screen small: a few big choices, not the library tree.
- CarPlay can launch the app with **no phone window**, so `initKoin` and `NewPipe.init` must not depend on the Compose view. Both go through the idempotent `AppBootstrap` (iosMain). Never call `initKoin()` directly on iOS.

### Entitlement

The `com.apple.developer.carplay-audio` entitlement is granted per Apple developer account.

- Device builds only get it when `CARPLAY_ENTITLEMENTS=iosApp/iosApp.entitlements` is set in `iosApp/Configuration/Config.xcconfig`; signing with it before the provisioning profile has it fails.
- Simulator builds always include it. Enable the CarPlay window in the simulator under **I/O > External Displays > CarPlay**.
