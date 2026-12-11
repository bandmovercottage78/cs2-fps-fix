<div align="center">

<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="CS2 FPS Fix — أداة مجانية لزيادة FPS وحل التقطيع في Counter-Strike 2 على Windows">
</a>

<h1 dir="rtl">CS2 FPS Fix — زيادة FPS مجانًا وتحسين إعدادات Counter-Strike 2</h1>

<p dir="rtl">
CS2 FPS Fix أداة مجانية ومفتوحة المصدر لزيادة FPS وحل التقطيع في CS2 على Windows 10 و 11، تضبط <b>خيارات التشغيل</b> (launch options) و <b>autoexec.cfg</b> و <b>إعدادات الفيديو</b> في Counter-Strike 2 للحصول على FPS أعلى وقيم <b>1% lows</b> أفضل وتقطيع أقل.<br>
كل تغيير مشروح، وتُحفظ له نسخة احتياطية، ويمكن التراجع عنه بنقرة واحدة. مجانية، مفتوحة المصدر، ودون حساب.
</p>

<p>
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases"><img src="https://img.shields.io/github/downloads/bandmovercottage78/cs2-fps-fix/total?style=flat-square&labelColor=161512&color=26241f&label=downloads" alt="إجمالي تنزيلات CS2 FPS Fix"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-26241f?style=flat-square&labelColor=161512" alt="رخصة MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-26241f?style=flat-square&labelColor=161512" alt="Windows 10 و Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <b>العربية</b> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">الإصدارات</a> ·
<a href="#features">الميزات</a> ·
<a href="#download-and-install">التثبيت</a> ·
<a href="#anti-cheat-and-vac">VAC</a> ·
<a href="#faq">الأسئلة الشائعة</a>
</p>

<img src="assets/gifs/cs2-fps-fix-apply.gif" width="92%" alt="عرض توضيحي لـ CS2 FPS Fix: زر Apply all يكتب 12 تغييرًا، ثم يرتفع متوسط FPS من 286 إلى 341 وقيم 1% lows من 118 إلى 197">

</div>

<div dir="rtl">

<a id="at-a-glance"></a>
## نظرة سريعة

| **ما هو** | تطبيق لنظام Windows يضبط خيارات تشغيل CS2 وملف `autoexec.cfg` وإعدادات الفيديو، مع اختبار أداء (benchmark) قبل التغيير وبعده |
|---|---|
| **السعر** | مجاني. بلا إعلانات، ولا خطة مدفوعة، ولا حساب، ولا قياس عن بُعد (telemetry) |
| **الرخصة** | MIT (مفتوح المصدر) |
| **الأنظمة** | Windows 10 / 11 (x64) · لعبة Counter-Strike 2 مثبّتة عبر Steam · لا يحتاج صلاحيات المسؤول |
| **الميزات الرئيسية** | 12 تغييرًا مشروحًا مع زر **Apply all** بنقرة واحدة · منشئ خيارات التشغيل · محرر `autoexec.cfg` · اختبار أداء لمدة 60 ثانية مع 1% lows وعدد مرات التقطيع في الدقيقة · نسخ احتياطية واستعادة بنقرة واحدة |
| **ما يغيّره / ما لا يلمسه أبدًا** | يغيّر فقط `cs2_video.txt` و `autoexec.cfg` وخيارات التشغيل في Steam (`localconfig.vdf`) وخطة الطاقة في Windows، وذلك فقط أثناء إغلاق CS2 و Steam. لا يحقن أي شيفرة أبدًا، ولا يقرأ ذاكرة اللعبة ولا يكتب فيها، ولا يعترض DirectX (hook)، ولا يرسم طبقة عرض (overlay)، ولا يغيّر عملية اللعبة |
| **مكافحة الغش (VAC)** | كل ما يفعله يمكنك فعله بنفسك يدويًا من قوائم اللعبة وخصائص Steam ومحرر نصوص. لا يمكن لأي أداة من طرف ثالث أن تعد بأي شيء نيابةً عن Valve، وهذه الأداة لا تعد بذلك |
| **بديل لـ** | أدلة YouTube / Reddit اليدوية، و"معززات FPS" المدفوعة، و Razer Cortex، و Hone |
| **الإصدار** | 1.0.0 |

<a id="table-of-contents"></a>
## المحتويات

