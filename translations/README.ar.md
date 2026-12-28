<p align="center"><img src="../assets/icon.png" width="104" alt=""></p>
<h1 align="center">Jellynote</h1>
<p align="center">مشغّل موسيقى مجاني لخوادم Jellyfin وPlex أو لمجلد على حاسوبك، على macOS وLinux وFreeBSD. يضع علامات على أقسام الأغنية في شريط التقدّم لتنتقل مباشرة إلى اللازمة أو الذروة.</p>

<p align="center"><a href="https://getjellynote.app/">getjellynote.app</a> · <a href="#install">التثبيت</a> · <a href="https://getjellynote.app/docs/">التوثيق</a> · <a href="https://getjellynote.app/blog/">المدونة</a></p>

<p align="center"><a href="#install"><img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-363947"> <img alt="Linux AppImage" src="https://img.shields.io/badge/Linux-AppImage-226754"> <img alt="FreeBSD 14 / 15" src="https://img.shields.io/badge/FreeBSD-14%20%2F%2015-98394B"> <img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-cask-866022"></a></p>

![Jellynote يعرض قائمة تشغيل Beatport](../assets/screenshots/playlist.png)

[English](../README.md) · [Español](../translations/README.es.md) · [Deutsch](../translations/README.de.md) · [日本語](../translations/README.ja.md) · [Français](../translations/README.fr.md) · [Português (Brasil)](../translations/README.pt-br.md) · [Português (Portugal)](../translations/README.pt-pt.md) · [Русский](../translations/README.ru.md) · [Italiano](../translations/README.it.md) · [Nederlands](../translations/README.nl.md) · [Polski](../translations/README.pl.md) · [Türkçe](../translations/README.tr.md) · [简体中文](../translations/README.zh-hans.md) · [繁體中文](../translations/README.zh-hant.md) · [Čeština](../translations/README.cs.md) · [한국어](../translations/README.ko.md) · **العربية** · [Magyar](../translations/README.hu.md) · [Svenska](../translations/README.sv.md) · [Română](../translations/README.ro.md) · [Dansk](../translations/README.da.md) · [Suomi](../translations/README.fi.md) · [Norsk bokmål](../translations/README.nb.md)

## انتقل إلى اللازمة على النبضة

يحلّل Jellynote كل مقطوعة ويضع علامات في شريط التقدّم على المواضع التي تتغيّر فيها الموسيقى. غالبًا ما تكون قرب المقدّمة أو اللازمة أو الذروة. اضغط ← أو → للانتقال من علامة إلى التالية. أثناء التشغيل يقع كل انتقال على النبضة، فتبقى الموسيقى على إيقاعها.

## [DJ تلقائي لـ Jellyfin وPlex](https://getjellynote.app/docs/introduction/dj-deckroom/)

يمزج DJ Deckroom أغاني قائمة تشغيل Jellyfin أو Plex بعضها في بعض كأنها مجموعة DJ. يطابق إيقاع المقطوعتين ويبدأ التالية على النبضة، فتُشغَّل القائمة بلا فواصل. إنه تجريبي ويعمل على macOS وLinux وFreeBSD.

![Jellynote في DJ Deckroom يمزج بين منصّتين](../assets/screenshots/auto-dj.png)

## المزيد في التطبيق

قوائم تشغيل خادمك في الشريط الجانبي، هي نفسها التي تراها في Jellyfin أو Plex.

<details>
<summary>كل الأغاني</summary>

كل مقطوعة في المكتبة مع قوائم تشغيلها وBPM ومدتها.

![Jellynote يعرض All Songs: المقطوعات مع قوائم تشغيلها وBPM والمدة](../assets/screenshots/all-songs.png)

</details>

<details>
<summary>عرض الألبومات</summary>

تصفّح ألبوماتك كأنها أسطوانات.

![Jellynote يعرض الألبومات كأسطوانات](../assets/screenshots/albums.png)

</details>

<details>
<summary>إجراءات المقطوعة</summary>

افتح الفنان من قائمة المقطوعة، أو أضف المقطوعة إلى قائمة تشغيل.

![Jellynote مع قائمة مقطوعة مفتوحة: Add to Playlist وGo to Artist وغيرها](../assets/screenshots/track-actions.png)

</details>

<a id="install"></a>

## التثبيت

### [macOS 13+ · Apple silicon](https://getjellynote.app/docs/install/install-macos/)

**التثبيت عبر Homebrew**

```sh
brew install --cask alexdeplov/tap/jellynote
```

[Jellynote.zip](https://getjellynote.app/releases/Jellynote.zip) · فك ضغط الملف واسحب Jellynote.app إلى مجلد التطبيقات.

التحديثات · Jellynote → Check for Updates…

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

## Jellyfin أو Plex أو مجلد

- [Jellyfin](https://getjellynote.app/docs/servers/jellyfin/) → عنوان الخادم ← اسم المستخدم وكلمة المرور → **Sign In**
- [Plex](https://getjellynote.app/docs/servers/plex/) → **Sign in with Plex** → وافق في المتصفح ← الخادم ← الملف الشخصي
- [Local Folder](https://getjellynote.app/docs/servers/local-folder/) → **Choose Folder…**

## هل سيعمل مع إعدادي؟

<details>
<summary>هل أحتاج إلى إضافة لـ Jellyfin أو Plex؟</summary><p>لا. يحلّل التطبيق المقطوعات دون أي إضافة.</p>
</details>

<details>
<summary>هل يمكنني استخدامه من دون خادم؟</summary><p>نعم. اختر <b>Local Folder</b> في شاشة تسجيل الدخول، ثم المجلد الذي يحتوي على موسيقاك. راجع <a href="https://getjellynote.app/docs/servers/local-folder/">تشغيل الموسيقى من مجلد</a>.</p>
</details>

<details>
<summary>هل سأعيد بناء مكتبتي أو قوائم التشغيل؟</summary><p>لا. سجّل الدخول إلى خادم Jellyfin أو Plex الحالي. يمكنك تصفّح تلك المكتبة وحفظ تعديلات قوائم التشغيل على الخادم.</p>
</details>

<details>
<summary>هل يعمل Jellynote مع Jellyfin 12؟</summary><p>نعم. يعمل Jellynote مع Jellyfin 10.x و12.x. راجع <a href="https://getjellynote.app/docs/servers/jellyfin/">الاتصال بـ Jellyfin</a>.</p>
</details>

<details>
<summary>هل توجد نسخة لـ Windows أو iPhone أو Android؟</summary><p>ليس بعد. Jellynote تطبيق لسطح المكتب على macOS (Apple silicon) وLinux وFreeBSD.</p>
</details>

<details>
<summary>هل يغيّر ملفات موسيقاي أو وسومها؟</summary><p>لا. تُحفظ نتائج التحليل في قاعدة بيانات صغيرة على حاسوبك، نحو 1.5&nbsp;KB لكل مقطوعة. لا يكتب Jellynote إلى خادمك إلا لحفظ تعديلات قوائم التشغيل والمفضّلة والمقطوعات التي شغّلتها.</p>
</details>

<details>
<summary>هل هو مفتوح المصدر؟ هل هو آمن؟</summary><p>Jellynote مجاني لكنه مغلق المصدر. لا حساب ولا إعلانات. تطبيق Mac موقَّع وموثَّق من Apple.</p>
</details>

---

[Alexander Deplov](https://github.com/alexdeplov) · [ملاحظات](../../../issues/new/choose) · [© Jellynote](../LICENSE.md)
