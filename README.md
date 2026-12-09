# Spotify Overlay for macOS

Spotify Overlay keeps the current track and playback controls in a floating window above your other apps. It works with Spotify running on your Mac.

[**Download Spotify Overlay 0.1.1 for macOS**](https://github.com/tchskk/spotify-overlay-downloads/releases/download/v0.1.1/Spotify-Overlay-v0.1.1-macOS-Universal-Preview.dmg)

This preview requires **macOS 14 or later** and works on both Apple silicon and Intel Macs.

## Screenshots

<p align="center">
  <img src="./spotify-overlay-expanded.png" width="568" alt="Expanded Spotify Overlay with album art, playback controls, and a demo playlist">
  <br><em>Expanded player with playlist tracks</em>
</p>

<p align="center">
  <img src="./spotify-overlay-compact.png" width="252" alt="Compact Spotify Overlay showing the current track, artist, album, and playlist">
  <br><em>Compact now-playing card</em>
</p>

## Install and open

1. Open the downloaded DMG and drag **Spotify Overlay** into **Applications**.
2. Launch **Spotify Overlay** from Applications.
3. If macOS blocks this unnotarized preview, dismiss the alert. Go to **System Settings → Privacy & Security**, scroll down to **Security**, click **Open Anyway** for Spotify Overlay, and confirm **Open**. This is a one-time approval for the installed copy. [Apple’s first-launch instructions](https://support.apple.com/en-us/102445)
4. Open the Spotify desktop app and leave it running. In the overlay, click **Enable playback controls**, then click **Allow** when macOS asks. If you previously denied access, go to **System Settings → Privacy & Security → Automation** and turn on **Spotify** under **Spotify Overlay**.

## Connect your Spotify library (optional)

Basic playback controls work with the macOS permission above. To browse available playlists and tracks in the overlay, connect your own Spotify Personal developer app.

1. Sign in with the same Spotify account you use on your Mac. Owning a Spotify Personal developer app requires Spotify Premium. [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) · [Spotify access tiers](https://developer.spotify.com/personal/documentation/web-api/concepts/access-tiers)
2. Create an app in the Dashboard, select **Web API**, and add this exact redirect URI

   `com.tchskk.spotifyoverlay://oauth/callback`

3. Copy the app’s **Client ID**. Keep the **Client Secret** private. [Spotify’s app setup guide](https://developer.spotify.com/personal/documentation/web-api/concepts/apps)
4. Click the music-note icon in the macOS menu bar, choose **Spotify Library Settings…**, paste your Client ID, and click **Connect Spotify**. Approve the connection in your browser and return to the overlay.

Start with a playlist you own. Spotify’s Personal tier restricts access to some playlists and their tracks. [Spotify playlist access](https://developer.spotify.com/personal/documentation/web-api/concepts/playlists)

## Use and close the overlay

- Resize the window from an edge or the lower-left grip to reveal more controls and the track list.
- Right-click a blank area in the overlay and choose **Close** to quit. You can also choose **Quit Spotify Overlay** from the music-note menu.

Spotify Overlay is an independent app and is unaffiliated with Spotify.
