<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Gratis musikspelare för Jellyfin, Plex eller en mapp på din dator, för macOS, Linux och FreeBSD. Den markerar låtens delar på tidslinjen så att du kan hoppa direkt till refrängen eller droppet.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Installation</a> · <a href="https://getjellynote.app/docs/">Dokumentation</a> · <a href="https://getjellynote.app/blog/">Blogg</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote med Beatport-spellistan](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · **Svenska** · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Hoppa till refrängen, på takten

Jellynote analyserar varje spår och markerar på tidslinjen ställena där musiken ändras. De ligger ofta nära introt, refrängen eller droppet. Tryck på ← eller → för att hoppa från en markering till nästa. Under uppspelning landar varje hopp på takten, så musiken håller rytmen.

## [Auto-DJ för Jellyfin och Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mixar låtarna i din Jellyfin- eller Plex-spellista in i varandra, som ett DJ-set. Den matchar tempot på de två spåren och startar nästa på takten, så spellistan spelas utan avbrott. Den är i beta och körs på macOS, Linux och FreeBSD.

![Jellynote i DJ Deckroom, mixar mellan två decks](../assets/screenshots/auto-dj.png)

## Mer i appen

Serverns spellistor i sidofältet, samma som du ser i Jellyfin eller Plex.

<details>
<summary>Alla låtar</summary>

Varje spår i biblioteket, med spellistor, BPM och längd.

![Jellynote med All Songs: spår med spellistor, BPM och längd](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Albumvy</summary>

Bläddra bland dina album som bland skivor.

![Jellynote visar album som skivor](../assets/screenshots/albums.png)

</details>

<details>
<summary>Spåråtgärder</summary>

Öppna artisten från ett spårs meny, eller lägg till spåret i en spellista.

![Jellynote med ett spårs meny öppen: Add to Playlist, Go to Artist och mer](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Installation

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Installera med Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Packa upp arkivet och dra Jellynote.app till Program.

Uppdateringar · Jellynote → Check for Updates…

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

## Jellyfin, Plex eller en mapp

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Serveradress → användarnamn och lösenord → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Godkänn i webbläsaren → server → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Fungerar det med min setup?

<details>
<summary>Behöver jag ett Jellyfin- eller Plex-plugin?</summary><p>Nej. Appen analyserar spår utan plugin.</p>
</details>

<details>
<summary>Kan jag använda det utan server?</summary><p>Ja. Välj <b>Local Folder</b> på inloggningsskärmen och sedan mappen med din musik. Se <a href="https://getjellynote.app/docs/servers/local-folder/">Spela musik från en mapp</a>.</p>
</details>

<details>
<summary>Måste jag bygga om mitt bibliotek eller mina spellistor?</summary><p>Nej. Logga in på din befintliga Jellyfin- eller Plex-server. Du kan bläddra i biblioteket och spara ändringar i spellistor tillbaka till servern.</p>
</details>

<details>
<summary>Fungerar Jellynote med Jellyfin 12?</summary><p>Ja. Jellynote fungerar med Jellyfin 10.x och 12.x. Se <a href="https://getjellynote.app/docs/servers/jellyfin/">Anslut till Jellyfin</a>.</p>
</details>

<details>
<summary>Finns det en version för Windows, iPhone eller Android?</summary><p>Inte än. Jellynote är en skrivbordsapp för macOS (Apple silicon), Linux och FreeBSD.</p>
</details>

<details>
<summary>Ändrar den mina musikfiler eller taggar?</summary><p>Nej. Analysresultaten sparas i en liten databas på din dator, cirka 1,5&nbsp;kB per spår. Jellynote skriver till din server bara för att spara ändringar i spellistor, favoriter och vilka spår du har spelat.</p>
</details>

<details>
<summary>Är det öppen källkod? Är det säkert?</summary><p>Jellynote är gratis men har sluten källkod. Inget konto och ingen reklam. Mac-appen är signerad och notariserad av Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Synpunkter](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
