<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Ingyenes zenelejátszó Jellyfinhez, Plexhez vagy a számítógéped egy mappájához, macOS-re, Linuxra és FreeBSD-re. Megjelöli a dalok részeit a lejátszási sávon, így egyből a refrénhez vagy a drophoz ugorhatsz.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Telepítés</a> · <a href="https://getjellynote.app/docs/">Dokumentáció</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![A Jellynote a Beatport lejátszási listával](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · **Magyar** · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Ugrás a refrénhez, ütemre

A Jellynote minden számot elemez, és megjelöli a lejátszási sávon azokat a helyeket, ahol a zene megváltozik. Ezek gyakran az intro, a refrén vagy a drop közelében vannak. A ← vagy → gombbal ugorhatsz egyik jelöléstől a következőig. Lejátszás közben minden ugrás ütemre érkezik, így a zene nem esik ki a ritmusból.

## [Auto DJ Jellyfinhez és Plexhez](https://getjellynote.app/docs/introduction/dj-deckroom/)

A DJ Deckroom egymásba keveri a Jellyfin- vagy Plex-lejátszási listád dalait, mint egy DJ-szett. Összehangolja a két szám tempóját, és ütemre indítja a következőt, így a lista szünetek nélkül szól. Béta állapotú, és macOS-en, Linuxon és FreeBSD-n fut.

![A Jellynote a DJ Deckroomban, két deck között keverve](../assets/screenshots/auto-dj.png)

## Még több az alkalmazásban

A szervered lejátszási listái az oldalsávban, ugyanazok, mint a Jellyfinben vagy a Plexben.

<details>
<summary>Összes dal</summary>

A könyvtár összes száma, a lejátszási listáival, BPM-mel és hosszal.

![A Jellynote az All Songs nézetben: számok a lejátszási listáikkal, BPM-mel és hosszal](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Albumnézet</summary>

Böngészd az albumaidat lemezekként.

![A Jellynote az albumokat bakelitlemezként mutatja](../assets/screenshots/albums.png)

</details>

<details>
<summary>Műveletek számokkal</summary>

Nyisd meg az előadót egy szám menüjéből, vagy add hozzá a számot egy lejátszási listához.

![A Jellynote egy szám nyitott menüjével: Add to Playlist, Go to Artist és más](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Telepítés

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Telepítés Homebrew-val**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Csomagold ki az archívumot, majd húzd a Jellynote.app fájlt az Alkalmazások mappába.

Frissítések · Jellynote → Check for Updates…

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

## Jellyfin, Plex vagy egy mappa

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Szerver címe → felhasználónév és jelszó → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Engedélyezés a böngészőben → szerver → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Működni fog nálam?

<details>
<summary>Kell Jellyfin- vagy Plex-plugin?</summary><p>Nem. Az alkalmazás plugin nélkül is elemzi a számokat.</p>
</details>

<details>
<summary>Használhatom szerver nélkül?</summary><p>Igen. A bejelentkezési képernyőn válaszd a <b>Local Folder</b> lehetőséget, majd a zenéidet tartalmazó mappát. Lásd: <a href="https://getjellynote.app/docs/servers/local-folder/">Zenelejátszás mappából</a>.</p>
</details>

<details>
<summary>Újra kell építenem a könyvtáramat vagy a lejátszási listáimat?</summary><p>Nem. Jelentkezz be a meglévő Jellyfin- vagy Plex-szerveredre. Böngészheted a könyvtárat, és a lejátszási listák módosításait visszamentheted a szerverre.</p>
</details>

<details>
<summary>Működik a Jellynote a Jellyfin 12-vel?</summary><p>Igen. A Jellynote a Jellyfin 10.x és 12.x verzióival működik. Lásd: <a href="https://getjellynote.app/docs/servers/jellyfin/">Csatlakozás a Jellyfinhez</a>.</p>
</details>

<details>
<summary>Van Windows-, iPhone- vagy Android-verzió?</summary><p>Még nincs. A Jellynote asztali alkalmazás macOS-re (Apple silicon), Linuxra és FreeBSD-re.</p>
</details>

<details>
<summary>Módosítja a zenefájljaimat vagy a címkéket?</summary><p>Nem. Az elemzés eredményei egy kis adatbázisban vannak a számítógépeden, számonként nagyjából 1,5&nbsp;KB. A Jellynote csak azért ír a szerveredre, hogy elmentse a lejátszási listák módosításait, a kedvenceket és azt, hogy mely számokat játszottad le.</p>
</details>

<details>
<summary>Nyílt forráskódú? Biztonságos?</summary><p>A Jellynote ingyenes, de zárt forráskódú. Nincs fiók és nincsenek hirdetések. A Mac-alkalmazást az Apple aláírta és hitelesítette.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Visszajelzés](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
