# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When Dxcufgb's Debug Recorder is installed and a GM records, Scenario Soundtracks adds a snapshot of its runtime state and leaves breadcrumbs. Without the recorder nothing changes. The data holds only counts, on/off values, numbers and the module's own fixed values; GM-made themes appear as `custom`. It never contains playlist, folder, theme or scene names, links, playlist or video ids, Spotify logins or the Client ID. Errors appear only as a built-in error class name or `other`, plus a numeric code.

**Snapshot**

- **General:** ready, GM, responsible GM, secure context, panel open, number of bars, combats switched, export version
- **Library counts:** folders and suggested folders; playlists by source (Spotify, YouTube, YouTube Music, invalid) and by kind; playlists not shuffled or with their own volume; built-in, custom, non-empty and sequence scenarios; bindings; combat automation (scenario, restore after combat)
- **Playback state:** playing, list found, source and kind, scenario, paused, skip count, automatic, has previous, rotations
- **Engine:** enabled, current backend / kind / started / paused / in step, has a song, volume, sync failures, last error
- **YouTube player:** API loaded, player created, kind, wants to play, shuffle, errors in a row, last error code
- **Spotify:** configured, connected, SDK loaded, player created, device ready, playing, warnings shown
- **Scenes:** bound, no soundtrack, undecided, postponed

**Breadcrumbs:** `playback.playScenario`, `playback.playList`, `playback.control`, `playback.refused`, `engine.play`, `engine.stop`, `engine.syncFailed`, `youtube.error`, `spotify.login`, `spotify.error`, `scene.prompt`, `scene.play`, `combat.start`, `combat.end`, `transfer.export`, `transfer.import`, `app.render`
