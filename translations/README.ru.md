<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Бесплатный музыкальный плеер для Jellyfin, Plex или папки на компьютере, для macOS, Linux и FreeBSD. Он отмечает части песни на полосе прокрутки, чтобы вы сразу переходили к припеву или дропу.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Установка</a> · <a href="https://getjellynote.app/docs/">Документация</a> · <a href="https://getjellynote.app/blog/">Блог</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote с плейлистом Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · **Русский** · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Переход к припеву в долю

Jellynote анализирует каждый трек и отмечает на полосе прокрутки места, где меняется музыка. Обычно они рядом со вступлением, припевом или дропом. Нажимайте ← или →, чтобы переходить от одной отметки к другой. Во время воспроизведения каждый переход попадает в долю, и музыка не сбивается с ритма.

## [Авто-DJ для Jellyfin и Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom сводит песни вашего плейлиста Jellyfin или Plex одну в другую, как диджейский сет. Он выравнивает темп двух треков и запускает следующий в долю, поэтому плейлист играет без пауз. Это бета, работает на macOS, Linux и FreeBSD.

![Jellynote в DJ Deckroom сводит треки на двух деках](../assets/screenshots/auto-dj.png)

## Ещё в приложении

Плейлисты вашего сервера в боковой панели — те же, что вы видите в Jellyfin или Plex.

<details>
<summary>Все песни</summary>

Все треки библиотеки с их плейлистами, BPM и длительностью.

![Jellynote в разделе All Songs: треки с плейлистами, BPM и длительностью](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Альбомы</summary>

Листайте альбомы, как пластинки.

![Jellynote показывает альбомы как пластинки](../assets/screenshots/albums.png)

</details>

<details>
<summary>Действия с треком</summary>

Откройте исполнителя из меню трека или добавьте трек в плейлист.

![Jellynote с открытым меню трека: Add to Playlist, Go to Artist и другое](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Установка

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Установить через Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Распакуйте архив и перенесите Jellynote.app в «Программы».

Обновления · Jellynote → Check for Updates…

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

## Jellyfin, Plex или папка

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Адрес сервера → имя пользователя и пароль → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Подтвердите вход в браузере → сервер → профиль
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Заработает ли у меня?

<details>
<summary>Нужен ли плагин для Jellyfin или Plex?</summary><p>Нет. Приложение анализирует треки без плагина.</p>
</details>

<details>
<summary>Можно ли пользоваться без сервера?</summary><p>Да. На экране входа выберите <b>Local Folder</b>, затем папку с музыкой. Подробнее: <a href="https://getjellynote.app/docs/servers/local-folder/">Музыка из папки</a>.</p>
</details>

<details>
<summary>Придётся заново собирать библиотеку или плейлисты?</summary><p>Нет. Войдите на свой сервер Jellyfin или Plex. Вы увидите ту же библиотеку, а изменения плейлистов сохранятся обратно на сервер.</p>
</details>

<details>
<summary>Работает ли Jellynote с Jellyfin 12?</summary><p>Да. Jellynote работает с Jellyfin 10.x и 12.x. Подробнее: <a href="https://getjellynote.app/docs/servers/jellyfin/">Подключение к Jellyfin</a>.</p>
</details>

<details>
<summary>Есть ли версия для Windows, iPhone или Android?</summary><p>Пока нет. Jellynote — настольное приложение для macOS (Apple silicon), Linux и FreeBSD.</p>
</details>

<details>
<summary>Меняет ли он мои файлы или теги?</summary><p>Нет. Результаты анализа хранятся в небольшой базе на вашем компьютере, около 1,5&nbsp;КБ на трек. На сервер Jellynote пишет только изменения плейлистов, избранное и историю прослушанных треков.</p>
</details>

<details>
<summary>Это open source? Безопасно ли запускать?</summary><p>Jellynote бесплатный, но с закрытым кодом. Без аккаунта и рекламы. Приложение для Mac подписано и нотаризовано Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Обратная связь](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
