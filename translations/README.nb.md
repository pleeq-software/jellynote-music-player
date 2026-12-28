<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Gratis musikkspiller for Jellyfin, Plex eller en mappe på datamaskinen din, for macOS, Linux og FreeBSD. Den markerer delene av sangen på tidslinjen, så du kan hoppe rett til refrenget eller droppet.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Installasjon</a> · <a href="https://getjellynote.app/docs/">Dokumentasjon</a> · <a href="https://getjellynote.app/blog/">Blogg</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote med Beatport-spillelisten](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · **Norsk bokmål**

## Hopp til refrenget, på takten

Jellynote analyserer hvert spor og markerer på tidslinjen stedene der musikken endrer seg. De ligger ofte nær introen, refrenget eller droppet. Trykk på ← eller → for å hoppe fra én markering til den neste. Under avspilling lander hvert hopp på takten, så musikken holder rytmen.

## [Auto-DJ for Jellyfin og Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mikser sangene i Jellyfin- eller Plex-spillelisten din inn i hverandre, som et DJ-sett. Den matcher tempoet til de to sporene og starter det neste på takten, så spillelisten spiller uten pauser. Den er i beta og kjører på macOS, Linux og FreeBSD.

![Jellynote i DJ Deckroom som mikser mellom to decker](../assets/screenshots/auto-dj.png)

## Mer i appen

Serverens spillelister i sidepanelet, de samme som du ser i Jellyfin eller Plex.

<details>
<summary>Alle sanger</summary>

Hvert spor i biblioteket, med spillelister, BPM og lengde.

![Jellynote med All Songs: spor med spillelister, BPM og lengde](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Albumvisning</summary>

Bla gjennom albumene dine som plater.

![Jellynote viser album som plater](../assets/screenshots/albums.png)

</details>

<details>
<summary>Sporhandlinger</summary>

Åpne artisten fra menyen til et spor, eller legg sporet til i en spilleliste.

![Jellynote med menyen til et spor åpen: Add to Playlist, Go to Artist og mer](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Installasjon

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Installer med Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Pakk ut arkivet og dra Jellynote.app til Programmer.

Oppdateringer · Jellynote → Check for Updates…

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

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Serveradresse → brukernavn og passord → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Godkjenn i nettleseren → server → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Fungerer det med oppsettet mitt?

<details>
<summary>Trenger jeg et Jellyfin- eller Plex-plugin?</summary><p>Nei. Appen analyserer spor uten plugin.</p>
</details>

<details>
<summary>Kan jeg bruke det uten server?</summary><p>Ja. Velg <b>Local Folder</b> på innloggingsskjermen og deretter mappen med musikken din. Se <a href="https://getjellynote.app/docs/servers/local-folder/">Spill av musikk fra en mappe</a>.</p>
</details>

<details>
<summary>Må jeg bygge opp biblioteket eller spillelistene på nytt?</summary><p>Nei. Logg inn på den eksisterende Jellyfin- eller Plex-serveren din. Du kan bla i biblioteket og lagre endringer i spillelister tilbake på serveren.</p>
</details>

<details>
<summary>Fungerer Jellynote med Jellyfin 12?</summary><p>Ja. Jellynote fungerer med Jellyfin 10.x og 12.x. Se <a href="https://getjellynote.app/docs/servers/jellyfin/">Koble til Jellyfin</a>.</p>
</details>

<details>
<summary>Finnes det en versjon for Windows, iPhone eller Android?</summary><p>Ikke ennå. Jellynote er en skrivebordsapp for macOS (Apple silicon), Linux og FreeBSD.</p>
</details>

<details>
<summary>Endrer den musikkfilene eller taggene mine?</summary><p>Nei. Analyseresultatene lagres i en liten database på datamaskinen din, omtrent 1,5&nbsp;kB per spor. Jellynote skriver bare til serveren din for å lagre endringer i spillelister, favoritter og hvilke spor du har spilt.</p>
</details>

<details>
<summary>Er det åpen kildekode? Er det trygt?</summary><p>Jellynote er gratis, men har lukket kildekode. Ingen konto og ingen reklame. Mac-appen er signert og notarisert av Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Tilbakemelding](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
