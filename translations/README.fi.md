<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Ilmainen musiikkisoitin Jellyfinille, Plexille tai tietokoneesi kansiolle, macOS:lle, Linuxille ja FreeBSD:lle. Se merkitsee kappaleen osat aikajanalle, joten voit hypätä suoraan kertosäkeeseen tai droppiin.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Asennus</a> · <a href="https://getjellynote.app/docs/">Ohjeet</a> · <a href="https://getjellynote.app/blog/">Blogi</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote ja Beatport-soittolista](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · **Suomi** · [Norsk bokmål](../translations/README.nb.md)

## Hyppää kertosäkeeseen, iskulla

Jellynote analysoi jokaisen kappaleen ja merkitsee aikajanalle kohdat, joissa musiikki muuttuu. Ne ovat usein intron, kertosäkeen tai dropin lähellä. Paina ← tai → hypätäksesi merkistä seuraavaan. Toiston aikana jokainen hyppy osuu iskuun, joten musiikki pysyy rytmissä.

## [Auto-DJ Jellyfinille ja Plexille](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom miksaa Jellyfin- tai Plex-soittolistasi kappaleet toisiinsa kuin DJ-setti. Se sovittaa kahden kappaleen tempon ja aloittaa seuraavan iskulla, joten soittolista soi ilman taukoja. Se on beta-vaiheessa ja toimii macOS:ssä, Linuxissa ja FreeBSD:ssä.

![Jellynote DJ Deckroomissa miksaamassa kahden dekin välillä](../assets/screenshots/auto-dj.png)

## Lisää sovelluksessa

Palvelimesi soittolistat sivupalkissa, samat kuin Jellyfinissä tai Plexissä.

<details>
<summary>Kaikki kappaleet</summary>

Kirjaston jokainen kappale soittolistoineen, BPM:ineen ja kestoineen.

![Jellynote ja All Songs: kappaleet soittolistoineen, BPM ja kesto](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Albuminäkymä</summary>

Selaa albumeitasi kuin levyjä.

![Jellynote näyttää albumit levyinä](../assets/screenshots/albums.png)

</details>

<details>
<summary>Kappaletoiminnot</summary>

Avaa artisti kappaleen valikosta tai lisää kappale soittolistalle.

![Jellynote, jossa kappaleen valikko auki: Add to Playlist, Go to Artist ja muuta](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Asennus

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Asenna Homebrew’lla**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Pura paketti ja vedä Jellynote.app Ohjelmat-kansioon.

Päivitykset · Jellynote → Check for Updates…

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

## Jellyfin, Plex tai kansio

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Palvelimen osoite → käyttäjätunnus ja salasana → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Hyväksy selaimessa → palvelin → profiili
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Toimiiko se minulla?

<details>
<summary>Tarvitsenko Jellyfin- tai Plex-lisäosan?</summary><p>Et. Sovellus analysoi kappaleet ilman lisäosaa.</p>
</details>

<details>
<summary>Voinko käyttää sitä ilman palvelinta?</summary><p>Kyllä. Valitse kirjautumisnäytössä <b>Local Folder</b> ja sitten kansio, jossa musiikkisi on. Katso <a href="https://getjellynote.app/docs/servers/local-folder/">Soita musiikkia kansiosta</a>.</p>
</details>

<details>
<summary>Pitääkö kirjasto tai soittolistat rakentaa uudelleen?</summary><p>Ei. Kirjaudu nykyiselle Jellyfin- tai Plex-palvelimellesi. Voit selata sen kirjastoa ja tallentaa soittolistojen muutokset takaisin palvelimelle.</p>
</details>

<details>
<summary>Toimiiko Jellynote Jellyfin 12:n kanssa?</summary><p>Kyllä. Jellynote toimii Jellyfin 10.x:n ja 12.x:n kanssa. Katso <a href="https://getjellynote.app/docs/servers/jellyfin/">Yhdistä Jellyfiniin</a>.</p>
</details>

<details>
<summary>Onko versiota Windowsille, iPhonelle tai Androidille?</summary><p>Ei vielä. Jellynote on työpöytäsovellus macOS:lle (Apple silicon), Linuxille ja FreeBSD:lle.</p>
</details>

<details>
<summary>Muuttaako se musiikkitiedostojani tai tagejani?</summary><p>Ei. Analyysin tulokset tallennetaan pieneen tietokantaan tietokoneellesi, noin 1,5&nbsp;kt kappaletta kohden. Jellynote kirjoittaa palvelimellesi vain tallentaakseen soittolistojen muutokset, suosikit ja soittamasi kappaleet.</p>
</details>

<details>
<summary>Onko se avointa lähdekoodia? Onko se turvallinen?</summary><p>Jellynote on ilmainen mutta suljettua lähdekoodia. Ei tiliä eikä mainoksia. Mac-sovellus on Applen allekirjoittama ja notarisoima.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Palaute](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
