<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">免費音樂播放器，可播放 Jellyfin、Plex 或電腦資料夾中的音樂，支援 macOS、Linux 和 FreeBSD。它會在進度列上標出歌曲的各個段落，讓你直接跳到副歌或 drop。</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">安裝</a> · <a href="https://getjellynote.app/docs/">說明文件</a> · <a href="https://getjellynote.app/blog/">部落格</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote 顯示 Beatport 播放清單](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · **繁體中文** · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## 踩著節拍跳到副歌

Jellynote 會分析每首曲目，並在進度列上標出音樂產生變化的位置。這些位置通常靠近前奏、副歌或 drop。按 ← 或 → 就能從一個標記跳到下一個。播放時每次跳轉都會落在節拍上，音樂不會亂拍。

## [Jellyfin 與 Plex 的自動 DJ](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom 會像 DJ 一樣，把你 Jellyfin 或 Plex 播放清單裡的歌一首接一首地混在一起。它會對齊兩首曲目的速度，並在節拍上開始下一首，讓播放清單無縫播放。此功能仍在測試階段，支援 macOS、Linux 和 FreeBSD。

![Jellynote 的 DJ Deckroom，正在兩個唱盤之間混音](../assets/screenshots/auto-dj.png)

## App 裡還有更多

側邊欄裡是你伺服器上的播放清單，和你在 Jellyfin 或 Plex 裡看到的一樣。

<details>
<summary>所有歌曲</summary>

音樂庫中的每首曲目，以及它所在的播放清單、BPM 和長度。

![Jellynote 的 All Songs 檢視：曲目及其所在播放清單、BPM 和長度](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>專輯檢視</summary>

像翻唱片一樣瀏覽你的專輯。

![Jellynote 把專輯顯示成唱片](../assets/screenshots/albums.png)

</details>

<details>
<summary>曲目操作</summary>

從曲目選單開啟演出者，或把曲目加入播放清單。

![Jellynote 開啟了曲目選單：Add to Playlist、Go to Artist 等](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## 安裝

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**用 Homebrew 安裝**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · 解壓縮後將 Jellynote.app 拖入「應用程式」資料夾。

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

## Jellyfin、Plex 或資料夾

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → 伺服器位址 → 使用者名稱和密碼 → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → 在瀏覽器中授權 → 伺服器 → 個人檔案
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## 我的環境能用嗎？

<details>
<summary>需要 Jellyfin 或 Plex 外掛嗎？</summary><p>不需要。App 本身就能分析曲目，不需外掛。</p>
</details>

<details>
<summary>沒有伺服器也能用嗎？</summary><p>可以。在登入畫面選擇 <b>Local Folder</b>，再選擇存放音樂的資料夾。請見<a href="https://getjellynote.app/docs/servers/local-folder/">播放資料夾中的音樂</a>。</p>
</details>

<details>
<summary>我需要重建音樂庫或播放清單嗎？</summary><p>不需要。登入你現有的 Jellyfin 或 Plex 伺服器即可。你可以瀏覽這個音樂庫，並把播放清單的修改儲存回伺服器。</p>
</details>

<details>
<summary>Jellynote 支援 Jellyfin 12 嗎？</summary><p>支援。Jellynote 支援 Jellyfin 10.x 和 12.x。請見<a href="https://getjellynote.app/docs/servers/jellyfin/">連接 Jellyfin</a>。</p>
</details>

<details>
<summary>有 Windows、iPhone 或 Android 版嗎？</summary><p>目前還沒有。Jellynote 是一款桌面 App，支援 macOS（Apple 晶片）、Linux 和 FreeBSD。</p>
</details>

<details>
<summary>它會修改我的音樂檔案或標籤嗎？</summary><p>不會。分析結果儲存在你電腦上的一個小型資料庫裡，每首曲目約 1.5&nbsp;KB。Jellynote 只會在儲存播放清單修改、最愛和播放紀錄時寫入你的伺服器。</p>
</details>

<details>
<summary>它是開源的嗎？執行安全嗎？</summary><p>Jellynote 免費，但不開源。沒有帳號，也沒有廣告。Mac 版經過 Apple 簽署與公證。</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [意見回饋](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
