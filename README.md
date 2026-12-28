<p align="center"><img src="assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Free music player for Jellyfin, Plex or a folder on your computer, for macOS, Linux and FreeBSD. It marks song sections on the seekbar so you can jump to the chorus or the drop.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Installation</a> · <a href="https://getjellynote.app/docs/">Documentation</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote showing the Beatport playlist](assets/screenshots/playlist.png)

**English** · [Español](translations/README.es.md) · [Deutsch](translations/README.de.md) · [日本語](translations/README.ja.md) · [Français](translations/README.fr.md) · [Português (Brasil)](translations/README.pt-br.md) · [Português (Portugal)](translations/README.pt-pt.md) · [Русский](translations/README.ru.md) · [Italiano](translations/README.it.md) · [Nederlands](translations/README.nl.md) · [Polski](translations/README.pl.md) · [Türkçe](translations/README.tr.md) · [简体中文](translations/README.zh-hans.md) · [繁體中文](translations/README.zh-hant.md) · [Čeština](translations/README.cs.md) · [한국어](translations/README.ko.md) · [العربية](translations/README.ar.md) · [Magyar](translations/README.hu.md) · [Svenska](translations/README.sv.md) · [Română](translations/README.ro.md) · [Dansk](translations/README.da.md) · [Suomi](translations/README.fi.md) · [Norsk bokmål](translations/README.nb.md)

## Jump to the chorus, on the beat

Jellynote analyzes every track and marks the places where the music changes on the seekbar. They’re often near the intro, the chorus or the drop. Press ← or → to jump from one mark to the next. While a track plays, each jump lands on the beat, so the music stays in time.

## [Auto DJ for Jellyfin and Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mixes the songs of your Jellyfin or Plex playlist one into the next, like a DJ set. It matches the tempos of the two tracks and starts the next one on the beat, so the playlist plays without gaps. It’s in beta and runs on macOS, Linux and FreeBSD.

![Jellynote in DJ Deckroom, mixing between two decks](assets/screenshots/auto-dj.png)

## More in the app

Your server’s playlists in the sidebar, the same ones you see in Jellyfin or Plex.

<details>
<summary>All songs</summary>

Every track in the library, with its playlists, BPM and length.

![Jellynote showing All Songs: tracks with their playlists, BPM and length](assets/screenshots/all-songs.png)

</details>

<details>
<summary>Album view</summary>

Browse your albums as records.

![Jellynote showing albums as records](assets/screenshots/albums.png)

</details>

<details>
<summary>Track actions</summary>

Open the artist from a track’s menu, or add the track to a playlist.

![Jellynote with a track menu open: Add to Playlist, Go to Artist and more](assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Installation

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Install with Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Unzip and drag Jellynote.app to Applications.

Updates · Jellynote → Check for Updates…

### [Linux · AppImage](https://getjellynote.app/docs/install/install-linux/)

**x86_64** · [Jellynote-x86_64.AppImage](https://getjellynote.app/releases/Jellynote-x86_64.AppImage)

```sh
chmod +x ~/Downloads/Jellynote-x86_64.AppImage
~/Downloads/Jellynote-x86_64.AppImage
```

**ARM64** · [Jellynote-aarch64.AppImage](https://getjellynote.app/releases/Jellynote-aarch64.AppImage)

```sh
chmod +x ~/Downloads/Jellynote-aarch64.AppImage
~/Downloads/Jellynote-aarch64.AppImage
```

### [FreeBSD 14 / 15 · amd64](https://getjellynote.app/docs/install/install-freebsd/)

[Jellynote-FreeBSD-amd64.pkg](https://getjellynote.app/releases/freebsd/Jellynote-FreeBSD-amd64.pkg)

```sh
sudo pkg add ~/Downloads/Jellynote-FreeBSD-amd64.pkg
jellynote
```

## Jellyfin, Plex or a folder

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Server URL → username and password → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Approve in your browser → server → profile
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Will it work with my setup?

<details>
<summary>Do I need a Jellyfin or Plex plugin?</summary><p>No. The app can analyze tracks without a plugin.</p>
</details>

<details>
<summary>Can I use it without a server?</summary><p>Yes. On the sign-in screen, choose <b>Local Folder</b>, then the folder with your music. See <a href="https://getjellynote.app/docs/servers/local-folder/">Play music from a folder</a>.</p>
</details>

<details>
<summary>Will I have to rebuild my library or playlists?</summary><p>No. Sign in to your existing Jellyfin or Plex server. You can browse that library and save playlist changes back to the server.</p>
</details>

<details>
<summary>Does Jellynote work with Jellyfin 12?</summary><p>Yes. Jellynote works with Jellyfin 10.x and 12.x. See <a href="https://getjellynote.app/docs/servers/jellyfin/">Connect to Jellyfin</a>.</p>
</details>

<details>
<summary>Is there a Windows, iPhone or Android version?</summary><p>Not yet. Jellynote is a desktop app for macOS (Apple silicon), Linux and FreeBSD.</p>
</details>

<details>
<summary>Does it change my music files or tags?</summary><p>No. Analysis results are stored in a small database on your computer, about 1.5&nbsp;KB per track. Jellynote writes to your server only to save playlist changes, favorites and which tracks you played.</p>
</details>

<details>
<summary>Is it open source? Is it safe to run?</summary><p>Jellynote is free but closed-source. It has no account and no ads. The Mac app is signed and notarized by Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Feedback](../../issues/new/choose) · [© Jellynote](LICENSE.md)
