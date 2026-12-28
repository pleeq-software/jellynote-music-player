<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">免费音乐播放器，可播放 Jellyfin、Plex 或电脑文件夹中的音乐，支持 macOS、Linux 和 FreeBSD。它会在进度条上标出歌曲的各个段落，让你直接跳到副歌或 drop。</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">安装</a> · <a href="https://getjellynote.app/docs/">文档</a> · <a href="https://getjellynote.app/blog/">博客</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote 显示 Beatport 歌单](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · **简体中文** · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## 踩着节拍跳到副歌

Jellynote 会分析每首曲目，并在进度条上标出音乐发生变化的位置。这些位置通常靠近前奏、副歌或 drop。按 ← 或 → 就能从一个标记跳到下一个。播放时每次跳转都会落在节拍上，音乐不会乱拍。

## [Jellyfin 和 Plex 的自动 DJ](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom 会像 DJ 打碟一样，把你 Jellyfin 或 Plex 歌单里的歌一首接一首地混在一起。它会对齐两首曲目的速度，并在节拍上开始下一首，让歌单无缝播放。该功能处于测试阶段，支持 macOS、Linux 和 FreeBSD。

![Jellynote 的 DJ Deckroom，正在两个唱盘之间混音](../assets/screenshots/auto-dj.png)

## 应用里还有更多

侧边栏里是你服务器上的歌单，和你在 Jellyfin 或 Plex 里看到的一样。

<details>
<summary>所有歌曲</summary>

曲库里的每首曲目，以及它所在的歌单、BPM 和时长。

![Jellynote 的 All Songs 视图：曲目及其所在歌单、BPM 和时长](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>专辑视图</summary>

像翻唱片一样浏览你的专辑。

![Jellynote 把专辑显示成唱片](../assets/screenshots/albums.png)

</details>

<details>
<summary>曲目操作</summary>

从曲目菜单打开艺人，或把曲目加入歌单。

![Jellynote 打开了曲目菜单：Add to Playlist、Go to Artist 等](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## 安装

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**用 Homebrew 安装**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · 解压后将 Jellynote.app 拖入“应用程序”文件夹。

更新 · Jellynote → Check for Updates…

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

## Jellyfin、Plex 或文件夹

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → 服务器地址 → 用户名和密码 → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → 在浏览器中授权 → 服务器 → 个人资料
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## 我的环境能用吗？

<details>
<summary>需要 Jellyfin 或 Plex 插件吗？</summary><p>不需要。应用本身就能分析曲目，无需插件。</p>
</details>

<details>
<summary>没有服务器也能用吗？</summary><p>可以。在登录界面选择 <b>Local Folder</b>，再选择存放音乐的文件夹。参见<a href="https://getjellynote.app/docs/servers/local-folder/">播放文件夹中的音乐</a>。</p>
</details>

<details>
<summary>我需要重建曲库或歌单吗？</summary><p>不需要。登录你现有的 Jellyfin 或 Plex 服务器即可。你可以浏览这个曲库，并把歌单的修改保存回服务器。</p>
</details>

<details>
<summary>Jellynote 支持 Jellyfin 12 吗？</summary><p>支持。Jellynote 支持 Jellyfin 10.x 和 12.x。参见<a href="https://getjellynote.app/docs/servers/jellyfin/">连接 Jellyfin</a>。</p>
</details>

<details>
<summary>有 Windows、iPhone 或 Android 版吗？</summary><p>暂时没有。Jellynote 是一款桌面应用，支持 macOS（Apple 芯片）、Linux 和 FreeBSD。</p>
</details>

<details>
<summary>它会修改我的音乐文件或标签吗？</summary><p>不会。分析结果保存在你电脑上的一个小数据库里，每首曲目约 1.5&nbsp;KB。Jellynote 只会在保存歌单修改、收藏和播放记录时写入你的服务器。</p>
</details>

<details>
<summary>它开源吗？运行安全吗？</summary><p>Jellynote 免费，但不开源。没有账号，也没有广告。Mac 版经过 Apple 签名和公证。</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [反馈](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
