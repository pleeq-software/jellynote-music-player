<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Darmowy odtwarzacz muzyki do Jellyfin, Plex lub folderu na komputerze, na macOS, Linuksa i FreeBSD. Zaznacza części utworu na pasku postępu, więc możesz od razu przeskoczyć do refrenu albo dropu.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Instalacja</a> · <a href="https://getjellynote.app/docs/">Dokumentacja</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote z playlistą Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · **Polski** · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Skok do refrenu, w rytm

Jellynote analizuje każdy utwór i zaznacza na pasku postępu miejsca, w których muzyka się zmienia. Często wypadają w pobliżu intro, refrenu albo dropu. Naciśnij ← lub →, aby przeskoczyć do następnego znacznika. Podczas odtwarzania każdy skok trafia w beat, więc muzyka nie gubi rytmu.

## [Auto DJ dla Jellyfin i Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom miksuje utwory z twojej playlisty Jellyfin lub Plex jeden w drugi, jak set DJ-a. Zgrywa tempo obu utworów i startuje następny w beat, więc playlista gra bez przerw. Jest w fazie beta i działa na macOS, Linuksie i FreeBSD.

![Jellynote w DJ Deckroom, miksujący między dwoma deckami](../assets/screenshots/auto-dj.png)

## Więcej w aplikacji

Playlisty twojego serwera na pasku bocznym, te same, które widzisz w Jellyfin lub Plex.

<details>
<summary>Wszystkie utwory</summary>

Każdy utwór w bibliotece, z jego playlistami, BPM i długością.

![Jellynote z widokiem All Songs: utwory z playlistami, BPM i długością](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Widok albumów</summary>

Przeglądaj albumy jak płyty.

![Jellynote pokazujący albumy jako płyty winylowe](../assets/screenshots/albums.png)

</details>

<details>
<summary>Akcje utworu</summary>

Otwórz wykonawcę z menu utworu albo dodaj utwór do playlisty.

![Jellynote z otwartym menu utworu: Add to Playlist, Go to Artist i inne](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Instalacja

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Zainstaluj przez Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Rozpakuj archiwum i przeciągnij Jellynote.app do folderu Aplikacje.

Aktualizacje · Jellynote → Check for Updates…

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

## Jellyfin, Plex albo folder

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Adres serwera → nazwa użytkownika i hasło → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Zatwierdź w przeglądarce → serwer → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Czy to zadziała u mnie?

<details>
<summary>Czy potrzebuję wtyczki Jellyfin lub Plex?</summary><p>Nie. Aplikacja analizuje utwory bez wtyczki.</p>
</details>

<details>
<summary>Czy mogę używać go bez serwera?</summary><p>Tak. Na ekranie logowania wybierz <b>Local Folder</b>, a potem folder ze swoją muzyką. Zobacz <a href="https://getjellynote.app/docs/servers/local-folder/">Odtwarzanie muzyki z folderu</a>.</p>
</details>

<details>
<summary>Czy muszę od nowa budować bibliotekę lub playlisty?</summary><p>Nie. Zaloguj się do swojego obecnego serwera Jellyfin lub Plex. Możesz przeglądać tę bibliotekę i zapisywać zmiany w playlistach z powrotem na serwerze.</p>
</details>

<details>
<summary>Czy Jellynote działa z Jellyfin 12?</summary><p>Tak. Jellynote działa z Jellyfin 10.x i 12.x. Zobacz <a href="https://getjellynote.app/docs/servers/jellyfin/">Połączenie z Jellyfin</a>.</p>
</details>

<details>
<summary>Czy jest wersja na Windows, iPhone’a lub Androida?</summary><p>Jeszcze nie. Jellynote to aplikacja desktopowa na macOS (Apple silicon), Linuksa i FreeBSD.</p>
</details>

<details>
<summary>Czy zmienia moje pliki muzyczne lub tagi?</summary><p>Nie. Wyniki analizy są zapisywane w małej bazie danych na twoim komputerze, około 1,5&nbsp;KB na utwór. Jellynote zapisuje coś na serwerze tylko po to, by zachować zmiany w playlistach, ulubione i listę odtworzonych utworów.</p>
</details>

<details>
<summary>Czy to open source? Czy jest bezpieczne?</summary><p>Jellynote jest darmowy, ale ma zamknięty kod. Nie wymaga konta i nie ma reklam. Aplikacja na Maca jest podpisana i notaryzowana przez Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Opinie](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
