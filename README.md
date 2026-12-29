<div align="center">

# مدارات القرآن

**تطبيق قرآن كامل يعمل بلا إنترنت — مصحف، تفسير ميسّر، أطلس قرآني، تجويد.**

[![Android APK](https://img.shields.io/badge/APK-تحميل%20آخر%20إصدار-1f6feb?style=for-the-badge&logo=android&logoColor=white)](https://github.com/sabrymicro00/madarat-quran/releases/latest)
[![Offline](https://img.shields.io/badge/يعمل%20بلا%20إنترنت-100%25-2ea043?style=for-the-badge)](https://github.com/sabrymicro00/madarat-quran/releases/latest)
[![Capacitor](https://img.shields.io/badge/Capacitor-7-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)](https://capacitorjs.com)

**Offline-first Quran app for Android** — mushaf, tafsir, Quranic atlas and tajweed, built with Capacitor on top of the original «منصة أبو عبد الله» web app.

</div>

---

## عن التطبيق · About

«مدارات القرآن» نسخة أندرويد من تطبيق «مدارات» الأصلي لمنصة أبو عبد الله، معاد بناؤه ليعمل على الموبايل بلا إنترنت:
المصحف كامل، التفسير الميسّر، الأطلس القرآني، التجويد، القصص، الأذكار، المعجم، والقراءات — كلها من داخل التطبيق بدون أي اتصال.

الواجهة على الموبايل تحافظ على شكل النسخة الأصلية: المصحف في المركز والكواكب تدور حوله في مدارات، وكل كوكب مدخل لشاشة.
كل شاشة تعمل من ملفات محلية داخل التطبيق، والخطوط مدمجة، والصور والخرائط محسوبة على الجهاز.

<br>

## لقطات · Screenshots

<div align="center">

| الرئيسية | المصحف | التفسير |
|:---:|:---:|:---:|
| <img src="01-home.png" width="230"> | <img src="02-mushaf.png" width="230"> | <img src="03-tafsir.png" width="230"> |

| الأطلس القرآني | عن التطبيق والإسناد |
|:---:|:---:|
| <img src="04-atlas.png" width="420"> | <img src="05-about.png" width="230"> |

</div>

<br>

## المزايا · Features

| الميزة | التفاصيل |
| --- | --- |
| مصحف كامل بلا إنترنت | 6236 آية، نص عثماني، فهرس كلمات مدمج للبحث السريع |
| التفسير الميسّر | مدمج بالكامل ويُقرأ من داخل التطبيق لكل آية |
| أطلس قرآني | خريطة عالمية تفاعلية (countries-110m) مع مواقع الأحداث القرآنية |
| تجويد وقصص وأذكار | بيانات محلية، لا تحتاج شبكة |
| بحث في الكلمات | فهرس مدمج (65% من حجم الصفحة الأصلية) يعمل على الجهاز |
| تصميم متجاوب | تخطيط موبايل بمدارات حول المصحف، وتخطيط سطح مكتب كما هو |
| خطوط قرآنية | 11 ملف خط مدمج (حفص، ورش، قالون، الدوري، السوسي، شعبة، البزي…) |
| احترام تقليل الحركة | كل الحركات تتوقف مع `prefers-reduced-motion` |

<br>

## ما الجديد · Changelog

راجع ملف [CHANGELOG.md](CHANGELOG.md) لكل إصدار، أو صفحة [Releases](https://github.com/sabrymicro00/madarat-quran/releases) لملاحظات كل نسخة.

**v1.0.x**

- بناء أندرويد أول: تغليف التطبيق بـ Capacitor، اسم الجهاز «مدارات القرآن»، معرّف `com.abdobrosly.madarat`.
- تشغيل كامل بلا إنترنت: المصحف، التفسير الميسّر، الأطلس، الخطوط، القصص، الأذكار، المعجم، القراءات.
- إصلاحات للموبايل: مسارات الـ API المطلقة، فحص النطاق في `notice.js`، مسار `feedback.js`.
- واجهة موبايل جديدة: الكواكب تدور في مدارات حول المصحف بدل القائمة العمودية.
- إضافة الإسناد في الشاشة الرئيسية وشاشة «عن التطبيق».

<br>

## التشغيل محلياً · Run locally

```bash
# 1) المتطلبات: Node.js 20+ و npm
npm ci

# 2) تشغيل نسخة الويب محلياً (للتجربة على المتصفح)
npx serve www -l 8080     # أو أي سيرفر ستاتيك
# افتح http://localhost:8080

# 3) مزامنة Capacitor مع مشروع أندرويد
npx cap sync android
```

> التطبيق يقرأ بياناته من `www/data/` مباشرة، ولا يحتاج أي سيرفر خلفي.

<br>

## بناء الـAPK · Build the APK

### أ) على GitHub Actions (الطريقة المعتمدة)

كل push إلى `main` يبني APK موقّعاً وينشر إصداراً جديداً على صفحة Releases.

1. اذهب إلى **Actions → Android APK → Run workflow**.
2. بعد دقيقتين يظهر إصدار جديد في **Releases** مع ملف `madarat-quran-<n>.apk`.

التوقيع يُقرأ من إعدادات المستودع (Secrets) ولا يوجد أي مفتاح داخل الكود:

| Secret | الوصف |
| --- | --- |
| `KEYSTORE_BASE64` | ملف التوقيع `madarat-release.keystore` مُرمّزاً Base64 |
| `KEYSTORE_PASSWORD` | كلمة سر المفتاح (نفسها للمخزن والمفتاح) |

### ب) بناء محلي

```bash
export JAVA_HOME=/path/to/jdk-21
export ANDROID_HOME=/path/to/android-sdk

npm ci
npx cap sync android

cd android
./gradlew assembleRelease
# الناتج: android/app/build/outputs/apk/release/app-release.apk
```

لتوقيع البناء محلياً، ضع `android/keystore.properties` (غير مرفوع للمستودع):

```properties
storeFile=madarat-release.keystore
storePassword=********
keyAlias=madarat
keyPassword=********
```

<br>

## بنية التطبيق · Architecture

مستودع هذا المستودع يحتوي التوثيق والصور فقط. كود التطبيق في مستودع خاص، وهذا وصف بنيته:

```
www/                      # قلب التطبيق (HTML/CSS/JS + بيانات محلية)
├── index.html            # الشاشة الرئيسية: المصحف في المركز والكواكب في مدارات
├── advanced.html         # المصحف والتفسير والأطلس (ملف واحد كبير + فهرس كلمات مدمج)
├── app.css               # التخطيط والحركات (موبايل + ديسكتوب)
├── js/                   # 15 ملف: home, mushaf, tafsir, atlas, core, notice, feedback…
├── data/                 # quran.json, tafsir/, countries-110m.json, morphology…
└── fonts/                # 11 خط عربي وقرآني (حفص، ورش، قالون، الدوري، السوسي…)

android/                  # مشروع Capacitor (بدون أي مفاتيح توقيع)
.github/workflows/        # بناء APK موقّع ونشره تلقائياً
```

كل بيانات التطبيق ملفات محلية تُقرأ من داخل الحزمة، ولا يوجد أي سيرفر خلفي.

<br>

## الإسناد والحقوق · Credits & License

- **التطبيق الأصلي والفكرة والتصميم:** منصة أبو عبد الله — صاحب البرنامج الأصلي، وله حق الملكية على الكود الأصلي.
- **نسخة أندرويد والتطوير:** المهندس/ عبدالرحمن احمد شعبان.
- **البيانات:** النص القرآني والتفسير الميسّر والأطلس من مصادرها المفتوحة المذكورة داخل `www/data/`.

الكود منشور للاطّلاع والاستفادة مع الحفاظ على الإسناد. التفاصيل في [LICENSE](LICENSE) و[NOTICE](NOTICE).

<br>

---

<div align="center">

## Madarat Al-Quran (English)

An offline-first Android app for reading and studying the Quran: full mushaf, Muyassar tafsir, an interactive Quranic atlas, tajweed, stories, remembrances, a word lexicon and qira'at — all bundled locally, no server and no network needed.

**Highlights**

- Full 6236-ayah mushaf with a bundled word index for instant search.
- Complete Muyassar tafsir, read in-app per ayah.
- Interactive world atlas of Quranic places and events.
- Mobile-first layout: the mushaf sits at the centre while feature "planets" orbit it, mirroring the desktop design.
- 11 bundled Arabic/Quranic fonts, `prefers-reduced-motion` respected.
- Signed APK built and published automatically by GitHub Actions.

**Run it**

```bash
npm ci
npx serve www -l 8080        # web preview
npx cap sync android         # prepare the Android project
cd android && ./gradlew assembleRelease
```

**Download:** see [Releases](https://github.com/sabrymicro00/madarat-quran/releases/latest).

**Credits:** original app, concept and design by «منصة أبو عبد الله»; Android version and further development by Eng. Abdelrahman Ahmed Shaban. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

</div>
