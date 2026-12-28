<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Lecteur de musique gratuit pour Jellyfin, Plex ou un dossier de votre ordinateur, sur macOS, Linux et FreeBSD. Il marque les sections des morceaux sur la barre de lecture pour sauter directement au refrain ou au drop.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Installation</a> · <a href="https://getjellynote.app/docs/">Documentation</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote affichant la playlist Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · **Français** · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Sautez au refrain, sur le temps

Jellynote analyse chaque morceau et marque sur la barre de lecture les endroits où la musique change. Ils tombent souvent près de l’intro, du refrain ou du drop. Appuyez sur ← ou → pour passer d’une marque à l’autre. Pendant la lecture, chaque saut tombe sur le temps : la musique reste en rythme.

## [Auto-DJ pour Jellyfin et Plex](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom enchaîne les morceaux de votre playlist Jellyfin ou Plex en les mixant, comme un set de DJ. Il accorde le tempo des deux morceaux et lance le suivant sur le temps, pour que la playlist joue sans blancs. Il est en bêta et fonctionne sur macOS, Linux et FreeBSD.

![Jellynote dans DJ Deckroom, en train de mixer entre deux platines](../assets/screenshots/auto-dj.png)

## Encore plus dans l’app

Les playlists de votre serveur dans la barre latérale, les mêmes que dans Jellyfin ou Plex.

<details>
<summary>Tous les morceaux</summary>

Tous les morceaux de la bibliothèque, avec leurs playlists, leur BPM et leur durée.

![Jellynote affichant All Songs : les morceaux avec leurs playlists, leur BPM et leur durée](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Vue albums</summary>

Parcourez vos albums comme des vinyles.

![Jellynote affichant les albums comme des disques vinyles](../assets/screenshots/albums.png)

</details>

<details>
<summary>Actions sur les morceaux</summary>

Ouvrez l’artiste depuis le menu d’un morceau, ou ajoutez le morceau à une playlist.

![Jellynote avec le menu d’un morceau ouvert : Add to Playlist, Go to Artist et plus](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Installation

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Installer avec Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Décompressez l’archive et glissez Jellynote.app dans Applications.

Mises à jour · Jellynote → Check for Updates…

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

## Jellyfin, Plex ou un dossier

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Adresse du serveur → identifiant et mot de passe → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Autorisez l’accès dans le navigateur → serveur → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Est-ce que ça marchera chez moi ?

<details>
<summary>Faut-il un plugin Jellyfin ou Plex ?</summary><p>Non. L’app peut analyser les morceaux sans plugin.</p>
</details>

<details>
<summary>Puis-je l’utiliser sans serveur ?</summary><p>Oui. Sur l’écran de connexion, choisissez <b>Local Folder</b>, puis le dossier qui contient votre musique. Voir <a href="https://getjellynote.app/docs/servers/local-folder/">Lire la musique d’un dossier</a>.</p>
</details>

<details>
<summary>Dois-je reconstruire ma bibliothèque ou mes playlists ?</summary><p>Non. Connectez-vous à votre serveur Jellyfin ou Plex existant. Vous pouvez parcourir cette bibliothèque et enregistrer les modifications de playlists sur le serveur.</p>
</details>

<details>
<summary>Jellynote fonctionne-t-il avec Jellyfin 12 ?</summary><p>Oui. Jellynote fonctionne avec Jellyfin 10.x et 12.x. Voir <a href="https://getjellynote.app/docs/servers/jellyfin/">Se connecter à Jellyfin</a>.</p>
</details>

<details>
<summary>Existe-t-il une version Windows, iPhone ou Android ?</summary><p>Pas encore. Jellynote est une app de bureau pour macOS (puce Apple), Linux et FreeBSD.</p>
</details>

<details>
<summary>Modifie-t-il mes fichiers musicaux ou mes tags ?</summary><p>Non. Les résultats d’analyse sont stockés dans une petite base de données sur votre ordinateur, environ 1,5&nbsp;Ko par morceau. Jellynote n’écrit sur votre serveur que pour enregistrer les modifications de playlists, les favoris et les morceaux écoutés.</p>
</details>

<details>
<summary>Est-ce open source ? Est-ce sûr ?</summary><p>Jellynote est gratuit mais pas open source. Pas de compte, pas de publicité. L’app Mac est signée et notarisée par Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Votre avis](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
