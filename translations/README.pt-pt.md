<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Leitor de música gratuito para Jellyfin, Plex ou uma pasta do seu computador, no macOS, Linux e FreeBSD. Marca as secções de cada música na barra de progresso para saltar diretamente para o refrão ou o drop.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Instalação</a> · <a href="https://getjellynote.app/docs/">Documentação</a> · <a href="https://getjellynote.app/blog/">Blogue</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote com a lista de reprodução Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · **Português (Portugal)** · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Salte para o refrão, no tempo certo

O Jellynote analisa cada faixa e marca na barra de progresso os pontos onde a música muda. Costumam ficar perto da introdução, do refrão ou do drop. Prima ← ou → para saltar de uma marca para a seguinte. Durante a reprodução, cada salto cai no tempo, por isso a música mantém o ritmo.

## [Auto DJ para Jellyfin e Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

O DJ Deckroom mistura as músicas da sua lista de reprodução do Jellyfin ou do Plex umas nas outras, como um set de DJ. Iguala o andamento das duas faixas e começa a seguinte no tempo, para que a lista toque sem pausas. Está em beta e funciona no macOS, Linux e FreeBSD.

![Jellynote no DJ Deckroom, a misturar entre dois decks](../assets/screenshots/auto-dj.png)

## Mais na app

As listas de reprodução do seu servidor na barra lateral, as mesmas que vê no Jellyfin ou no Plex.

<details>
<summary>Todas as músicas</summary>

Todas as faixas da biblioteca, com as suas listas, BPM e duração.

![Jellynote em All Songs: faixas com as suas listas, BPM e duração](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Vista de álbuns</summary>

Percorra os seus álbuns como discos.

![Jellynote a mostrar álbuns como discos](../assets/screenshots/albums.png)

</details>

<details>
<summary>Ações da faixa</summary>

Abra o artista a partir do menu de uma faixa ou adicione a faixa a uma lista de reprodução.

![Jellynote com o menu de uma faixa aberto: Add to Playlist, Go to Artist e mais](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Instalação

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Instalar com Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Descomprima o ficheiro e arraste Jellynote.app para Aplicações.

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

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Endereço do servidor → utilizador e palavra-passe → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Autorize no navegador → servidor → perfil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Vai funcionar na minha configuração?

<details>
<summary>Preciso de um plugin do Jellyfin ou do Plex?</summary><p>Não. A app analisa as faixas sem plugin.</p>
</details>

<details>
<summary>Posso usá-lo sem servidor?</summary><p>Sim. No ecrã de início de sessão, escolha <b>Local Folder</b> e depois a pasta com a sua música. Veja <a href="https://getjellynote.app/docs/servers/local-folder/">Ouvir música de uma pasta</a>.</p>
</details>

<details>
<summary>Vou ter de refazer a biblioteca ou as listas de reprodução?</summary><p>Não. Inicie sessão no seu servidor Jellyfin ou Plex atual. Pode percorrer essa biblioteca e guardar as alterações às listas de volta no servidor.</p>
</details>

<details>
<summary>O Jellynote funciona com o Jellyfin 12?</summary><p>Sim. O Jellynote funciona com o Jellyfin 10.x e 12.x. Veja <a href="https://getjellynote.app/docs/servers/jellyfin/">Ligar ao Jellyfin</a>.</p>
</details>

<details>
<summary>Existe versão para Windows, iPhone ou Android?</summary><p>Ainda não. O Jellynote é uma app de computador para macOS (Apple silicon), Linux e FreeBSD.</p>
</details>

<details>
<summary>Altera os meus ficheiros de música ou etiquetas?</summary><p>Não. Os resultados da análise ficam guardados numa pequena base de dados no seu computador, cerca de 1,5&nbsp;KB por faixa. O Jellynote só escreve no seu servidor para guardar alterações às listas, favoritos e as faixas que reproduziu.</p>
</details>

<details>
<summary>É open source? É seguro?</summary><p>O Jellynote é gratuito, mas de código fechado. Não tem conta nem anúncios. A app para Mac é assinada e notarizada pela Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Comentários](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
