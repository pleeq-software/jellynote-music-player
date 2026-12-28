<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Jellyfin、Plex、またはコンピューター上のフォルダの音楽を再生する無料プレーヤー。macOS、Linux、FreeBSD に対応。シークバーに曲のセクションを表示するので、サビやドロップにすぐジャンプできます。</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">インストール</a> · <a href="https://getjellynote.app/docs/">ドキュメント</a> · <a href="https://getjellynote.app/blog/">ブログ</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Beatport プレイリストを表示した Jellynote](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · **日本語** · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## ビートに合わせてサビへジャンプ

Jellynote はすべての曲を解析し、音楽が変わる位置をシークバーに印で示します。多くはイントロ、サビ、ドロップの近くです。← または → キーで印から印へジャンプできます。再生中のジャンプはビートに合うので、リズムが崩れません。

## [Jellyfin と Plex の自動 DJ](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom は、Jellyfin や Plex のプレイリストの曲を DJ セットのように次々とミックスします。2 曲のテンポをそろえ、次の曲をビートに合わせて始めるので、途切れずに再生されます。ベータ版で、macOS、Linux、FreeBSD で動作します。

![DJ Deckroom で 2 つのデッキをミックスする Jellynote](../assets/screenshots/auto-dj.png)

## アプリのその他の機能

サーバーのプレイリストがサイドバーに。Jellyfin や Plex で見るものと同じです。

<details>
<summary>すべての曲</summary>

ライブラリのすべての曲を、プレイリスト、BPM、長さとともに。

![All Songs を表示した Jellynote：曲とプレイリスト、BPM、長さ](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>アルバム表示</summary>

アルバムをレコードのように眺められます。

![アルバムをレコードとして表示する Jellynote](../assets/screenshots/albums.png)

</details>

<details>
<summary>曲の操作</summary>

曲のメニューからアーティストを開いたり、曲をプレイリストに追加したりできます。

![曲のメニューを開いた Jellynote：Add to Playlist、Go to Artist など](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## インストール

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Homebrew でインストール**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · ZIP を展開し、Jellynote.app を「アプリケーション」にドラッグします。

アップデート · Jellynote → Check for Updates…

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

## Jellyfin、Plex、またはフォルダ

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → サーバーのアドレス → ユーザー名とパスワード → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → ブラウザで承認 → サーバー → プロフィール
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## 私の環境で使える？

<details>
<summary>Jellyfin や Plex のプラグインは必要？</summary><p>いいえ。アプリだけで曲を解析できます。</p>
</details>

<details>
<summary>サーバーなしでも使えますか？</summary><p>はい。サインイン画面で <b>Local Folder</b> を選び、音楽の入ったフォルダを選択してください。詳しくは<a href="https://getjellynote.app/docs/servers/local-folder/">フォルダの音楽を再生する</a>をご覧ください。</p>
</details>

<details>
<summary>ライブラリやプレイリストを作り直す必要は？</summary><p>ありません。今お使いの Jellyfin または Plex サーバーにサインインするだけです。そのライブラリを閲覧でき、プレイリストの変更はサーバーに保存されます。</p>
</details>

<details>
<summary>Jellynote は Jellyfin 12 で使える？</summary><p>はい。Jellynote は Jellyfin 10.x と 12.x に対応しています。詳しくは<a href="https://getjellynote.app/docs/servers/jellyfin/">Jellyfin に接続する</a>をご覧ください。</p>
</details>

<details>
<summary>Windows、iPhone、Android 版は？</summary><p>まだありません。Jellynote は macOS（Apple シリコン）、Linux、FreeBSD 用のデスクトップアプリです。</p>
</details>

<details>
<summary>音楽ファイルやタグを書き換える？</summary><p>いいえ。解析結果はお使いのコンピューター上の小さなデータベースに保存され、1 曲あたり約 1.5&nbsp;KB です。Jellynote がサーバーに書き込むのは、プレイリストの変更、お気に入り、再生した曲の記録だけです。</p>
</details>

<details>
<summary>オープンソース？安全に使える？</summary><p>Jellynote は無料ですが、クローズドソースです。アカウントも広告もありません。Mac アプリは Apple による署名と公証済みです。</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [フィードバック](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
