<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">Jellyfin, Plex veya bilgisayarındaki bir klasör için ücretsiz müzik çalar; macOS, Linux ve FreeBSD’de çalışır. Şarkının bölümlerini ilerleme çubuğunda işaretler, böylece doğrudan nakarata ya da drop’a atlayabilirsin.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">Kurulum</a> · <a href="https://getjellynote.app/docs/">Belgeler</a> · <a href="https://getjellynote.app/blog/">Blog</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Beatport çalma listesini gösteren Jellynote](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · **Türkçe** · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · [العربية](../translations/README.ar.md) · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## Vuruşta nakarata atla

Jellynote her parçayı analiz eder ve müziğin değiştiği yerleri ilerleme çubuğunda işaretler. Bunlar genellikle intro, nakarat veya drop’un yakınındadır. Bir işaretten diğerine atlamak için ← veya →’ya bas. Parça çalarken her atlama vuruşa denk gelir, böylece müzik ritimden çıkmaz.

## [Jellyfin ve Plex için otomatik DJ](https://getjellynote.app/docs/introduction/dj-deckroom/)

DJ Deckroom, Jellyfin veya Plex çalma listendeki şarkıları bir DJ seti gibi birbirine miksler. İki parçanın temposunu eşitler ve sıradakini vuruşta başlatır, böylece liste boşluksuz çalar. Beta aşamasındadır ve macOS, Linux ve FreeBSD’de çalışır.

![DJ Deckroom’da iki deck arasında miksleyen Jellynote](../assets/screenshots/auto-dj.png)

## Uygulamada daha fazlası

Sunucunun çalma listeleri kenar çubuğunda; Jellyfin veya Plex’te gördüklerinin aynısı.

<details>
<summary>Tüm şarkılar</summary>

Kitaplıktaki her parça; çalma listeleri, BPM ve süresiyle.

![All Songs’u gösteren Jellynote: parçalar, çalma listeleri, BPM ve süre](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>Albüm görünümü</summary>

Albümlerine plak gibi göz at.

![Albümleri plak olarak gösteren Jellynote](../assets/screenshots/albums.png)

</details>

<details>
<summary>Parça işlemleri</summary>

Bir parçanın menüsünden sanatçıyı aç ya da parçayı bir çalma listesine ekle.

![Bir parçanın menüsü açık Jellynote: Add to Playlist, Go to Artist ve daha fazlası](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## Kurulum

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**Homebrew ile kur**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · Arşivi açın ve Jellynote.app dosyasını Uygulamalar klasörüne sürükleyin.

Güncellemeler · Jellynote → Check for Updates…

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

## Jellyfin, Plex veya bir klasör

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → Sunucu adresi → kullanıcı adı ve parola → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → Tarayıcıda onaylayın → sunucu → profil
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## Benim kurulumumda çalışır mı?

<details>
<summary>Jellyfin veya Plex eklentisi gerekir mi?</summary><p>Hayır. Uygulama parçaları eklenti olmadan analiz eder.</p>
</details>

<details>
<summary>Sunucu olmadan kullanabilir miyim?</summary><p>Evet. Giriş ekranında <b>Local Folder</b> seçeneğini, ardından müziğinin bulunduğu klasörü seç. Bkz. <a href="https://getjellynote.app/docs/servers/local-folder/">Klasörden müzik çalma</a>.</p>
</details>

<details>
<summary>Kitaplığımı veya çalma listelerimi yeniden kurmam gerekir mi?</summary><p>Hayır. Mevcut Jellyfin veya Plex sunucuna giriş yap. O kitaplığa göz atabilir ve çalma listesi değişikliklerini sunucuya geri kaydedebilirsin.</p>
</details>

<details>
<summary>Jellynote, Jellyfin 12 ile çalışır mı?</summary><p>Evet. Jellynote, Jellyfin 10.x ve 12.x ile çalışır. Bkz. <a href="https://getjellynote.app/docs/servers/jellyfin/">Jellyfin’e bağlanma</a>.</p>
</details>

<details>
<summary>Windows, iPhone veya Android sürümü var mı?</summary><p>Henüz yok. Jellynote; macOS (Apple silicon), Linux ve FreeBSD için bir masaüstü uygulamasıdır.</p>
</details>

<details>
<summary>Müzik dosyalarımı veya etiketlerimi değiştirir mi?</summary><p>Hayır. Analiz sonuçları bilgisayarındaki küçük bir veritabanında, parça başına yaklaşık 1,5&nbsp;KB olarak saklanır. Jellynote sunucuna yalnızca çalma listesi değişikliklerini, favorileri ve hangi parçaları çaldığını kaydetmek için yazar.</p>
</details>

<details>
<summary>Açık kaynak mı? Güvenli mi?</summary><p>Jellynote ücretsizdir ama kapalı kaynaktır. Hesap da reklam da yoktur. Mac uygulaması Apple tarafından imzalanmış ve onaylanmıştır.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [Geri bildirim](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
