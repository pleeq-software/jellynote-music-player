<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Kostenloser Musikplayer für Jellyfin, Plex oder einen Ordner auf deinem Computer, für macOS, Linux und FreeBSD. Er markiert die Abschnitte eines Songs auf der Zeitleiste, damit du direkt zum Refrain oder zum Drop springen kannst.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Installation</a> · <a href="https://getjellynote.app/docs/">Dokumentation</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote mit der Beatport-Playlist](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · **Deutsch** · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Zum Refrain springen, im Takt

Jellynote analysiert jeden Track und markiert auf der Zeitleiste die Stellen, an denen sich die Musik verändert. Oft liegen sie beim Intro, beim Refrain oder beim Drop. Mit ← oder → springst du von einer Markierung zur nächsten. Während ein Track läuft, landet jeder Sprung auf dem Beat, sodass die Musik im Takt bleibt.

## [Auto-DJ für Jellyfin und Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mixt die Songs deiner Jellyfin- oder Plex-Playlist ineinander, wie ein DJ-Set. Es gleicht die Tempi der beiden Tracks an und startet den nächsten auf dem Beat, sodass die Playlist ohne Lücken läuft. Es ist in der Beta und läuft auf macOS, Linux und FreeBSD.

![Jellynote im DJ Deckroom beim Mixen zwischen zwei Decks](../assets/screenshots/auto-dj.png)

## Mehr in der App

Die Playlists deines Servers in der Seitenleiste, dieselben, die du in Jellyfin oder Plex siehst.

<details>
<summary>Alle Songs</summary>

Jeder Titel der Bibliothek, mit seinen Playlists, BPM und Länge.

![Jellynote mit All Songs: Titel mit ihren Playlists, BPM und Länge](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Albenansicht</summary>

Stöbere in deinen Alben wie in Schallplatten.

![Jellynote zeigt Alben als Schallplatten](../assets/screenshots/albums.png)

</details>

<details>
<summary>Titelaktionen</summary>

Öffne den Künstler über das Menü eines Titels oder füge den Titel zu einer Playlist hinzu.

![Jellynote mit geöffnetem Titelmenü: Add to Playlist, Go to Artist und mehr](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Installation

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Mit Homebrew installieren**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Entpacke das Archiv und ziehe Jellynote.app in den Ordner Programme.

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

## Jellyfin, Plex oder ein Ordner

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Serveradresse → Benutzername und Passwort → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Im Browser bestätigen → Server → Profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Funktioniert es mit meinem Setup?

<details>
<summary>Brauche ich ein Jellyfin- oder Plex-Plugin?</summary><p>Nein. Die App kann Tracks ohne Plugin analysieren.</p>
</details>

<details>
<summary>Geht es auch ohne Server?</summary><p>Ja. Wähle auf dem Anmeldebildschirm <b>Local Folder</b> und dann den Ordner mit deiner Musik. Siehe <a href="https://getjellynote.app/docs/servers/local-folder/">Musik aus einem Ordner abspielen</a>.</p>
</details>

<details>
<summary>Muss ich meine Bibliothek oder Playlists neu aufbauen?</summary><p>Nein. Melde dich an deinem bestehenden Jellyfin- oder Plex-Server an. Du kannst diese Bibliothek durchsuchen und Änderungen an Playlists zurück auf den Server speichern.</p>
</details>

<details>
<summary>Funktioniert Jellynote mit Jellyfin 12?</summary><p>Ja. Jellynote funktioniert mit Jellyfin 10.x und 12.x. Siehe <a href="https://getjellynote.app/docs/servers/jellyfin/">Mit Jellyfin verbinden</a>.</p>
</details>

<details>
<summary>Gibt es eine Version für Windows, iPhone oder Android?</summary><p>Noch nicht. Jellynote ist eine Desktop-App für macOS (Apple Silicon), Linux und FreeBSD.</p>
</details>

<details>
<summary>Ändert es meine Musikdateien oder Tags?</summary><p>Nein. Die Analyseergebnisse liegen in einer kleinen Datenbank auf deinem Computer, etwa 1,5&nbsp;KB pro Track. Jellynote schreibt nur auf deinen Server, um Änderungen an Playlists, Favoriten und gespielte Titel zu speichern.</p>
</details>

<details>
<summary>Ist es Open Source? Ist es sicher?</summary><p>Jellynote ist kostenlos, aber Closed Source. Es gibt kein Konto und keine Werbung. Die Mac-App ist von Apple signiert und notarisiert.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Feedback](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
