# Group Jam

Group Jam lets several people listen to the same queue in sync. Each device plays the audio itself; only small control messages travel through a room server.

## How it works

- **Room server:** a separate repository, [team-spotube/jam-server](https://github.com/team-spotube/jam-server): a Cloudflare Worker with one Durable Object per six-letter room code. It relays small JSON frames and serves the clock. No audio passes through it.
- **Host:** broadcasts the queue and playback anchors (position at a server-time instant).
- **Guests:** follow the anchors by nudging playback rate, and only seek when they are far off.
- **Clock:** `JamClock` and `JamDriftCorrector` do the sync math.

## App code (`core/jam/`)

| Class | Role |
| --- | --- |
| `JamRoomClient` | Ktor WebSocket client: reconnects, keep-alives, clock pings |
| `JamClock`, `JamDriftCorrector` | Sync math |
| `JamRoomService` | Host broadcasts, guest following |

The server URL is `UserSettings.jamServerUrl` (default `DEFAULT_JAM_SERVER_URL` in `SettingsModels.kt`).

## Cost and battery

The room is billed per incoming message and storage write, and on phones every transmission wakes the radio. So: no periodic polling, keep-alives once a minute, guests' sync loops sleep while paused or buffering, anchors go out on change plus a 60 s heartbeat, and anchors are not persisted.

## Security

- The server enforces identity (per-install secret, per-room key, public id), device-level bans (traits only ever sent hashed), host-only powers and flood limits.
- The app treats everything from peers as untrusted and runs media items through `JamMediaItem.sanitized` before loading them.
- A network drop must never crash the app: `JamRoomClient.pump` turns socket failures into a reconnect.

## Protocol changes

The wire frames in `JamRoomClient.kt` must stay in sync with `src/protocol.ts` in jam-server. Bump `PROTOCOL_VERSION` on both sides for a breaking change and land both changes together.

## Tests

- `JamSyncTest` (pure).
- `JamRoomClientIntegrationTest` and `JamSessionSimulationTest` run only with `JAM_TEST_URL` set (run `npm run dev` in a jam-server checkout). `roomSurvivesNetworkLoss` cuts the network with a TCP proxy.
