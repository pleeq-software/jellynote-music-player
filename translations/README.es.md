<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Reproductor de música gratuito para Jellyfin, Plex o una carpeta de tu equipo, en macOS, Linux y FreeBSD. Marca las secciones de cada canción en la barra de progreso para que saltes al estribillo o al drop.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Instalación</a> · <a href="https://getjellynote.app/docs/">Documentación</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote mostrando la playlist de Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · **Español** · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Salta al estribillo, a tiempo

Jellynote analiza cada pista y marca en la barra de progreso los lugares donde cambia la música. Suelen estar cerca de la intro, el estribillo o el drop. Pulsa ← o → para saltar de una marca a la siguiente. Mientras suena una pista, cada salto cae en el beat, así que la música no pierde el ritmo.

## [Auto DJ para Jellyfin y Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom mezcla las canciones de tu playlist de Jellyfin o Plex una tras otra, como una sesión de DJ. Iguala el tempo de las dos pistas y arranca la siguiente en el beat, así la playlist suena sin cortes. Está en beta y funciona en macOS, Linux y FreeBSD.

![Jellynote en DJ Deckroom, mezclando entre dos platos](../assets/screenshots/auto-dj.png)

## Más en la app

Las playlists de tu servidor en la barra lateral, las mismas que ves en Jellyfin o Plex.

<details>
<summary>Todas las canciones</summary>

Todas las pistas de la biblioteca, con sus playlists, BPM y duración.

![Jellynote mostrando All Songs: pistas con sus playlists, BPM y duración](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Vista de álbumes</summary>

Explora tus álbumes como discos.

![Jellynote mostrando los álbumes como discos](../assets/screenshots/albums.png)

</details>

<details>
<summary>Acciones de pista</summary>

Abre el artista desde el menú de una pista o añade la pista a una playlist.

![Jellynote con el menú de una pista abierto: Add to Playlist, Go to Artist y más](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Instalación

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Instalar con Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Descomprime el archivo y arrastra Jellynote.app a Aplicaciones.

Actualizaciones · Jellynote → Check for Updates…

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

## Jellyfin, Plex o una carpeta

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Dirección del servidor → usuario y contraseña → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Autoriza el acceso en el navegador → servidor → perfil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## ¿Funcionará con mi configuración?

<details>
<summary>¿Necesito un plugin de Jellyfin o Plex?</summary><p>No. La app puede analizar pistas sin plugin.</p>
</details>

<details>
<summary>¿Puedo usarlo sin servidor?</summary><p>Sí. En la pantalla de inicio de sesión, elige <b>Local Folder</b> y luego la carpeta con tu música. Consulta <a href="https://getjellynote.app/docs/servers/local-folder/">Reproducir música de una carpeta</a>.</p>
</details>

<details>
<summary>¿Tendré que rehacer mi biblioteca o mis playlists?</summary><p>No. Inicia sesión en tu servidor Jellyfin o Plex actual. Puedes explorar esa biblioteca y guardar los cambios de las playlists en el servidor.</p>
</details>

<details>
<summary>¿Jellynote funciona con Jellyfin 12?</summary><p>Sí. Jellynote funciona con Jellyfin 10.x y 12.x. Consulta <a href="https://getjellynote.app/docs/servers/jellyfin/">Conectar con Jellyfin</a>.</p>
</details>

<details>
<summary>¿Hay versión para Windows, iPhone o Android?</summary><p>Todavía no. Jellynote es una app de escritorio para macOS (Apple silicon), Linux y FreeBSD.</p>
</details>

<details>
<summary>¿Modifica mis archivos de música o mis etiquetas?</summary><p>No. Los resultados del análisis se guardan en una pequeña base de datos en tu equipo, unos 1,5&nbsp;KB por pista. Jellynote solo escribe en tu servidor para guardar cambios en playlists, favoritos y qué pistas has escuchado.</p>
</details>

<details>
<summary>¿Es de código abierto? ¿Es seguro?</summary><p>Jellynote es gratuito pero de código cerrado. No tiene cuentas ni anuncios. La app para Mac está firmada y notarizada por Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Comentarios](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
