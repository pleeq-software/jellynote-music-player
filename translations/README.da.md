<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Gratis musikafspiller til Jellyfin, Plex eller en mappe på din computer, til macOS, Linux og FreeBSD. Den markerer sangens dele på tidslinjen, så du kan springe direkte til omkvædet eller droppet.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Installation</a> · <a href="https://getjellynote.app/docs/">Dokumentation</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote med Beatport-playlisten](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · **Dansk** · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Spring til omkvædet, på beatet

Jellynote analyserer hvert nummer og markerer på tidslinjen de steder, hvor musikken skifter. De ligger ofte tæt på introen, omkvædet eller droppet. Tryk på ← eller → for at springe fra den ene markering til den næste. Under afspilning lander hvert spring på beatet, så musikken holder takten.

## [Auto-DJ til Jellyfin og Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mixer sangene i din Jellyfin- eller Plex-playliste ind i hinanden som et DJ-sæt. Den matcher tempoet på de to numre og starter det næste på beatet, så playlisten spiller uden pauser. Den er i beta og kører på macOS, Linux og FreeBSD.

![Jellynote i DJ Deckroom, der mixer mellem to decks](../assets/screenshots/auto-dj.png)

## Mere i appen

Din servers playlister i sidepanelet, de samme som du ser i Jellyfin eller Plex.

<details>
<summary>Alle sange</summary>

Hvert nummer i biblioteket med playlister, BPM og længde.

![Jellynote med All Songs: numre med playlister, BPM og længde](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Albumvisning</summary>

Bladr i dine albums som i plader.

![Jellynote viser albums som plader](../assets/screenshots/albums.png)

</details>

<details>
<summary>Handlinger for numre</summary>

Åbn kunstneren fra et nummers menu, eller føj nummeret til en playliste.

![Jellynote med et nummers menu åben: Add to Playlist, Go to Artist og mere](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Installation

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Installer med Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Pak arkivet ud, og træk Jellynote.app til Programmer.

Opdateringer · Jellynote → Check for Updates…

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

## Jellyfin, Plex eller en mappe

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Serveradresse → brugernavn og adgangskode → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Godkend i browseren → server → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Virker det med mit setup?

<details>
<summary>Skal jeg bruge et Jellyfin- eller Plex-plugin?</summary><p>Nej. Appen analyserer numre uden plugin.</p>
</details>

<details>
<summary>Kan jeg bruge det uden en server?</summary><p>Ja. Vælg <b>Local Folder</b> på loginskærmen og derefter mappen med din musik. Se <a href="https://getjellynote.app/docs/servers/local-folder/">Afspil musik fra en mappe</a>.</p>
</details>

<details>
<summary>Skal jeg bygge mit bibliotek eller mine playlister op igen?</summary><p>Nej. Log ind på din eksisterende Jellyfin- eller Plex-server. Du kan gennemse biblioteket og gemme ændringer i playlister tilbage på serveren.</p>
</details>

<details>
<summary>Virker Jellynote med Jellyfin 12?</summary><p>Ja. Jellynote virker med Jellyfin 10.x og 12.x. Se <a href="https://getjellynote.app/docs/servers/jellyfin/">Forbind til Jellyfin</a>.</p>
</details>

<details>
<summary>Findes der en version til Windows, iPhone eller Android?</summary><p>Ikke endnu. Jellynote er en desktopapp til macOS (Apple silicon), Linux og FreeBSD.</p>
</details>

<details>
<summary>Ændrer den mine musikfiler eller tags?</summary><p>Nej. Analyseresultaterne gemmes i en lille database på din computer, cirka 1,5&nbsp;kB pr. nummer. Jellynote skriver kun til din server for at gemme ændringer i playlister, favoritter og hvilke numre du har afspillet.</p>
</details>

<details>
<summary>Er det open source? Er det sikkert?</summary><p>Jellynote er gratis, men har lukket kildekode. Ingen konto og ingen reklamer. Mac-appen er signeret og notariseret af Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Feedback](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
