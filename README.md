# Spotify Overlay for macOS

Spotify Overlay keeps the current track and playback controls in a floating window while Spotify runs on your Mac. Resize it from a compact now-playing card to a player with playlist tracks.

[**Download Spotify Overlay 1.1.1 for macOS**](https://github.com/tchskk/spotify-overlay-downloads/releases/download/v1.1.1/Spotify-Overlay-v1.1.1-build8-macOS-Universal.dmg)

Requires **macOS 14 or later**. The same installer works on Apple silicon and Intel Macs.

## Screenshots

<p align="center">
  <img src="./spotify-overlay-expanded.png" width="568" alt="Expanded Spotify Overlay with the vertical volume slider open and a playlist sorted by Date added">
  <br><em>Expanded player with volume control and a playlist sorted by Date added</em>
</p>

<p align="center">
  <img src="./spotify-overlay-player.png" width="292" alt="Compact player showing elapsed time and song duration below the seek bar, with an inset resize grip">
  <br><em>Compact player with playback controls and song timer</em>
</p>

<p align="center">
  <img src="./spotify-overlay-compact.png" width="252" alt="Compact Spotify Overlay showing the current track and artwork">
  <br><em>Compact now-playing card in the Light theme</em>
</p>

<p align="center">
  <img src="./spotify-overlay-settings.png" width="440" alt="Settings showing Dark, Light, Black Tint and White Tint themes, the Tint opacity slider, and API usage">
  <br><em>White Tint, custom opacity, and Spotify API usage</em>
</p>

## Install or update

1. Open the DMG and drag **Spotify Overlay** into **Applications**. If you are updating, quit the previous version first and choose **Replace** when Finder asks.
2. Open **Spotify Overlay** from Applications. If macOS blocks the first launch, dismiss the alert, then go to **System Settings → Privacy & Security**. Under **Security**, click **Open Anyway** for Spotify Overlay and confirm **Open**. [Apple's first-launch instructions](https://support.apple.com/en-us/102445)
3. Open the Spotify desktop app and start a track. In the overlay, click **Enable playback controls**, then **Allow** when macOS asks. If you previously denied access, enable Spotify under **System Settings → Privacy & Security → Automation → Spotify Overlay**.

## Connect your library

Basic play, pause, skip, and seek work with macOS Automation. For playlist and album browsing, saving tracks, and starting tracks in the background, connect your own Spotify Personal developer app.

1. Sign in to the Spotify Developer Dashboard with the account you use on your Mac. Spotify Premium is required to own a Personal-tier app. [Developer Dashboard](https://developer.spotify.com/dashboard) · [Spotify access tiers](https://developer.spotify.com/personal/documentation/web-api/concepts/access-tiers)
2. Create an app, select **Web API**, and register this exact redirect URI. [Spotify app setup](https://developer.spotify.com/personal/documentation/web-api/concepts/apps)

   `com.tchskk.spotifyoverlay://oauth/callback`

3. Copy its **Client ID**. Right-click a blank part of the overlay, choose **Settings**, paste the ID, and click **Connect Spotify**. Approve the connection in your browser. You can also open Settings from the music-note menu in the menu bar.
4. Resize the overlay to show the playlist picker. Start with a playlist you own. Spotify Personal limits access to some playlists and tracks. [Spotify playlist access](https://developer.spotify.com/personal/documentation/web-api/concepts/playlists)

Use **Disconnect** in Settings to remove the connection and clear cached playlist and like information.

## Use the overlay

- **Resize** from a window edge or the lower-left grip to reveal playback controls and the song timer, then expand further to browse playlist tracks.
- **Adjust volume** by hovering over or clicking the speaker icon beside Save in the expanded player.
- **Sort playlist tracks** by clicking **Date added**. The overlay remembers this choice for each playlist. Spotify controls the upcoming queue.
- **Change the look** in **Settings → Overlay appearance**. Choose Dark, Light, Black Tint, or White Tint. The tint themes each remember their own opacity.
- **Update the playlist list** with **Refresh Library** in the playlist dropdown. **Library last refreshed** shows when the playlist list was last updated.
- **Update a playlist's tracks** by selecting the playlist, then right-clicking a blank area and choosing **Refresh Playlist**. Its last refresh appears in the same menu.
- **Save songs** using the plus button. Choose Liked Songs or one of your editable playlists. Cached membership is reused, and an unknown status can be checked from the save picker.
- **Check Spotify API activity** in Settings. See recent request counts by feature and the cooldown time if Spotify has limited requests. Playlist pages load on demand and previously fetched pages are reused from a local cache.
- **Quit** using **Close** in the blank-space right-click menu or **Quit Spotify Overlay** in the menu bar.

Spotify Overlay is an independent app and is unaffiliated with Spotify.
