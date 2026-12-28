<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Lettore musicale gratuito per Jellyfin, Plex o una cartella del tuo computer, per macOS, Linux e FreeBSD. Segna le sezioni dei brani sulla barra di avanzamento, così puoi saltare al ritornello o al drop.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Installazione</a> · <a href="https://getjellynote.app/docs/">Documentazione</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote con la playlist Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · **Italiano** · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Salta al ritornello, a tempo

Jellynote analizza ogni brano e segna sulla barra di avanzamento i punti in cui la musica cambia. Spesso sono vicino all’intro, al ritornello o al drop. Premi ← o → per passare da un segno al successivo. Durante la riproduzione ogni salto cade sul beat, così la musica resta a tempo.

## [Auto DJ per Jellyfin e Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mixa i brani della tua playlist Jellyfin o Plex uno nell’altro, come un DJ set. Allinea il tempo dei due brani e fa partire il successivo sul beat, così la playlist suona senza pause. È in beta e funziona su macOS, Linux e FreeBSD.

![Jellynote in DJ Deckroom mentre mixa tra due deck](../assets/screenshots/auto-dj.png)

## Altro nell’app

Le playlist del tuo server nella barra laterale, le stesse che vedi in Jellyfin o Plex.

<details>
<summary>Tutti i brani</summary>

Ogni brano della libreria, con le sue playlist, BPM e durata.

![Jellynote con All Songs: brani con le loro playlist, BPM e durata](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Vista album</summary>

Sfoglia i tuoi album come dischi.

![Jellynote mostra gli album come dischi](../assets/screenshots/albums.png)

</details>

<details>
<summary>Azioni sui brani</summary>

Apri l’artista dal menu di un brano o aggiungi il brano a una playlist.

![Jellynote con il menu di un brano aperto: Add to Playlist, Go to Artist e altro](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Installazione

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Installa con Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Estrai l’archivio e trascina Jellynote.app in Applicazioni.

Aggiornamenti · Jellynote → Check for Updates…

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

## Jellyfin, Plex o una cartella

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Indirizzo del server → nome utente e password → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Autorizza nel browser → server → profilo
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Funzionerà con il mio setup?

<details>
<summary>Serve un plugin per Jellyfin o Plex?</summary><p>No. L’app analizza i brani senza plugin.</p>
</details>

<details>
<summary>Posso usarlo senza server?</summary><p>Sì. Nella schermata di accesso scegli <b>Local Folder</b>, poi la cartella con la tua musica. Vedi <a href="https://getjellynote.app/docs/servers/local-folder/">Riprodurre la musica da una cartella</a>.</p>
</details>

<details>
<summary>Dovrò ricostruire la libreria o le playlist?</summary><p>No. Accedi al tuo server Jellyfin o Plex esistente. Puoi sfogliare quella libreria e salvare sul server le modifiche alle playlist.</p>
</details>

<details>
<summary>Jellynote funziona con Jellyfin 12?</summary><p>Sì. Jellynote funziona con Jellyfin 10.x e 12.x. Vedi <a href="https://getjellynote.app/docs/servers/jellyfin/">Connettersi a Jellyfin</a>.</p>
</details>

<details>
<summary>Esiste una versione per Windows, iPhone o Android?</summary><p>Non ancora. Jellynote è un’app desktop per macOS (Apple silicon), Linux e FreeBSD.</p>
</details>

<details>
<summary>Modifica i miei file musicali o i tag?</summary><p>No. I risultati dell’analisi sono salvati in un piccolo database sul tuo computer, circa 1,5&nbsp;KB per brano. Jellynote scrive sul tuo server solo per salvare le modifiche alle playlist, i preferiti e i brani ascoltati.</p>
</details>

<details>
<summary>È open source? È sicuro?</summary><p>Jellynote è gratuito ma closed source. Non ha account né pubblicità. L’app per Mac è firmata e autenticata da Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Commenti](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
