<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Player de música gratuito para Jellyfin, Plex ou uma pasta do seu computador, no macOS, Linux e FreeBSD. Ele marca as seções de cada música na barra de progresso para você pular direto para o refrão ou o drop.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Instalação</a> · <a href="https://getjellynote.app/docs/">Documentação</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote mostrando a playlist Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · **Português (Brasil)** · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Pule para o refrão, no beat

O Jellynote analisa cada faixa e marca na barra de progresso os pontos onde a música muda. Eles costumam ficar perto da introdução, do refrão ou do drop. Pressione ← ou → para pular de uma marca para a próxima. Enquanto uma faixa toca, cada pulo cai no beat, então a música continua no ritmo.

## [Auto DJ para Jellyfin e Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

O DJ Deckroom mixa as músicas da sua playlist do Jellyfin ou do Plex uma na outra, como um set de DJ. Ele iguala o tempo das duas faixas e começa a próxima no beat, para a playlist tocar sem pausas. Está em beta e roda no macOS, Linux e FreeBSD.

![Jellynote no DJ Deckroom, mixando entre dois decks](../assets/screenshots/auto-dj.png)

## Mais no app

As playlists do seu servidor na barra lateral, as mesmas que você vê no Jellyfin ou no Plex.

<details>
<summary>Todas as músicas</summary>

Todas as faixas da biblioteca, com suas playlists, BPM e duração.

![Jellynote mostrando All Songs: faixas com suas playlists, BPM e duração](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Visão de álbuns</summary>

Navegue pelos seus álbuns como discos.

![Jellynote mostrando álbuns como discos](../assets/screenshots/albums.png)

</details>

<details>
<summary>Ações da faixa</summary>

Abra o artista pelo menu de uma faixa ou adicione a faixa a uma playlist.

![Jellynote com o menu de uma faixa aberto: Add to Playlist, Go to Artist e mais](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Instalação

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Instalar com Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Descompacte o arquivo e arraste Jellynote.app para Aplicativos.

Atualizações · Jellynote → Check for Updates…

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

## Jellyfin, Plex ou uma pasta

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Endereço do servidor → usuário e senha → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Autorize no navegador → servidor → perfil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Vai funcionar no meu setup?

<details>
<summary>Preciso de um plugin do Jellyfin ou do Plex?</summary><p>Não. O app consegue analisar faixas sem plugin.</p>
</details>

<details>
<summary>Posso usar sem servidor?</summary><p>Sim. Na tela de login, escolha <b>Local Folder</b> e depois a pasta com suas músicas. Veja <a href="https://getjellynote.app/docs/servers/local-folder/">Tocar músicas de uma pasta</a>.</p>
</details>

<details>
<summary>Vou ter que refazer minha biblioteca ou playlists?</summary><p>Não. Entre no seu servidor Jellyfin ou Plex atual. Você pode navegar por essa biblioteca e salvar as alterações de playlists de volta no servidor.</p>
</details>

<details>
<summary>O Jellynote funciona com o Jellyfin 12?</summary><p>Sim. O Jellynote funciona com o Jellyfin 10.x e 12.x. Veja <a href="https://getjellynote.app/docs/servers/jellyfin/">Conectar ao Jellyfin</a>.</p>
</details>

<details>
<summary>Existe versão para Windows, iPhone ou Android?</summary><p>Ainda não. O Jellynote é um app de desktop para macOS (Apple silicon), Linux e FreeBSD.</p>
</details>

<details>
<summary>Ele altera meus arquivos de música ou tags?</summary><p>Não. Os resultados da análise ficam em um pequeno banco de dados no seu computador, cerca de 1,5&nbsp;KB por faixa. O Jellynote só grava no seu servidor para salvar alterações de playlists, favoritos e quais faixas você tocou.</p>
</details>

<details>
<summary>É open source? É seguro?</summary><p>O Jellynote é gratuito, mas de código fechado. Não tem conta nem anúncios. O app para Mac é assinado e notarizado pela Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Comentários](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
