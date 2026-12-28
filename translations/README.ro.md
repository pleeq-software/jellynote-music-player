<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Player de muzică gratuit pentru Jellyfin, Plex sau un folder de pe computerul tău, pe macOS, Linux și FreeBSD. Marchează secțiunile pieselor pe bara de progres, ca să sari direct la refren sau la drop.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Instalare</a> · <a href="https://getjellynote.app/docs/">Documentație</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote afișând playlistul Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · **Română** · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Sari la refren, pe beat

Jellynote analizează fiecare piesă și marchează pe bara de progres locurile unde se schimbă muzica. Adesea sunt aproape de intro, de refren sau de drop. Apasă ← sau → ca să sari de la un marcaj la următorul. Cât timp piesa se redă, fiecare salt cade pe beat, așa că muzica rămâne în ritm.

## [Auto DJ pentru Jellyfin și Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mixează piesele din playlistul tău Jellyfin sau Plex una în alta, ca într-un set de DJ. Potrivește tempoul celor două piese și pornește următoarea pe beat, așa că playlistul curge fără pauze. Este în beta și rulează pe macOS, Linux și FreeBSD.

![Jellynote în DJ Deckroom, mixând între două deck-uri](../assets/screenshots/auto-dj.png)

## Mai multe în aplicație

Playlisturile serverului tău în bara laterală, aceleași pe care le vezi în Jellyfin sau Plex.

<details>
<summary>Toate piesele</summary>

Fiecare piesă din bibliotecă, cu playlisturile ei, BPM și durată.

![Jellynote afișând All Songs: piese cu playlisturile lor, BPM și durată](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Vizualizare albume</summary>

Răsfoiește-ți albumele ca pe niște discuri.

![Jellynote afișând albumele ca discuri de vinil](../assets/screenshots/albums.png)

</details>

<details>
<summary>Acțiuni pentru piese</summary>

Deschide artistul din meniul unei piese sau adaugă piesa într-un playlist.

![Jellynote cu meniul unei piese deschis: Add to Playlist, Go to Artist și altele](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Instalare

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Instalează cu Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Dezarhivează și trage Jellynote.app în Aplicații.

Actualizări · Jellynote → Check for Updates…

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

## Jellyfin, Plex sau un folder

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Adresa serverului → utilizator și parolă → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Autorizează în browser → server → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Va merge la mine?

<details>
<summary>Am nevoie de un plugin Jellyfin sau Plex?</summary><p>Nu. Aplicația poate analiza piesele fără plugin.</p>
</details>

<details>
<summary>Îl pot folosi fără server?</summary><p>Da. Pe ecranul de autentificare alege <b>Local Folder</b>, apoi folderul cu muzica ta. Vezi <a href="https://getjellynote.app/docs/servers/local-folder/">Redarea muzicii dintr-un folder</a>.</p>
</details>

<details>
<summary>Va trebui să-mi refac biblioteca sau playlisturile?</summary><p>Nu. Conectează-te la serverul tău Jellyfin sau Plex existent. Poți naviga prin acea bibliotecă și poți salva modificările playlisturilor înapoi pe server.</p>
</details>

<details>
<summary>Jellynote funcționează cu Jellyfin 12?</summary><p>Da. Jellynote funcționează cu Jellyfin 10.x și 12.x. Vezi <a href="https://getjellynote.app/docs/servers/jellyfin/">Conectare la Jellyfin</a>.</p>
</details>

<details>
<summary>Există o versiune pentru Windows, iPhone sau Android?</summary><p>Încă nu. Jellynote este o aplicație desktop pentru macOS (Apple silicon), Linux și FreeBSD.</p>
</details>

<details>
<summary>Îmi modifică fișierele muzicale sau tagurile?</summary><p>Nu. Rezultatele analizei sunt păstrate într-o bază de date mică pe computerul tău, aproximativ 1,5&nbsp;KB per piesă. Jellynote scrie pe serverul tău doar ca să salveze modificările playlisturilor, favoritele și piesele pe care le-ai ascultat.</p>
</details>

<details>
<summary>Este open source? Este sigur?</summary><p>Jellynote este gratuit, dar cu cod închis. Nu are cont și nu are reclame. Aplicația pentru Mac este semnată și notarizată de Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Feedback](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
