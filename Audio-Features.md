# Audio Features

All of these live under `core/audioplayer/` and work on desktop, Android and iOS unless noted.

## Equalizer

- One **10-band** curve at the ISO octave bands, 31.25 Hz to 16 kHz, on every platform.
- Built-in presets, plus **your own saved presets** (ids prefixed `user:`, capped in number).
- **Preamp:** 0 dB means "as loud as with the equalizer off" on every platform.
- **Per-output profiles:** optionally keep a different curve for each audio output (speakers, headphones, Bluetooth).
- Open it from the player's more-options menu or **Settings > Playback**. Edits are heard immediately.
- Implementation: vlcj `Equalizer` on desktop, `VLCAudioEqualizer` on iOS, a Media3 audio processor with biquad filters on Android (not the Android system equalizer, whose bands differ per device).

## Crossfade

- **Settings > Playback** has a stepped slider, 0 (off) up to the maximum.
- Only natural track ends are crossfaded: not skips, seeks, repeat-one, the last track without loop-all, tracks that are too short, or [Group Jam](Group-Jam) sessions.
- The main player never plays two tracks. A muted second player opens the same track at the fade start, then the two overlap and equal-power curves fade out the old track and in the new one.
- Anything unexpected (a skip mid-fade, a seek past the fade) cancels cleanly with a short fade-out.
- The player screens keep showing the outgoing track until the incoming one is louder.

## Smart transitions (default on)

Uses the Rust track analysis to plan each fade: it ends at the music's end, follows a track's own fade-out, and starts the next track early by its leading silence. Tracks on the same album are not crossfaded. With crossfade off it still skips silence between tracks. Without measurements everything behaves like a plain crossfade.

## Loudness normalization (default off)

- Measures integrated loudness (EBU R128), sample peak and music start/end with a Rust analyser (`audio_analysis.rs`).
- The gain is chosen when a track starts, never mid-track. Boosts stop at a -1 dBFS peak; unmeasured tracks are never boosted.
- Streamed tracks are measured from the music cache, so music caching should be on.
- HE-AAC and AAC-Main are not supported by the decoder, so those tracks are simply not normalized.

## Audio outputs

- Desktop lists audio output devices; Android lists `AudioManager` devices; iOS shows the current route and uses Apple's route picker to switch.
- The output button appears in the large and expanded players and is hidden when there is only one device.
- The choice is remembered (`UserSettings.audioOutputId`; empty means the system default).

## Tests

- `EqualizerTest`, `CrossfadeTest`, `NormalizationTest`.
- Opt-in: `CrossfadeVlcTest` (`CROSSFADE_VLC_TEST=1`) and `CrossfadePulseVolumeTest` (`CROSSFADE_PULSE_TEST=1`, Linux/PulseAudio).
- Rust: `cargo test` in `composeApp/`; run the analyser on real files with `ANALYSIS_FILES=a:b cargo test -- --ignored`.

## Notes for developers

- libVLC's volume is perceptual, so desktop and iOS convert a linear gain with `libVlcVolumeForGain` (cube root); Android's volume is linear and fades are applied inside the audio processor, sample-accurately.
- libVLC filters before its input buffer, so desktop and iOS set the network and file caching to 300 ms; raising it delays equalizer changes.
- UI reads the current track through `NowPlayingDisplay`, not `currentQueueEntryFlow` or `positionFlow`, so crossfades display correctly.
