# Local Library

Spotube can play music stored on the device and organise it into playlists, albums and artists next to your online library. Code is in `modules/library/local/`.

## What you get

- **Local playlists:** create, rename, reorder, set a cover. Stored on the device as one JSON document (`spotube_local_playlists.preferences_pb`). Ids look like `local:<hex>` so they never collide with plugin ids. A corrupt store degrades to "no playlists".
- **Local albums and artists:** derived automatically from the media index. Albums group by the trimmed, lowercased album tag. Artists group by every credited artist name, so a multi-artist track appears under each. A group's cover is the first track (alphabetically) with embedded art.
- **Library tabs:** Playlists, Albums and Artists merge online and local items and have a source filter (All, Online, Local). The tabs are not hidden when no plugin is selected; they show a hint for the online part instead.

## Behaviour to know

- Local tracks are referenced by path into the local media index: a file path on desktop, a MediaStore URI on Android. Missing paths are skipped when a playlist is shown.
- Local playback never goes through remote playback or the collection helper, because on-device files cannot stream to remote devices. They call the audio queue directly.
- Picked playlist covers are downscaled to 480 px before they are stored or sent to a plugin, so a full-size gallery image is never uploaded.
- When creating a playlist, the form offers Online or Local as the source.

## Tests

`LocalMediaCollectionsTest` (grouping rules) and `LocalPlaylistRepositoryTest` (create/update/delete, cover conventions, corrupt-store fallback).
