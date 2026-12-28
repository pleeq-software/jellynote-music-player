<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Jellyfin, Plex 또는 컴퓨터 폴더의 음악을 재생하는 무료 플레이어로, macOS, Linux, FreeBSD를 지원합니다. 탐색 막대에 곡의 구간을 표시해 후렴이나 드롭으로 바로 이동할 수 있습니다.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">설치</a> · <a href="https://getjellynote.app/docs/">문서</a> · <a href="https://getjellynote.app/blog/">블로그</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Beatport 재생목록을 보여 주는 Jellynote](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · **한국어** · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## 비트에 맞춰 후렴으로

Jellynote는 모든 곡을 분석해 음악이 바뀌는 지점을 탐색 막대에 표시합니다. 대개 인트로, 후렴, 드롭 근처입니다. ← 또는 → 키로 표시에서 표시로 이동하세요. 재생 중에는 모든 이동이 비트에 맞춰 떨어져 리듬이 흐트러지지 않습니다.

## [Jellyfin과 Plex를 위한 자동 DJ](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom은 Jellyfin이나 Plex 재생목록의 곡을 DJ 세트처럼 하나씩 이어 믹스합니다. 두 곡의 템포를 맞추고 다음 곡을 비트에 맞춰 시작해 끊김 없이 재생됩니다. 베타 버전이며 macOS, Linux, FreeBSD에서 실행됩니다.

![DJ Deckroom에서 두 덱을 믹스하는 Jellynote](../assets/screenshots/auto-dj.png)

## 앱의 다른 기능

서버의 재생목록이 사이드바에 있습니다. Jellyfin이나 Plex에서 보는 것과 같습니다.

<details>
<summary>모든 노래</summary>

라이브러리의 모든 곡과 재생목록, BPM, 길이.

![All Songs를 보여 주는 Jellynote: 곡과 재생목록, BPM, 길이](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>앨범 보기</summary>

앨범을 레코드처럼 둘러보세요.

![앨범을 레코드처럼 보여 주는 Jellynote](../assets/screenshots/albums.png)

</details>

<details>
<summary>곡 작업</summary>

곡 메뉴에서 아티스트를 열거나 곡을 재생목록에 추가하세요.

![곡 메뉴를 연 Jellynote: Add to Playlist, Go to Artist 등](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## 설치

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Homebrew로 설치**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · 압축을 풀고 Jellynote.app을 응용 프로그램 폴더로 드래그하세요.

업데이트 · Jellynote → Check for Updates…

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

## Jellyfin, Plex 또는 폴더

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → 서버 주소 → 사용자 이름 및 비밀번호 → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → 브라우저에서 승인 → 서버 → 프로필
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## 내 환경에서 작동할까요?

<details>
<summary>Jellyfin이나 Plex 플러그인이 필요한가요?</summary><p>아니요. 앱만으로 곡을 분석할 수 있습니다.</p>
</details>

<details>
<summary>서버 없이도 사용할 수 있나요?</summary><p>네. 로그인 화면에서 <b>Local Folder</b>를 선택한 다음 음악이 있는 폴더를 고르세요. <a href="https://getjellynote.app/docs/servers/local-folder/">폴더의 음악 재생하기</a>를 참고하세요.</p>
</details>

<details>
<summary>라이브러리나 재생목록을 다시 만들어야 하나요?</summary><p>아니요. 기존 Jellyfin 또는 Plex 서버에 로그인하면 됩니다. 그 라이브러리를 탐색하고 재생목록 변경 사항을 서버에 다시 저장할 수 있습니다.</p>
</details>

<details>
<summary>Jellynote는 Jellyfin 12에서 작동하나요?</summary><p>네. Jellynote는 Jellyfin 10.x와 12.x에서 작동합니다. <a href="https://getjellynote.app/docs/servers/jellyfin/">Jellyfin 연결하기</a>를 참고하세요.</p>
</details>

<details>
<summary>Windows, iPhone, Android 버전이 있나요?</summary><p>아직 없습니다. Jellynote는 macOS(Apple 실리콘), Linux, FreeBSD용 데스크톱 앱입니다.</p>
</details>

<details>
<summary>음악 파일이나 태그를 바꾸나요?</summary><p>아니요. 분석 결과는 내 컴퓨터의 작은 데이터베이스에 곡당 약 1.5&nbsp;KB로 저장됩니다. Jellynote는 재생목록 변경, 즐겨찾기, 재생한 곡을 저장할 때만 서버에 씁니다.</p>
</details>

<details>
<summary>오픈 소스인가요? 안전한가요?</summary><p>Jellynote는 무료지만 소스는 공개되어 있지 않습니다. 계정도 광고도 없습니다. Mac 앱은 Apple의 서명과 공증을 받았습니다.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [의견 보내기](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
