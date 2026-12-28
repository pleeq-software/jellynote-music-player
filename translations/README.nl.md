<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Gratis muziekspeler voor Jellyfin, Plex of een map op je computer, voor macOS, Linux en FreeBSD. Hij markeert de delen van een nummer op de tijdbalk, zodat je meteen naar het refrein of de drop springt.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Installatie</a> · <a href="https://getjellynote.app/docs/">Documentatie</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote met de Beatport-playlist](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · **Nederlands** · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Spring naar het refrein, op de beat

Jellynote analyseert elk nummer en markeert op de tijdbalk de plekken waar de muziek verandert. Die liggen vaak bij de intro, het refrein of de drop. Druk op ← of → om van de ene markering naar de volgende te springen. Tijdens het afspelen landt elke sprong op de beat, zodat de muziek in de maat blijft.

## [Auto-DJ voor Jellyfin en Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mixt de nummers van je Jellyfin- of Plex-playlist in elkaar, als een dj-set. Het stemt het tempo van de twee nummers op elkaar af en start het volgende op de beat, zodat de playlist zonder gaten speelt. Het is in bèta en werkt op macOS, Linux en FreeBSD.

![Jellynote in DJ Deckroom, mixend tussen twee decks](../assets/screenshots/auto-dj.png)

## Meer in de app

De playlists van je server in de zijbalk, dezelfde die je in Jellyfin of Plex ziet.

<details>
<summary>Alle nummers</summary>

Elk nummer in de bibliotheek, met zijn playlists, BPM en duur.

![Jellynote met All Songs: nummers met hun playlists, BPM en duur](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Albumweergave</summary>

Blader door je albums als door platen.

![Jellynote toont albums als platen](../assets/screenshots/albums.png)

</details>

<details>
<summary>Acties voor nummers</summary>

Open de artiest vanuit het menu van een nummer, of voeg het nummer toe aan een playlist.

![Jellynote met het menu van een nummer open: Add to Playlist, Go to Artist en meer](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Installatie

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Installeren met Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Pak het archief uit en sleep Jellynote.app naar Apps.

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

## Jellyfin, Plex of een map

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Serveradres → gebruikersnaam en wachtwoord → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Geef toestemming in de browser → server → profiel
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Werkt het met mijn setup?

<details>
<summary>Heb ik een Jellyfin- of Plex-plug-in nodig?</summary><p>Nee. De app analyseert nummers zonder plug-in.</p>
</details>

<details>
<summary>Kan ik het zonder server gebruiken?</summary><p>Ja. Kies op het inlogscherm <b>Local Folder</b> en daarna de map met je muziek. Zie <a href="https://getjellynote.app/docs/servers/local-folder/">Muziek uit een map afspelen</a>.</p>
</details>

<details>
<summary>Moet ik mijn bibliotheek of playlists opnieuw opbouwen?</summary><p>Nee. Log in op je bestaande Jellyfin- of Plex-server. Je kunt die bibliotheek doorbladeren en wijzigingen aan playlists terug op de server opslaan.</p>
</details>

<details>
<summary>Werkt Jellynote met Jellyfin 12?</summary><p>Ja. Jellynote werkt met Jellyfin 10.x en 12.x. Zie <a href="https://getjellynote.app/docs/servers/jellyfin/">Verbinden met Jellyfin</a>.</p>
</details>

<details>
<summary>Is er een versie voor Windows, iPhone of Android?</summary><p>Nog niet. Jellynote is een desktop-app voor macOS (Apple silicon), Linux en FreeBSD.</p>
</details>

<details>
<summary>Verandert het mijn muziekbestanden of tags?</summary><p>Nee. Analyseresultaten staan in een kleine database op je computer, ongeveer 1,5&nbsp;KB per nummer. Jellynote schrijft alleen naar je server om wijzigingen aan playlists, favorieten en afgespeelde nummers op te slaan.</p>
</details>

<details>
<summary>Is het open source? Is het veilig?</summary><p>Jellynote is gratis maar closed source. Er is geen account en er zijn geen advertenties. De Mac-app is door Apple ondertekend en genotariseerd.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Feedback](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
