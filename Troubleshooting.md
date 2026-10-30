# Troubleshooting

**A player hears no music at all.**
Browsers only allow sound after you've clicked somewhere on the page, so music starts after a player's first click in Foundry. Also check their **Music** slider in the Playlists tab and **Play soundtracks on this computer** in **Configure Settings**.

**A YouTube video is skipped.**
Some uploads, mostly official music videos from labels, are blocked from playing outside youtube.com. The module skips them and moves to the next video in the playlist.

**A "Mix" playlist won't play.**
Auto-generated "Mix" / "My Mix" playlists (ids starting with `RD`) often won't play outside YouTube. Save the songs to a normal playlist instead.

**A suggested playlist has gaps.**
The videos in the suggested playlists are other people's uploads and can disappear or stop being playable outside YouTube. Preview them with the ↗ link.

**A player hears nothing for Spotify playlists.**
Everyone who wants to hear Spotify needs their own Spotify Premium account and must connect it once with the green Spotify button in the Playlists tab bar. Players without Premium hear nothing for Spotify playlists, but YouTube playlists still work for them. In *development mode* only accounts listed under **User Management** in the Spotify app may log in. See [Spotify Setup](Spotify-Setup).

**Spotify doesn't work over my LAN address.**
Spotify does not accept plain `http://` addresses such as `http://192.168.x.x:30000`. Open Foundry over `https://`, or on the host machine at `http://127.0.0.1:30000`.

**Spotify doesn't work in the Foundry app.**
It doesn't work in the **Foundry desktop app**, because the app lacks the DRM component Spotify needs. Join in a browser (Chrome, Edge or Firefox) instead.

**Players are on different Spotify tracks.**
Each person's Spotify plays on their own account, so they hear the same playlist but may be on different tracks.

**A player gets "Only the GM can control the soundtrack."**
Only the GM can change the music; the playback macro calls are refused for players. See [API](API#who-may-call-what).

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-scenario-soundtracks/issues).
