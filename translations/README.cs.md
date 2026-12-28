<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Bezplatný hudební přehrávač pro Jellyfin, Plex nebo složku v počítači, pro macOS, Linux a FreeBSD. Označí části skladby na časové ose, takže můžeš skočit rovnou na refrén nebo drop.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Instalace</a> · <a href="https://getjellynote.app/docs/">Dokumentace</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote s playlistem Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · **Čeština** · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Skoč na refrén, do rytmu

Jellynote analyzuje každou skladbu a na časové ose označí místa, kde se hudba mění. Často bývají u intra, refrénu nebo dropu. Stiskni ← nebo → a skoč z jedné značky na další. Během přehrávání každý skok dopadne na dobu, takže hudba drží rytmus.

## [Auto DJ pro Jellyfin a Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mixuje písně z tvého playlistu Jellyfin nebo Plex jednu do druhé jako DJ set. Srovná tempo obou skladeb a další spustí do rytmu, takže playlist hraje bez mezer. Je v betě a běží na macOS, Linuxu a FreeBSD.

![Jellynote v DJ Deckroom mixuje mezi dvěma decky](../assets/screenshots/auto-dj.png)

## Další v aplikaci

Playlisty tvého serveru v postranním panelu, stejné jako v Jellyfin nebo Plex.

<details>
<summary>Všechny skladby</summary>

Každá skladba v knihovně s playlisty, BPM a délkou.

![Jellynote v All Songs: skladby s playlisty, BPM a délkou](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Zobrazení alb</summary>

Procházej svá alba jako desky.

![Jellynote zobrazuje alba jako desky](../assets/screenshots/albums.png)

</details>

<details>
<summary>Akce se skladbou</summary>

Otevři interpreta z nabídky skladby nebo skladbu přidej do playlistu.

![Jellynote s otevřenou nabídkou skladby: Add to Playlist, Go to Artist a další](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Instalace

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Instalovat přes Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Rozbalte archiv a přetáhněte Jellynote.app do složky Aplikace.

Aktualizace · Jellynote → Check for Updates…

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

## Jellyfin, Plex nebo složka

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Adresa serveru → uživatelské jméno a heslo → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Potvrďte v prohlížeči → server → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Bude to fungovat u mě?

<details>
<summary>Potřebuju plugin pro Jellyfin nebo Plex?</summary><p>Ne. Aplikace analyzuje skladby bez pluginu.</p>
</details>

<details>
<summary>Můžu ho používat bez serveru?</summary><p>Ano. Na přihlašovací obrazovce zvol <b>Local Folder</b> a pak složku se svou hudbou. Viz <a href="https://getjellynote.app/docs/servers/local-folder/">Přehrávání hudby ze složky</a>.</p>
</details>

<details>
<summary>Musím znovu vytvořit knihovnu nebo playlisty?</summary><p>Ne. Přihlas se ke svému stávajícímu serveru Jellyfin nebo Plex. Můžeš procházet jeho knihovnu a změny playlistů ukládat zpět na server.</p>
</details>

<details>
<summary>Funguje Jellynote s Jellyfin 12?</summary><p>Ano. Jellynote funguje s Jellyfin 10.x a 12.x. Viz <a href="https://getjellynote.app/docs/servers/jellyfin/">Připojení k Jellyfin</a>.</p>
</details>

<details>
<summary>Existuje verze pro Windows, iPhone nebo Android?</summary><p>Zatím ne. Jellynote je desktopová aplikace pro macOS (Apple silicon), Linux a FreeBSD.</p>
</details>

<details>
<summary>Mění moje hudební soubory nebo tagy?</summary><p>Ne. Výsledky analýzy se ukládají do malé databáze na tvém počítači, asi 1,5&nbsp;kB na skladbu. Jellynote zapisuje na server jen změny playlistů, oblíbené a to, které skladby jsi přehrál.</p>
</details>

<details>
<summary>Je to open source? Je to bezpečné?</summary><p>Jellynote je zdarma, ale s uzavřeným kódem. Žádný účet, žádné reklamy. Aplikace pro Mac je podepsaná a notarizovaná společností Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Zpětná vazba](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
