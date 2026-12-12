<p align="center">
  <a href="https://github.com/bjarneo/cliamp">
    <img src="banner.svg" alt="cliamp playing a track in the terminal, with the spectrum visualizer, the playlist and the settings panel" width="100%">
  </a>
</p>

<h3 align="center">A retro music player for your terminal, inspired by Winamp.</h3>

<p align="center">
  <a href="https://github.com/bjarneo/cliamp"><b>Source</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://docs.cliamp.stream"><b>Docs</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://discord.gg/4VpCzXPuj2"><b>Discord</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://cliamp.stream"><b>cliamp.stream</b></a>
</p>

<p align="center">
  <a href="https://github.com/bjarneo/cliamp/stargazers"><img src="https://img.shields.io/github/stars/bjarneo/cliamp?style=flat&label=stars&color=9ece6a&labelColor=1c1b2e" alt="GitHub stars"></a>
  <a href="https://github.com/bjarneo/cliamp/releases/latest"><img src="https://img.shields.io/github/v/release/bjarneo/cliamp?style=flat&label=release&color=9ece6a&labelColor=1c1b2e" alt="Latest release"></a>
  <a href="https://github.com/bjarneo/cliamp/blob/main/LICENSE"><img src="https://img.shields.io/github/license/bjarneo/cliamp?style=flat&label=license&color=9ece6a&labelColor=1c1b2e" alt="MIT license"></a>
</p>

```sh
curl -fsSL https://cliamp.stream/install.sh | sh
```

The [install guide](https://github.com/bjarneo/cliamp#install) also covers Homebrew, the AUR, Nix and Windows.

## Play

```sh
cliamp                              # browse the cliamp radio channels
cliamp ~/Music                      # play a directory
cliamp *.mp3 *.flac                 # play files
cliamp https://example.com/stream   # play a URL
cliamp --provider podcast           # browse and subscribe to podcasts
cliamp setup                        # connect your servers and services
```

In the player, press `Space` to play or pause. Press `v` to change the visualizer and `e` to change the EQ preset. Press `R` to browse about 58,000 radio stations. Press `Ctrl+K` to see every key.

## What it plays

- Local files, directories, M3U and PLS playlists, and `ssh://` paths
- HTTP streams, HLS, podcasts and internet radio
- Navidrome, Plex, Jellyfin, Emby, Lyrion and Audiobookshelf servers
- Spotify, Tidal, Qobuz, YouTube, YouTube Music, SoundCloud, Mixcloud, Bandcamp, iBroadcast, NetEase Cloud Music, Yandex Music and Telegram

## What it does

- Spectrum visualizers, a 10-band parametric EQ and synced lyrics
- 22 built-in themes, from Winamp to Tokyo Night
- Remote control from scripts and status bars with `cliamp toggle`, `cliamp next` and `cliamp status --json`
- Media keys through MPRIS on Linux, Now Playing on macOS and global hotkeys on Windows
- A headless mode with `cliamp --daemon`
- Plugins for scrobbling, notifications, status bars and visualizers

## Projects

| Repository | What it is |
|---|---|
| [**cliamp**](https://github.com/bjarneo/cliamp) | The terminal player for Linux, macOS and Windows. Written in Go with Bubbletea. |
| [**kleeamp**](https://github.com/cliamp/kleeamp) | The Android client for radio, podcasts and your own music servers. |
| [**cliamp-server**](https://github.com/cliamp/cliamp-server) | An internet radio server. Point it at a music directory to start a Shoutcast-compatible station. |
| [**omarchy-cliamp-theme**](https://github.com/cliamp/omarchy-cliamp-theme) | A neon synthwave theme for Omarchy in the colors of cliamp. |

## Provider plugins

Each repository holds a standalone WebAssembly provider and its source.

| Type | Providers |
|---|---|
| Streaming | [Tidal](https://github.com/cliamp/provider-tidal) &middot; [Qobuz](https://github.com/cliamp/provider-qobuz) &middot; [YouTube Music](https://github.com/cliamp/provider-ytmusic) &middot; [SoundCloud](https://github.com/cliamp/provider-soundcloud) &middot; [Mixcloud](https://github.com/cliamp/provider-mixcloud) &middot; [Bandcamp](https://github.com/cliamp/provider-bandcamp) &middot; [NetEase Cloud Music](https://github.com/cliamp/provider-netease) &middot; [Yandex Music](https://github.com/cliamp/provider-yandex) |
| Libraries and servers | [Audiobookshelf](https://github.com/cliamp/provider-audiobookshelf) &middot; [Lyrion](https://github.com/cliamp/provider-lyrion) &middot; [iBroadcast](https://github.com/cliamp/provider-ibroadcast) &middot; [Telegram](https://github.com/cliamp/provider-telegram) |

To write your own plugin, read the [plugin guide](https://github.com/bjarneo/cliamp/blob/main/docs/plugins.md).

## Community

- Ask questions and share your setup on [Discord](https://discord.gg/4VpCzXPuj2).
- Report bugs and request features in the [cliamp issues](https://github.com/bjarneo/cliamp/issues).
- Listen together on [cliamp radio](https://cliamp.stream/#radio).
