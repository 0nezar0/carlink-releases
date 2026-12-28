<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/carlink-box-mark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/carlink-box-mark-light.svg">
  <img alt="CarLink Box logo" src="docs/assets/carlink-box-mark-light.svg" width="120">
</picture>
&nbsp;&nbsp;&nbsp;
<img alt="Changan" src="docs/assets/changan-logo.png" width="120">

🌐 **[الموقع الرسمي / Website](https://0nezar0.github.io/carlink-releases/)**

# CarLink Box

**CarPlay و Android Auto في تطبيق واحد لعموم الشاشات العاملة بنظام أندرويد، بالكيبل أو لاسلكياً أو عبر قطع AutoKit و AI Box، مع دعم وتخصيص خاص لشاشة شانجان CS75 Plus 2023.**

**CarPlay and Android Auto in one app for Android car head units in general, by cable, wirelessly or through AutoKit and AI Box adapters, with dedicated support and tuning for the Changan CS75 Plus 2023 head unit.**

[![Release](https://img.shields.io/github/v/release/0nezar0/carlink-releases?label=release)](https://github.com/0nezar0/carlink-releases/releases/latest)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](https://github.com/F-e-n-y-x/CarLink/blob/main/LICENSE)
[![Android](https://img.shields.io/badge/Android-car%20head%20units-3DDC84?logo=android&logoColor=white)](#المتطلبات)
[![Languages](https://img.shields.io/badge/languages-11-8A2BE2)](#الميزات)

[**التحميل / Download**](https://github.com/0nezar0/carlink-releases/releases) ·
[جديد النسخة التجريبية](#جديد-النسخة-التجريبية-v254) · [الميزات](#الميزات) · [التثبيت والتحديث](#التثبيت-والتحديث) · [التواصل](#التواصل) · [شكر وتقدير](#شكر-وتقدير) · [English](#english)

</div>

## التحميل | Downloads

افتح [أحدث إصدار منشور](https://github.com/0nezar0/carlink-releases/releases/latest)، ثم نزّل ملف APK من **Assets**. بجانبه ملف SHA-256 للتحقق من سلامة التنزيل. الكود المصدري العام متوفر في [CarLink-Changan](https://github.com/0nezar0/CarLink-Changan).

Open the [latest published release](https://github.com/0nezar0/carlink-releases/releases/latest) and download the APK from **Assets**. The public source is in [CarLink-Changan](https://github.com/0nezar0/CarLink-Changan).

<div dir="rtl">

ركّب CarLink Box على شاشة السيارة العاملة بنظام أندرويد، ووصّل جوالك بالسلك أو لاسلكياً: **الآيفون يشتغل CarPlay** و**جوال الأندرويد يشتغل Android Auto**، والتطبيق يعرف نوع الجوال لحاله.

هذه النسخة مبنية على مشروع [CarLink](https://github.com/F-e-n-y-x/CarLink) للمطوّر **F-e-n-y-x**، وتعمل على **عموم الشاشات العاملة بنظام أندرويد**، مع **دعم وتخصيص خاص لشاشة شانجان CS75 Plus 2023** (أندرويد 9 ومعالج Allwinner T7): شعار شانجان، والهامش العلوي حتى لا يختفي شيء تحت شريط حالة السيارة، وضبط الصورة بما يناسب هذه الشاشة.

</div>

<table>
  <tr>
    <td width="50%"><a href="docs/screenshots/home-ar.png"><img src="docs/screenshots/home-ar.png" alt="الشاشة الرئيسية"></a></td>
    <td width="50%"><a href="docs/screenshots/settings-main-ar.png"><img src="docs/screenshots/settings-main-ar.png" alt="الإعدادات"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/screenshots/settings-boxes-ar.png"><img src="docs/screenshots/settings-boxes-ar.png" alt="دعم القطع"></a></td>
    <td width="50%"><a href="docs/screenshots/box-panel-ar.png"><img src="docs/screenshots/box-panel-ar.png" alt="نافذة الزر العائم للقطعة"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/screenshots/box-size-ar.png"><img src="docs/screenshots/box-size-ar.png" alt="حجم الواجهة عبر القطعة و«طبّق الآن»"></a></td>
    <td width="50%"><a href="docs/screenshots/settings-connection-ar.png"><img src="docs/screenshots/settings-connection-ar.png" alt="إعدادات الاتصال"></a></td>
  </tr>
</table>

<div dir="rtl">

الصور من التطبيق بواجهة الوضع الليلي واللغة العربية على مقاس شاشة CS75 (1920×720)، مو من السيارة.

## جديد النسخة التجريبية v2.5.4

أحدث نسخة تجريبية هي [CarLink Box v2.5.4](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.4) (رقم البناء 10209)، وكودها في فرع [`trial/v2.5.4-10209`](https://github.com/0nezar0/CarLink-Changan/tree/trial/v2.5.4-10209). هذي مزاياها مقارنة بالإصدار الرسمي v2.5.0:

**دعم القطع**
- **AutoKit و AI Box من داخل التطبيق:** تبويب «دعم القطع» في الإعدادات، ولكل قطعة مفتاح تشغيل. قطعة AutoKit (مثل Carlinkit CPC200) تشتغل بدون تطبيقها، وإذا وصّلت القطعة يظهر في الرئيسية زر «اتصال القطعة».
- **زر عائم للقطعة:** الوضع الليلي والنهاري، والحجم، والتعتيم، و«الرئيسية» (ترجع لـ CarLink Box والقطعة تبقى متصلة)، وقطع الاتصال. مخصص لقطعة AutoKit.
- **حجم الواجهة عبر AutoKit:** تلقائي يتبع حجم الاتصال المباشر، أو تختاره وتضغط «طبّق الآن»، فترجع القطعة بالحجم الجديد خلال 30 ثانية تقريباً.
- **صوت AutoKit:** مستوى خاص لصوت المكالمات والميكروفون عبر القطعة، بدون تغيير مستويات الاتصال المباشر.
- **صورة أثبت:** تحسين التعامل مع تعليق صورة CarPlay عند الرجوع للقطعة وتكسّر الصورة. ولقطعة AI Box خيار الترميز (HEVC أو H.264) ومعالجة تكسّر الصورة.

**الاتصال**
- **ترتيب تلقائي أوضح:** USB أولاً، ثم نقطة اتصال السيارة، ثم نفس الواي فاي، ثم Wi-Fi Direct. واختيارك اليدوي يبقى كما هو.
- **القطعة لها الأولوية:** إذا كانت موصولة، ما يبدأ التطبيق اتصالاً لاسلكياً تلقائياً يزاحمها، وما تنفتح الرئيسية فوق صورتها عند تشغيل السيارة.
- **Android Auto بالسلك:** ينتظر رجوع جهاز USB حتى 20 ثانية وقت بدء الاتصال، بدل ما يفشل بعد 3.5 ثانية.

**الخصوصية والتشخيص**
- **خصوصية السجل:** الموقع وأسماء الشوارع والمتصلين والأغاني واسم الآيفون ما تنكتب في السجل أصلاً (من CarLink للمطوّر F-e-n-y-x).
- **أمان أكثر:** التطبيقات الثانية ما تقدر ترسل ضغطات أزرار لشاشة Android Auto (من CarLink للمطوّر F-e-n-y-x).
- **حفظ أقل على ذاكرة الشاشة:** موقع السيارة ينحفظ كل 10 دقائق أو 10 كيلو بدل كل ثانية تقريباً، والموقع اللي يوصل للجوال ما تغيّر (من CarLink للمطوّر F-e-n-y-x).
- **سجل أشمل للقطع:** ملخص لآخر جلسة CarPlay و Android Auto عبر كل قطعة، ومتوسط الصور في الثانية لجلسات AutoKit ولـ Android Auto عبر AI Box.

**الاسم:** صار التطبيق **CarLink Box** بأيقونة جديدة، والجوال يشوفه باسم CarLink مثل قبل.

> **تنبيه:** هذي نسخة تجريبية، وبعض تغييراتها ما انجرّبت في السيارة للحين. للاستخدام اليومي نزّل الإصدار الرسمي [v2.5.0](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.0).

## الميزات

- **دعم القطع (تجريبي):** AutoKit و AI Box عبر تبويب دعم القطع. التفاصيل في [جديد النسخة التجريبية](#جديد-النسخة-التجريبية-v254).
- **أزرار المقود والأغنية بعد المكالمة:** التالي والسابق والتشغيل والإيقاف تشتغل في CarPlay و Android Auto، والأغنية ترجع تشتغل بعد المكالمة أو البحث الصوتي.
- **CarPlay و Android Auto معاً:** بالسلك أو لاسلكياً، والتطبيق يعرف الآيفون من الأندرويد بدون ما تختار.
- **لعموم شاشات أندرويد، مع تخصيص لشانجان CS75 Plus 2023:** يعمل على شاشات السيارات العاملة بنظام أندرويد عموماً. وإذا اخترت شانجان: شعارها على زر الرجوع للسيارة في CarPlay وفي الإعدادات › السيارة، وهامش علوي 48 بكسل لـ CarPlay و Android Auto وشاشات CarLink حتى لا يختفي شيء تحت شريط حالة السيارة. باقي السيارات (أو بدون اختيار ماركة): أيقونة السيارة الافتراضية بدون شعار ماركة.
- **التشغيل مع السيارة:** يفتح مع تشغيل الشاشة، ويتصل بآخر جوال، ويجرّب أول الطريقة اللي نجحت آخر مرة.
- **11 لغة من داخل التطبيق:** عربي، إنجليزي، إسباني، برتغالي، فرنسي، إيطالي، ألماني، ماليزي، تركي، صيني مبسّط ومجري. التبديل من الإعدادات › عام › اللغة (أو متابعة لغة الجهاز).
- **حالة الاتصال:** من الإعدادات › الاتصال › حالة الاتصال (وفي التشخيص). أرقام مباشرة تتحدّث نحو مرة كل ثانية أثناء الاتصال: نوع الاتصال والطريقة اللاسلكية واسم الجوال، والفيديو (الدقة ومعدل الإطارات والترميز والمفكّك والإطارات الواردة والمسقطة والمتأخرة وزمن فك التشفير ومعدل النقل)، والصوت، ونطاق الواي فاي وسرعته والإشارة عند الاتصال اللاسلكي، ومدة الجلسة وعدد إعادة الاتصال. أي رقم غير متاح يظهر «غير متوفر».
- **التحديث من داخل التطبيق:** الإعدادات › حول › «التحقق من التحديثات»، مع بحث تلقائي كل 6 ساعات إن فعّلته. يُحفظ الملف في Download/CarLink Box (وفي v2.5.0 وما قبلها Download/CarLink) ويُفحص (sha256 ومفتاح التوقيع) قبل التثبيت. خيار «الحصول على نسخ تجريبية» يعرض الإصدارات التجريبية المنشورة قبل الإصدار المستقر.
- **خادم الوحدة الرئيسية لـ Android Auto:** إذا كان «Start head unit server» شغّال في الجوال والاثنين على نفس الشبكة، يتصل عن طريق المنفذ 5277 تلقائياً.
- **الوضع الخفيف (اختياري، مطفّي افتراضياً):** إيقاف / تلقائي / دائماً. 30 إطار بدل 60 والصورة ترسم مباشرة على الشاشة، وتأثيرات CarLink تصير بسيطة، بنفس الدقة والجودة.
- **HEVC لـ CarPlay مفعّل من البداية:** ويرجع لـ H.264 تلقائياً إذا الشاشة ما تدعمه.
- **حفظ تقرير كامل بضغطة، وأزرار الطارة** تصل لـ CarPlay و Android Auto حتى لو التطبيق بالخلفية.

## المتطلبات

- **الشاشة:** شاشة سيارة عاملة بنظام أندرويد. هذه النسخة فيها دعم وتخصيص خاص لشاشة شانجان CS75 Plus 2023 (أندرويد 9، Allwinner T7). ما يحتاج روت ولا تعديل على النظام.
- **الجوال:** آيفون لـ CarPlay أو جوال أندرويد لـ Android Auto، بالسلك أو بالبلوتوث والواي فاي للاسلكي.

## التثبيت والتحديث

1. نزّل ملف APK من [صفحة الإصدارات](https://github.com/0nezar0/carlink-releases/releases). كل إصدار معه ملف `.sha256` للتحقق.
2. انقل الملف إلى شاشة السيارة وثبّته (يُسمح بتثبيت التطبيقات من مصادر غير متجر التطبيقات إن طلبت الشاشة ذلك).
3. بعد التثبيت، حدّث من داخل التطبيق: **الإعدادات › حول › التحقق من التحديثات**.
4. إذا تبي تجرب النسخ التجريبية قبل الإصدار المستقر، فعّل **الإعدادات › حول › الحصول على نسخ تجريبية**.

الإصدار الرسمي الحالي: [v2.5.0](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.0)، والتجريبي: [CarLink Box v2.5.4](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.4). كل النسخ في [صفحة الإصدارات](https://github.com/0nezar0/carlink-releases/releases).

## الجديد

| النسخة | الجديد |
|---|---|
| [CarLink Box v2.5.4](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.4) (تجريبي) | رقم البناء 10209. أولوية USB والقطع في الاتصال التلقائي، وانتظار رجوع USB عند بدء Android Auto، وخصوصية السجل من المصدر، ومتوسط الصور في الثانية للقطع في السجل. التفاصيل في [جديد النسخة التجريبية](#جديد-النسخة-التجريبية-v254). |
| [CarLink Box v2.5.3](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.3) (تجريبي) | رقم البناء 10195. زر «الرئيسية» في نافذة الزر العائم للقطعة، وشاشة القطعة ما تتغطّى عند تشغيل السيارة، والسجل الكامل يحفظ آخر 8000 سطر، وحذف خيار اسم شبكة القطعة. |
| [CarLink Box v2.5.2](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.2) (تجريبي) | رقم البناء 10192. الاسم والأيقونة الجديدة، وتبويب دعم القطع (AutoKit و AI Box)، والزر العائم للقطعة، و«طبّق الآن» لحجم الواجهة، وإصلاحات صورة CarPlay عبر القطعة. |
| [CS75 Plus 2023 v2.5.0](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.0) | الإصدار الرسمي: أزرار المقود في CarPlay و Android Auto، ورجوع الأغنية بعد المكالمة، واتصال ذكي لكل جوال، وتقرير تشخيص كامل. |
| [CS75 Plus 2023 v1.6.6](https://github.com/0nezar0/carlink-releases/releases/tag/v1.6.6) (تجريبي) | مبني على CarLink 1.0.18: شريط التنقّل بالسحب من الحافتين وزر التطبيقات المثبّتة والهامش العلوي لكل السيارات (اختيار مستقل لكل ماركة)، واللمس على الحافة يوصل للتطبيق تحت، والشريط يختفي أثناء CarPlay وAndroid Auto، ونقطة اتصال السيارة تختار IPv4 أو IPv4 مع IPv6 تلقائياً، وتحسين صفحة حول التطبيق والترجمات. |
| [CS75 Plus 2023 v1.6.5](https://github.com/0nezar0/carlink-releases/releases/tag/v1.6.5) | الإصدار العام السابق: الهامش العلوي مطفي افتراضياً لشانجان CS75، وحوار إخفاء شريط الإشعارات عند اختيار السيارة، وقائمة كاملة للتطبيقات، والوضع الداكن والصوت عبر Bluetooth افتراضياً، وبلاغات المشاكل وبريد الدعم لهذه النسخة. ويشمل إصلاح نقطة اتصال السيارة IPv4 فقط من v1.6.4. |
| [CS75 Plus 2023 v1.5](https://github.com/0nezar0/carlink-releases/releases/tag/v1.5) (تجريبي) | إصدار تجريبي يشمل لغات التطبيق وصفحة حالة الاتصال، والتحديث من داخل التطبيق مع خيار النسخ التجريبية. |
| [CS75 Plus 2023 v1.4](https://github.com/0nezar0/carlink-releases/releases/tag/v1.4) (تجريبي) | 11 لغة مع اختيار اللغة من الإعدادات › عام › اللغة · صفحة «حالة الاتصال» المباشرة في الإعدادات › الاتصال والتشخيص. |
| [CS75 Plus 2023 v1.2](https://github.com/0nezar0/carlink-releases/releases/tag/v1.2) | إصدار لاختبار التحديث من داخل التطبيق من v1.1. |
| [CS75 Plus 2023 v1.1](https://github.com/0nezar0/carlink-releases/releases/tag/v1.1) | تحديث من CarLink 1.0.17 للمطوّر F-e-n-y-x: طريقة اتصال «خادم الوحدة الرئيسية» · خفض الموسيقى وقت إرشادات CarPlay · أحجام واجهة أكبر · HEVC لـ CarPlay · زر الهامش العلوي لشانجان · شعار شانجان في CarPlay لشانجان فقط · تحسينات الوضع الخفيف وغيرها. |

## التواصل

للدعم أو الإبلاغ عن مشكلة: [مسائل GitHub](https://github.com/0nezar0/carlink-releases/issues) أو البريد [alhazmi.n.car@gmail.com](mailto:alhazmi.n.car@gmail.com). للمشاكل الأمنية راسل البريد نفسه، ولا تفتح مسألة عامة.

## شكر وتقدير

مبنية على [CarLink](https://github.com/F-e-n-y-x/CarLink) للمطوّر **F-e-n-y-x**، مع شكر خاص له على هذا العمل الرائع، وعلى مشروعَي [DiPlay](https://github.com/shihabal3amri/DiPlay) (CarPlay) و[DiAuto](https://github.com/shihabal3amri/DiAuto) / Open Headunit (Android Auto). الرخص والشكر موجودة داخل التطبيق في «حول CarLink».

## الرخصة

مرخّصة برخصة **GNU AGPL-3.0**، مثل CarLink للمطوّر F-e-n-y-x ([LICENSE](https://github.com/F-e-n-y-x/CarLink/blob/main/LICENSE)).

## العلامات التجارية

شعار شانجان واسمها علامات تجارية مملوكة لشركة Changan Automobile، واستخدامها هنا للتعريف بالسيارة فقط، ولا توجد أي علاقة رسمية مع الشركة. الشعار من [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Changan_icon.svg) (292Jacob، CC BY-SA 4.0).
CarPlay علامة تجارية لـ Apple، و Android Auto علامة تجارية لـ Google.

</div>

---

## English

Install CarLink Box on an **Android car head unit** and connect your phone by cable or wirelessly: an **iPhone gets CarPlay**, an **Android phone gets Android Auto**, detected automatically.

This build is based on [CarLink](https://github.com/F-e-n-y-x/CarLink) by **F-e-n-y-x**. It is meant for **Android car head units in general**, with **dedicated support and tuning for the Changan CS75 Plus 2023 head unit** (Android 9, Allwinner T7): the Changan logo, a top margin so nothing hides under the car's status bar, and picture defaults that suit this screen.

### New in the v2.5.4 test version

The latest test version is [CarLink Box v2.5.4](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.4) (build 10209); its source is on the [`trial/v2.5.4-10209`](https://github.com/0nezar0/CarLink-Changan/tree/trial/v2.5.4-10209) branch. Compared with the official v2.5.0:

**Adapters**
- **AutoKit and AI Box inside the app:** a Box support tab in Settings with a switch for each. AutoKit adapters (such as the Carlinkit CPC200) work without their own app, and Home shows a button to connect the attached box.
- **Floating button for the AutoKit box:** day and night, size, dimmer, Home (the box stays connected) and disconnect.
- **Interface size through AutoKit:** automatic, following the direct connection's size, or pick one and press Apply now; the box returns in about 30 seconds.
- **AutoKit sound:** call and microphone levels of its own, leaving the direct connection's levels alone.
- **Steadier picture:** Improved handling of CarPlay picture freezes when returning to the box and corrupted video. AI Box also has a codec choice (HEVC or H.264) and corrupted-picture handling.

**Connection**
- **Clearer automatic order:** USB, then the car hotspot, then the same Wi-Fi, then Wi-Fi Direct. A method you chose yourself is kept.
- **An attached box comes first:** automatic wireless does not compete with it, and Home no longer covers its picture when the car starts.
- **Wired Android Auto** waits up to 20 seconds for the USB device to come back while starting, instead of failing after 3.5.

**Privacy and diagnostics**
- The log no longer records the car's position, street names, callers, songs or the iPhone's name; other apps can no longer send key presses to the Android Auto screen; and the car's position is saved to storage every 10 minutes or 10 km instead of about every second (all from F-e-n-y-x's CarLink).
- The full log summarizes the last CarPlay and Android Auto session through each box, with average pictures per second for AutoKit sessions and for Android Auto through AI Box.

**Name:** the app is now **CarLink Box** with a new icon; phones still see CarLink.

> **Note:** this is a test version, and some of its changes have not been tried in a car yet. For daily use, install the official [v2.5.0](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.0).

### Features

- **Adapter support (test version):** AutoKit and AI Box through the Box support tab. See [what is new](#new-in-the-v254-test-version).
- **Steering-wheel keys and music after calls:** next, previous, play and pause work in CarPlay and Android Auto, and music resumes after a call or a voice search.
- **CarPlay and Android Auto in one app**, wired or wireless, with automatic phone detection.
- **For Android head units in general, with special Changan CS75 Plus 2023 support:** choose Changan for its logo on CarPlay's back-to-car button and in Settings › Car, plus a 48 px top margin for CarPlay, Android Auto and CarLink. Other cars, or no brand, get the default car icon.
- **Starts with the car:** opens when the screen turns on, reconnects the last phone and tries the path that worked last time first.
- **11 languages in the app:** Arabic, English, Spanish, Portuguese, French, Italian, German, Malay, Turkish, Simplified Chinese and Hungarian. Switch in Settings › General › Language (or follow the system language).
- **Connection status:** Settings › Connection › Connection status (also in Diagnostics). Live figures, refreshed about once a second while connected: connection type and wireless method, phone name, video (resolution, frame rate, codec, decoder, incoming fps, dropped and late frames, decode latency, bitrate), audio, Wi-Fi band, link speed and signal when wireless, session uptime and reconnect count. Anything unavailable is shown as such.
- **In-app updates:** Settings › About › Check for updates, plus an optional automatic check every 6 hours. The APK is saved in Download/CarLink Box (Download/CarLink in v2.5.0 and earlier) and checked (sha256 and signing key) before installing. Turn on **Get test versions** to also be offered pre-releases.
- **Android Auto head unit server**, Lite mode (optional), HEVC for CarPlay with an H.264 fallback, one-tap full reports, and steering-wheel keys.

### Requirements

- **The display:** an Android car head unit. This build includes dedicated tuning for the Changan CS75 Plus 2023 (Android 9, Allwinner T7). No root and no system changes.
- **The phone:** an iPhone (CarPlay) or an Android phone (Android Auto), with a cable, or Bluetooth and Wi-Fi for wireless.

### Install and update

1. Download the APK from the [releases page](https://github.com/0nezar0/carlink-releases/releases). Each release includes a `.sha256` file.
2. Copy it to the head unit and install it (allow installation from outside the store if the unit asks).
3. Later updates can be installed from **Settings › About › Check for updates**.
4. To receive test builds, turn on **Settings › About › Get test versions**.

The current official release is [v2.5.0](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.0), and the test version is [CarLink Box v2.5.4](https://github.com/0nezar0/carlink-releases/releases/tag/v2.5.4). All builds are on the [releases page](https://github.com/0nezar0/carlink-releases/releases).

### Contact

For support or to report a problem, use [GitHub issues](https://github.com/0nezar0/carlink-releases/issues) or email [alhazmi.n.car@gmail.com](mailto:alhazmi.n.car@gmail.com). For a security problem, write to that address privately; do not open a public issue.

### Credits

Based on [CarLink](https://github.com/F-e-n-y-x/CarLink) by **F-e-n-y-x**, with special thanks for this wonderful work, and on the [DiPlay](https://github.com/shihabal3amri/DiPlay) (CarPlay) and [DiAuto](https://github.com/shihabal3amri/DiAuto) / Open Headunit (Android Auto) engines. Licences and credits are in the app under About CarLink.

### License

Licensed under the **GNU AGPL-3.0**, like CarLink by F-e-n-y-x ([LICENSE](https://github.com/F-e-n-y-x/CarLink/blob/main/LICENSE)).

### Trademarks

The Changan name and logo are trademarks of Changan Automobile, used here only to identify the car; there is no official connection with the company. Logo from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Changan_icon.svg) (292Jacob, CC BY-SA 4.0).
CarPlay is a trademark of Apple Inc.; Android Auto is a trademark of Google LLC.