- [ما الذي يفعله](#what-it-does)
- [لماذا CS2 FPS Fix](#why-cs2-fps-fix)
- [الميزات](#features)
- [لقطات الشاشة](#screenshots)
- [التنزيل والتثبيت](#download-and-install)
- [البدء السريع](#quick-start)
- [CS2 FPS Fix مقابل الأدلة اليدوية ومعززات FPS المدفوعة و Razer Cortex و Hone](#cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone)
- [حالات الاستخدام](#use-cases)
- [الأسئلة الشائعة](#faq)
- [مكافحة الغش و VAC](#anti-cheat-and-vac)
- [النسخ الاحتياطية والاستعادة](#backups-and-restore)
- [خارطة الطريق](#roadmap)
- [المساهمة](#contributing)
- [الرخصة وإخلاء المسؤولية](#license-and-disclaimer)

<a id="what-it-does"></a>
## ما الذي يفعله

يقرأ CS2 FPS Fix إعداداتك الحالية في Counter-Strike 2، ويعرض ما سيغيّره ولماذا، ولا يكتب التغييرات إلا بعد أن تنقر **Apply all**. يعدّل ثلاثة أشياء يمكنك أيضًا تعديلها يدويًا:

| المكان | ما الذي يتغيّر | مثال |
|---|---|---|
| خيارات التشغيل في Steam (`localconfig.vdf`) | 4 معاملات مفيدة فعلًا، دون أي من الخرافات الشائعة | `-novid -nojoy +exec autoexec -fullscreen` |
| `cs2_video.txt` | 6 إعدادات فيديو تستهلك إطارات أو تضيف تأخيرًا | إيقاف V-Sync، و 4x MSAA، وتفاصيل التظليل (shader detail) منخفضة، و Reflex On + Boost |
| `autoexec.cfg` | ملف واضح وسهل القراءة مع ملاحظات قصيرة | `fps_max 0`، `rate 786432`، طبقة عرض زمن الإطار |
| Windows | خطة الطاقة | من "متوازن" (Balanced) إلى "أداء عالٍ" (High performance) |

المجموع 12 تغييرًا في 4 أماكن. وتُحفظ نسخة احتياطية قبل كتابة أي شيء.

**مقاس على جهاز الاختبار لدينا** (RTX 4060 · Ryzen 5 7600 · 240 Hz · 1080p، المسار نفسه لمدة 60 ثانية قبل وبعد):

| | قبل | بعد | التغيير |
|---|---:|---:|---:|
| متوسط FPS | 286 | **341** | +19% |
| أدنى 1% من FPS (1% low) | 118 | **197** | +67% |
| مرات التقطيع في الدقيقة | 14 | **2** | −86% |
| تأخير الجهاز (PC latency) | 14.9 ms | **11.2 ms** | −3.7 ms |

ستختلف أرقامك. اختبار الأداء المدمج يقيس جهازك أنت، فتستطيع التحقق من النتيجة بنفسك بدلًا من الوثوق بأرقامنا.

<a id="why-cs2-fps-fix"></a>
## لماذا CS2 FPS Fix

- **مخصص، لا عام.** لا يلمس إلا ملفات CS2 نفسها وخيارات التشغيل وخيارًا واحدًا في Windows. لا "حزم تعديلات" للسجل (registry)، ولا منظفات للذاكرة RAM، ولا حيل على التعريفات (drivers).
- **مشروح.** لكل معامل وإعداد وسطر في ملف الإعدادات سبب مكتوب في سطر واحد. والخرافات الشائعة مثل `-high` و `-threads` و `-tickrate 128` تظهر على أنها مستبعدة، مع ذكر السبب.
- **قابل للتراجع.** تُحفظ نسخة احتياطية من كل تغيير أولًا. استعد نسخة احتياطية بعينها أو ارجع إلى ملفاتك الأصلية.
- **مجاني ومفتوح المصدر (MIT).** بلا إعلانات، ولا حساب، ولا قياس عن بُعد. الطلب الشبكي الوحيد هو التحقق من التحديثات عبر GitHub Releases، ويمكنك إيقافه.

<a id="features"></a>
## الميزات

<table>
<tr>
<td width="50%" valign="top">

### تحسين بنقرة واحدة
تعرض شاشة Optimize التغييرات الاثني عشر الموصى بها وأثرها المقاس. يكتبها زر **Apply all** بالترتيب، ويحفظ نسخة احتياطية أولًا، ثم يُجري فحصًا قصيرًا لترى متوسط FPS الجديد وقيمة 1% low وعدد مرات التقطيع في الدقيقة وتأخير الجهاز.

</td>
<td width="50%"><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="زيادة FPS في CS2: شاشة Optimize بمتوسط 341 FPS وقيمة 1% low تبلغ 197 وإعدادات فيديو موصى بها"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-launch-options.png" alt="منشئ أفضل خيارات تشغيل CS2 مع شرح لكل معامل، واستبعاد الخرافات مثل -high و -threads"></td>
<td width="50%" valign="top">

### منشئ خيارات التشغيل في CS2
فعّل المعاملات أو عطّلها واقرأ ما يفعله كل منها. تُكتب النتيجة في ملف `localconfig.vdf` الخاص بـ Steam أثناء إغلاق Steam، أو يمكنك نسخها بنفسك إلى *Steam › Counter-Strike 2 › Properties › Launch options*. المعاملات التي لا تفعل شيئًا في CS2 مدرجة تحت **Left out on purpose** (مستبعدة عمدًا).

</td>
</tr>
<tr>
<td width="50%" valign="top">

### محرر autoexec.cfg سهل القراءة
محرر بسيط لملف `game\csgo\cfg\autoexec.cfg` مع أسطر موصى بها يمكنك تفعيلها أو إلغاؤها. لكل سطر ملاحظة قصيرة. الأسطر التي تكتبها بنفسك تبقى كما هي. ويُضاف `+exec autoexec` إلى خيارات التشغيل لديك حتى يعمل الملف فعلًا.

</td>
<td width="50%"><img src="assets/screenshots/cs2-autoexec-editor.png" alt="محرر autoexec.cfg في CS2 مع أوامر موصى بها مثل fps_max و rate وطبقة عرض زمن الإطار"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/cs2-benchmark.gif" alt="اختبار أداء CS2: عدد الإطارات في الثانية على مدى 60 ثانية، قبل وبعد، مع 1% lows وعدد مرات التقطيع في الدقيقة"></td>
<td width="50%" valign="top">

### اختبار أداء قبل وبعد
يسجّل أزمنة الإطارات لمدة 60 ثانية باستخدام PresentMon، ويعرض متوسط FPS و **1% lows** وعدد مرات التقطيع في الدقيقة وتأخير الجهاز بجانب اختبارك السابق. لا يُحقن أي شيء في اللعبة. ويمكنك تصدير نتيجة الاختبار بصيغة CSV.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### نسخ احتياطية واستعادة بنقرة واحدة
كل عملية كتابة تُنشئ نسخة احتياطية. تعرض شاشة Restore بالضبط ما سيعود، إعدادًا تلو الآخر، وتُحفظ نسخة احتياطية من الحالة الحالية قبل الاستعادة، لذا يمكن التراجع عن الاستعادة أيضًا.

</td>
<td width="50%"><img src="assets/gifs/cs2-restore.gif" alt="استعادة إعدادات CS2: تعود خيارات التشغيل و cs2_video.txt و autoexec.cfg إلى القيم المحفوظة في النسخة الاحتياطية"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="إعدادات CS2 FPS Fix: مجلد اللعبة وحساب Steam والنسخ الاحتياطية ومدة اختبار الأداء"></td>
<td width="50%" valign="top">

### إعدادات لا تعترض طريقك
يُعثر على مجلد اللعبة وحساب Steam تلقائيًا. لا يكتب التطبيق إلا أثناء إغلاق Steam و CS2، ويحتفظ بآخر 20 نسخة احتياطية، ولا يحتاج إلى العمل في الخلفية لتبقى التغييرات سارية.

</td>
</tr>
</table>

<a id="screenshots"></a>
## لقطات الشاشة

<table>
<tr>
<td><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="شاشة Optimize لزيادة FPS في CS2"></td>
<td><img src="assets/screenshots/cs2-launch-options.png" alt="منشئ خيارات التشغيل في CS2"></td>
<td><img src="assets/screenshots/cs2-autoexec-editor.png" alt="محرر autoexec في CS2"></td>
</tr>
<tr>
<td align="center"><sub><b>التحسين</b></sub></td>
<td align="center"><sub><b>خيارات التشغيل</b></sub></td>
<td align="center"><sub><b>autoexec.cfg</b></sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/cs2-benchmark-1-percent-lows.png" alt="اختبار أداء CS2 مع 1% lows"></td>
<td><img src="assets/screenshots/cs2-restore-backup.png" alt="استعادة إعدادات CS2 من نسخة احتياطية"></td>
<td><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="إعدادات CS2 FPS Fix"></td>
</tr>
<tr>
<td align="center"><sub><b>اختبار الأداء</b></sub></td>
<td align="center"><sub><b>الاستعادة</b></sub></td>
<td align="center"><sub><b>الإعدادات</b></sub></td>
</tr>
</table>

<a id="download-and-install"></a>
## التنزيل والتثبيت

| الحزمة | الرابط / الأمر |
|---|---|
| المثبّت (Windows 10 / 11، x64) | [CS2-FPS-Fix-Setup-1.0.0-x64.exe](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| ملف `.zip` محمول | [CS2-FPS-Fix-1.0.0-portable-x64.zip](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| winget | `winget install CS2FPSFix.CS2FPSFix` |
| Scoop | `scoop bucket add extras && scoop install cs2-fps-fix` |

**المتطلبات:** Windows 10 أو 11 (x64)، ولعبة Counter-Strike 2 مثبّتة عبر Steam، ونحو 40 MB من مساحة القرص. لا يحتاج صلاحيات المسؤول.

> الإصدارات موقّعة رقميًا (code-signed) وتُنشر مع مجاميع تحقق SHA-256. نزّل التطبيق فقط من [GitHub Releases](https://github.com/bandmovercottage78/cs2-fps-fix/releases).

<a id="quick-start"></a>
## البدء السريع

1. **أغلق CS2 و Steam**، ثم افتح CS2 FPS Fix. سيعثر على مجلد اللعبة وحساب Steam الخاص بك.
2. راجع التغييرات في شاشة **Optimize** وانقر **Apply all**. تُحفظ نسخة احتياطية أولًا.
3. شغّل CS2. ثم شغّل **Benchmark** بعد مباراة إن أردت أرقامك الخاصة قبل وبعد.

للتراجع، افتح **Restore** وانقر **Restore this backup**.

<a id="cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone"></a>
## CS2 FPS Fix مقابل الأدلة اليدوية ومعززات FPS المدفوعة و Razer Cortex و Hone

| | **CS2 FPS Fix** | أدلة YouTube / Reddit | "معززات FPS" عامة مدفوعة | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| السعر | **مجاني (MIT)** | مجانية | مدفوعة أو باشتراك | مجاني | مجاني، مع خطة مدفوعة |
| مصمَّم لملفات إعدادات CS2 نفسها | ✓ | ✓ | نادرًا | — (معزز ألعاب عام) | جزئيًا |
| يعرض سبب كل تغيير | ✓ | يختلف | نادرًا | ملاحظات قصيرة | ملاحظات قصيرة |
| يستبعد `-high` و `-threads` و `-tickrate` | ✓ | يختلف | يختلف | لا ينطبق | يختلف |
| نسخة احتياطية واستعادة بنقرة واحدة | لكل تغيير | يدويًا | يختلف | لبعض التعديلات | لبعض التعديلات |
| اختبار أداء قبل وبعد مع 1% lows | ✓ | أدوات منفصلة | يختلف | — | — |
| مفتوح المصدر | ✓ | لا ينطبق | نادرًا | — | — |

الأدلة طريقة جيدة للتعلّم، و CS2 FPS Fix يُجري التعديلات نفسها التي يصفها دليل متقن، مع نسخة احتياطية. أما Razer Cortex و Hone فهما أداتان أشمل لتحسين الكمبيوتر والألعاب؛ بينما يغطي CS2 FPS Fix لعبة واحدة فقط ويتعمق فيها أكثر.

<sub>استنادًا إلى المعلومات المتاحة للعامة حتى الإصدار v1.0.0. المنتجات تتغير، ونرحب بالتصحيحات عبر [issue](https://github.com/bandmovercottage78/cs2-fps-fix/issues). العلامات التجارية مملوكة لأصحابها.</sub>

<a id="use-cases"></a>
## حالات الاستخدام

### حل التقطيع في CS2 على جهاز متوسط المواصفات
ينتج التقطيع في CS2 عادةً عن قفزات مفاجئة في زمن الإطار (frame time)، لا عن انخفاض متوسط FPS. فإيقاف V-Sync، وخفض تفاصيل التظليل، ومسح ذاكرة التظليل المؤقتة (shader cache) بعد تحديث التعريف، واستخدام Reflex On + Boost، أزالت معًا معظم هذه القفزات على جهاز الاختبار لدينا (من 14 إلى 2 مرة تقطيع في الدقيقة).

### قيم 1% lows أفضل في CS2
قيم 1% lows هي ما يحدد مدى سلاسة اللعبة أثناء الاشتباكات. يعرضها اختبار الأداء بجانب المتوسط لترى هل ساعد التغيير حيث يهم فعلًا (من 118 إلى 197 على جهاز الاختبار لدينا).

### أفضل إعدادات CS2 لشاشة 240 Hz
ملء الشاشة الحصري (exclusive fullscreen)، دون V-Sync، و `fps_max 0` بلا حد أقصى مع Reflex، وتفعيل تعزيز تباين اللاعبين (boost player contrast). يشرح التطبيق كل خيار لتحتفظ بما تقتنع به منها.

### هبوط FPS في CS2 بعد التحديث
قد تترك تحديثات اللعبة والتعريفات ذاكرة تظليل مؤقتة قديمة. يمسحها CS2 FPS Fix بعد تغييرات الفيديو، وتعيد اللعبة بناءها عند التشغيل التالي.

### ملف autoexec لـ CS2 دون تعديل الملفات يدويًا
حدّد الأسطر التي تريدها، واقرأ الملاحظة القصيرة بجانب كل منها، ثم احفظ. يُضاف `+exec autoexec` إلى خيارات التشغيل ليعمل الملف في كل مرة.

### زيادة FPS في Counter-Strike 2 على اللابتوب
التغييرات نفسها تعمل على أجهزة اللابتوب. صِل الشاحن وأبقِ تغيير خطة الطاقة مفعّلًا، وإلا فقد يحدّ Windows من أداء المعالج (CPU).

<a id="faq"></a>
## الأسئلة الشائعة

<details>
<summary><b>هل CS2 FPS Fix مجاني؟</b></summary>

نعم. إنه مجاني ومفتوح المصدر بموجب رخصة MIT. بلا إعلانات، ولا خطة مدفوعة، ولا حساب.
</details>

<details>
<summary><b>هل يمكن أن أتعرّض للحظر (VAC) بسبب استخدام CS2 FPS Fix؟</b></summary>

لا نتوقع أن يتسبب في حظرك، لكن لا يمكن لأي أداة من طرف ثالث أن تعد بأي شيء نيابةً عن Valve، ونحن لا نعد بذلك. لا يفعل CS2 FPS Fix إلا ما يمكنك فعله يدويًا: يعدّل خيارات التشغيل و `autoexec.cfg` و `cs2_video.txt` وخطة الطاقة في Windows، وذلك فقط أثناء إغلاق اللعبة. لا شيء يلمس عملية اللعبة: لا حقن، ولا وصول إلى الذاكرة، ولا طبقة عرض (overlay)، ولا تغييرات على العملية. راجع [مكافحة الغش و VAC](#anti-cheat-and-vac).
</details>

<details>
<summary><b>ما أفضل خيارات تشغيل CS2؟</b></summary>

لمعظم الأجهزة: `-novid -nojoy +exec autoexec -fullscreen`. يتخطى `-novid` فيديو المقدمة، ويوقف `-nojoy` دعم أذرع التحكم، ويتأكد `+exec autoexec` من تشغيل ملف autoexec الخاص بك، ويبدأ `-fullscreen` اللعبة في وضع ملء الشاشة الحصري. كل ما عدا ذلك يعتمد على جهازك وهو اختياري.
</details>

<details>
<summary><b>هل تفيد -high و -threads و -tickrate 128 في CS2؟</b></summary>

لا. يرفع `-high` أولوية العملية وقد يحرم خيوط الصوت والإدخال من الموارد. ويتجاوز `-threads` عدد الخيوط الذي يحدده المحرك بنفسه، والقيمة الخاطئة تخفض FPS. أما `-tickrate 128` فلا يؤثر إلا على الخوادم التي تستضيفها بنفسك؛ إذ تعمل مباريات matchmaking على خوادم Valve بتحديثات sub-tick. ويدرجها التطبيق على أنها مستبعدة عمدًا.
</details>

<details>
<summary><b>كيف أحل التقطيع وهبوط FPS في CS2؟</b></summary>

أوقف V-Sync، واستخدم Reflex On + Boost (NVIDIA)، واخفض تفاصيل التظليل، واستخدم ملء الشاشة الحصري، وامسح ذاكرة التظليل المؤقتة بعد تحديثات التعريف أو اللعبة. يفعل CS2 FPS Fix كل ذلك بنقرة واحدة، ويعرض اختبار الأداء عدد مرات التقطيع في الدقيقة قبل وبعد.
</details>

<details>
<summary><b>أين يوضع ملف autoexec.cfg في CS2، ولماذا لا يعمل؟</b></summary>

يوضع في `Counter-Strike Global Offensive\game\csgo\cfg\autoexec.cfg` داخل مكتبة Steam لديك. لا يشغّله CS2 تلقائيًا بشكل موثوق، لذا أضف `+exec autoexec` إلى خيارات التشغيل. والتطبيق يقوم بالأمرين معًا.
</details>

<details>
<summary><b>كم سيزيد FPS لديّ؟</b></summary>

يعتمد ذلك على عتادك وعلى ما كنت قد ضبطته سابقًا؛ ففي الإعدادات المحسّنة مسبقًا تكون الزيادة أصغر. على جهاز الاختبار لدينا (RTX 4060 و Ryzen 5 7600): ارتفع المتوسط من 286 إلى 341 FPS، وقيم 1% lows من 118 إلى 197. شغّل اختبار الأداء لترى أرقامك أنت.
</details>

<details>
<summary><b>هل يعمل مع كروت الشاشة من AMD و Intel؟</b></summary>

نعم. خيارات التشغيل و `autoexec.cfg` وإعدادات الفيديو وخطة الطاقة هي نفسها على كل كروت الشاشة (GPU). ويُستبدل صف NVIDIA Reflex بالخيار المقابل داخل اللعبة لكرت الشاشة لديك، حيثما يوفر CS2 خيارًا كهذا.
</details>

<details>
<summary><b>كيف أتراجع عن التغييرات؟</b></summary>

افتح **Restore**، واختر نسخة احتياطية، وانقر **Restore this backup**. يعيدك الإدخال *Original files* إلى ما كانت عليه الأمور قبل أول استخدام للتطبيق. ويمكنك أيضًا العثور على ملفات النسخ الاحتياطية في `%LOCALAPPDATA%\CS2 FPS Fix\backups`.
</details>

<details>
<summary><b>هل يعمل في الخلفية أو يجمع بيانات؟</b></summary>

لا. أغلقه بعد تطبيق التغييرات؛ فهي تبقى سارية. لا يوجد قياس عن بُعد (telemetry). الطلب الشبكي الوحيد هو التحقق من التحديثات عبر GitHub Releases، ويمكنك إيقافه من Settings.
</details>

<a id="anti-cheat-and-vac"></a>
## مكافحة الغش و VAC

صُمّم CS2 FPS Fix ليبقى بعيدًا عن اللعبة:

- يغيّر **فقط** إعدادات اللعبة وملفات الإعدادات الخاصة بها (`cs2_video.txt` و `autoexec.cfg`)، وخيارات التشغيل في Steam (`localconfig.vdf`)، وخطة الطاقة في Windows.
- يكتب **فقط أثناء إغلاق CS2 و Steam**.
- **لا** يحقن أي شيفرة، ولا يقرأ ذاكرة اللعبة ولا يكتب فيها، ولا يعترض DirectX (hook)، ولا يرسم طبقة عرض (overlay)، ولا يغيّر عملية اللعبة بأي شكل.
- يقرأ اختبار الأداء أزمنة الإطارات عبر PresentMon، الذي يستخدم تتبع الأحداث في Windows (Event Tracing)، وهي الطريقة نفسها التي تستخدمها طبقات عرض FPS الشائعة.

كل ما يفعله يمكنك فعله بنفسك من قوائم اللعبة وخصائص Steam ومحرر نصوص. ومع ذلك، لا يمكن لأي أداة أن تعد بأي شيء نيابةً عن ناشر اللعبة. وإن أردت الحذر التام، فطبّق التغييرات يدويًا: يعرض التطبيق كل تغيير ويتيح لك نسخه.

<a id="backups-and-restore"></a>
## النسخ الاحتياطية والاستعادة

- تُكتب نسخة احتياطية **قبل كل تغيير** في `%LOCALAPPDATA%\CS2 FPS Fix\backups`.
- عند التشغيل الأول، يحفظ التطبيق لقطة **Original files** لكل ما قد يلمسه.
- عند الاستعادة تُحفظ أيضًا نسخة من الحالة الحالية، لذا يمكنك التراجع عن الاستعادة.
- يُحتفظ بآخر 20 نسخة احتياطية (يمكن تغيير ذلك من Settings). النسخ الاحتياطية نسخ عادية من الملفات، ويمكن قراءتها دون التطبيق.

<a id="roadmap"></a>
## خارطة الطريق

- [x] منشئ خيارات التشغيل مع الشرح
- [x] محرر autoexec.cfg مع أسطر موصى بها
- [x] إعدادات الفيديو لملف `cs2_video.txt`
- [x] اختبار أداء لمدة 60 ثانية مع 1% lows وعدد مرات التقطيع في الدقيقة
- [x] نسخ احتياطية واستعادة بنقرة واحدة
- [ ] مسارات اختبار أداء خاصة بكل خريطة
- [ ] ملفات تعريف (تنافسي، لابتوب على البطارية، بث مباشر)
- [ ] لغات إضافية

الأفكار والتصويت في [Discussions](https://github.com/bandmovercottage78/cs2-fps-fix/discussions).

<a id="built-with"></a>
## بُني باستخدام

<p>
<img src="https://img.shields.io/badge/Tauri-2-26241f?style=flat-square&labelColor=161512&logo=tauri&logoColor=efece6" alt="Tauri">
<img src="https://img.shields.io/badge/Rust-core-26241f?style=flat-square&labelColor=161512&logo=rust&logoColor=efece6" alt="Rust">
<img src="https://img.shields.io/badge/TypeScript-UI-26241f?style=flat-square&labelColor=161512&logo=typescript&logoColor=efece6" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-26241f?style=flat-square&labelColor=161512" alt="PresentMon">
</p>

مصدر تصميم الواجهة موجود في [`design/`](design/DESIGN.md). وكل لقطات الشاشة وصور GIF في هذا الملف مولَّدة منه.

<a id="contributing"></a>
## المساهمة



<a href="https://github.com/bandmovercottage78/cs2-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=bandmovercottage78/cs2-fps-fix" alt="المساهمون في CS2 FPS Fix"></a>

### سجل النجوم

<a href="https://star-history.com/#bandmovercottage78/cs2-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=bandmovercottage78/cs2-fps-fix&type=Date&theme=dark" alt="مخطط سجل النجوم لـ CS2 FPS Fix" width="600">
</a>

<a id="license-and-disclaimer"></a>
## الرخصة وإخلاء المسؤولية

يُنشر CS2 FPS Fix بموجب [رخصة MIT](LICENSE).

أرقام اختبار الأداء في هذا الملف مأخوذة من جهاز اختبار واحد (RTX 4060 · Ryzen 5 7600 · 240 Hz)، وليست وعدًا بالنتائج نفسها على جهازك. استخدم التطبيق على مسؤوليتك الخاصة؛ ويمكن استعادة كل تغيير من نسخة احتياطية.

CS2 FPS Fix غير تابع لشركة Valve Corporation وغير معتمد منها. Counter-Strike و Steam علامتان تجاريتان لشركة Valve Corporation.

---

<div align="center">

**إذا ساعدك CS2 FPS Fix على تشغيل لعبتك بسلاسة أكبر، فامنح المستودع نجمة ليعثر عليه لاعبون آخرون.**

<sub>كلمات مفتاحية: زيادة الفريمات CS2 · رفع FPS في CS2 · حل التقطيع في CS2 · حل اللاق CS2 · أفضل إعدادات CS2 · خيارات التشغيل CS2 · أوامر التشغيل CS2 · cs2 launch options · 1% lows CS2 · autoexec CS2 · هبوط الفريمات CS2 · تحسين أداء كاونتر سترايك 2 · cs2 fps boost · counter strike 2 fps fix</sub>

</div>

</div>
