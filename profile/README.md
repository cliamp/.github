<p align="center">
  <a href="https://cliamp.stream">
    <img src="banner.svg" alt="cliamp. Your music. Your terminal." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://cliamp.stream"><b>Website</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://docs.cliamp.stream"><b>Docs</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/bjarneo/cliamp"><b>Source</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://discord.gg/4VpCzXPuj2"><b>Discord</b></a>
</p>

<p align="center">
  <a href="https://github.com/bjarneo/cliamp/stargazers"><img src="https://img.shields.io/github/stars/bjarneo/cliamp?style=flat&label=stars&color=bda6ff&labelColor=161627" alt="GitHub stars"></a>
  <a href="https://github.com/bjarneo/cliamp/releases/latest"><img src="https://img.shields.io/github/v/release/bjarneo/cliamp?style=flat&label=release&color=bda6ff&labelColor=161627" alt="Latest release"></a>
  <a href="https://github.com/bjarneo/cliamp/blob/main/LICENSE"><img src="https://img.shields.io/github/license/bjarneo/cliamp?style=flat&label=license&color=bda6ff&labelColor=161627" alt="MIT license"></a>
</p>

cliamp is a retro terminal music player inspired by Winamp. It plays local files, podcasts and 58,000 radio stations. It also plays from Spotify, Tidal, Qobuz, YouTube Music, SoundCloud, Navidrome, Plex, Jellyfin and other services. It has a spectrum visualizer, a 10-band EQ and synced lyrics.

```sh
curl -fsSL https://cliamp.stream/install.sh | sh
```

The [install guide](https://github.com/bjarneo/cliamp#install) also covers Homebrew, the AUR, Nix and Windows.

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
