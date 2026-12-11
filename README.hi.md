<div align="center">

<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="CS2 FPS Fix — Windows पर Counter-Strike 2 के लिए फ्री CS2 FPS boost और stutter fix">
</a>

<h1>CS2 FPS Fix — Counter-Strike 2 के लिए फ्री FPS boost &amp; settings optimizer</h1>

<p>
CS2 FPS Fix, Windows 10 और 11 के लिए एक फ्री, ओपन-सोर्स CS2 FPS booster और stutter fix है, जो ज़्यादा FPS, बेहतर <b>1% lows</b> और कम stutter के लिए Counter-Strike 2 के <b>launch options</b>, <b>autoexec.cfg</b> और <b>video settings</b> सेट करता है।<br>
हर बदलाव की वजह बताई जाती है, पहले उसका backup लिया जाता है और उसे एक क्लिक में undo किया जा सकता है। फ्री, ओपन सोर्स, कोई अकाउंट नहीं।
</p>

<p>
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases"><img src="https://img.shields.io/github/downloads/bandmovercottage78/cs2-fps-fix/total?style=flat-square&labelColor=161512&color=26241f&label=downloads" alt="CS2 FPS Fix के कुल downloads"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-26241f?style=flat-square&labelColor=161512" alt="MIT लाइसेंस"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-26241f?style=flat-square&labelColor=161512" alt="Windows 10 और Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <b>हिन्दी</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">रिलीज़</a> ·
<a href="#features">फ़ीचर्स</a> ·
<a href="#download-and-install">इंस्टॉल</a> ·
<a href="#anti-cheat-and-vac">VAC</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/cs2-fps-fix-apply.gif" width="92%" alt="CS2 FPS Fix डेमो: Apply all 12 बदलाव लिखता है, फिर average FPS 286 से 341 और 1% lows 118 से 197 हो जाते हैं">

</div>

<a id="at-a-glance"></a>
## एक नज़र में

| **यह क्या है** | Windows ऐप जो CS2 के launch options, `autoexec.cfg` और video settings सेट करता है, साथ में before / after benchmark |
|---|---|
| **कीमत** | फ्री। कोई ads नहीं, कोई paid plan नहीं, कोई अकाउंट नहीं, कोई telemetry नहीं |
| **लाइसेंस** | MIT (ओपन सोर्स) |
| **प्लेटफ़ॉर्म** | Windows 10 / 11 (x64) · Steam से इंस्टॉल किया हुआ Counter-Strike 2 · admin rights की ज़रूरत नहीं |
| **मुख्य फ़ीचर्स** | वजह के साथ 12 बदलाव, एक क्लिक में **Apply all** · launch options builder · `autoexec.cfg` editor · 1% lows और प्रति मिनट stutters के साथ 60 s का benchmark · backups और एक क्लिक में restore |
| **क्या बदलता है / क्या कभी नहीं छूता** | सिर्फ़ `cs2_video.txt`, `autoexec.cfg`, Steam launch options (`localconfig.vdf`) और Windows power plan बदलता है, और वो भी सिर्फ़ तब जब CS2 और Steam बंद हों। कभी कोड inject नहीं करता, गेम की memory न पढ़ता है न लिखता है, DirectX को hook नहीं करता, कोई overlay नहीं दिखाता और गेम के process में कोई बदलाव नहीं करता |
| **Anti-cheat (VAC)** | यह जो कुछ भी करता है, वो आप खुद गेम के menus, Steam properties और एक text editor में हाथ से कर सकते हैं। कोई भी थर्ड-पार्टी टूल Valve की ओर से कोई वादा नहीं कर सकता, और यह टूल भी नहीं करता |
| **इनका विकल्प** | YouTube / Reddit की manual guides, paid "FPS boosters", Razer Cortex, Hone |
| **वर्ज़न** | 1.0.0 |

<a id="table-of-contents"></a>
## विषय-सूची

- [यह क्या करता है](#what-it-does)
- [CS2 FPS Fix ही क्यों](#why-cs2-fps-fix)
- [फ़ीचर्स](#features)
- [स्क्रीनशॉट्स](#screenshots)
- [Download और install](#download-and-install)
- [जल्दी शुरू करें](#quick-start)
- [CS2 FPS Fix बनाम manual guides, paid FPS boosters, Razer Cortex और Hone](#cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone)
- [इस्तेमाल के उदाहरण](#use-cases)
- [FAQ (अक्सर पूछे जाने वाले सवाल)](#faq)
- [Anti-cheat और VAC](#anti-cheat-and-vac)
- [Backups और restore](#backups-and-restore)
- [रोडमैप](#roadmap)
- [योगदान करें](#contributing)
- [लाइसेंस और डिस्क्लेमर](#license-and-disclaimer)

<a id="what-it-does"></a>
## यह क्या करता है

CS2 FPS Fix आपका मौजूदा Counter-Strike 2 setup पढ़ता है, दिखाता है कि वह क्या बदलेगा और क्यों, और बदलाव तभी लिखता है जब आप **Apply all** पर क्लिक करते हैं। यह वही चीज़ें edit करता है जिन्हें आप खुद भी हाथ से edit कर सकते हैं:

| कहाँ | क्या बदलता है | उदाहरण |
|---|---|---|
| Steam launch options (`localconfig.vdf`) | 4 flags जो सच में मदद करते हैं, कोई myth नहीं | `-novid -nojoy +exec autoexec -fullscreen` |
| `cs2_video.txt` | 6 video settings जो frames खाती हैं या latency बढ़ाती हैं | V-Sync off, 4x MSAA, shader detail low, Reflex On + Boost |
| `autoexec.cfg` | छोटे-छोटे नोट्स वाली एक आसानी से पढ़ी जा सकने वाली file | `fps_max 0`, `rate 786432`, frame-time overlay |
| Windows | Power plan | Balanced → High performance |

यानी 4 जगहों पर 12 बदलाव। कुछ भी लिखने से पहले एक backup save किया जाता है।

**हमारे टेस्ट PC पर मापा गया** (RTX 4060 · Ryzen 5 7600 · 240 Hz · 1080p, पहले और बाद में वही 60 s का route):

| | पहले | बाद में | बदलाव |
|---|---:|---:|---:|
| Average FPS | 286 | **341** | +19% |
| 1% low FPS | 118 | **197** | +67% |
| प्रति मिनट stutters | 14 | **2** | −86% |
| PC latency | 14.9 ms | **11.2 ms** | −3.7 ms |

आपके नंबर अलग होंगे। Built-in benchmark आपके अपने PC को मापता है, इसलिए हमारे नंबरों पर भरोसा करने के बजाय आप खुद नतीजा जाँच सकते हैं।

<a id="why-cs2-fps-fix"></a>
## CS2 FPS Fix ही क्यों

- **खास CS2 के लिए, generic नहीं।** यह सिर्फ़ CS2 की अपनी files, launch options और Windows की एक option को छूता है। कोई registry "tweak packs" नहीं, कोई RAM cleaner नहीं, कोई driver hack नहीं।
- **हर चीज़ की वजह।** हर flag, setting और config line की एक लाइन में वजह दी गई है। `-high`, `-threads` और `-tickrate 128` जैसे मशहूर myths को वजह के साथ "छोड़ा गया" दिखाया जाता है।
- **वापस लिया जा सकता है।** हर बदलाव से पहले उसका backup लिया जाता है। कोई एक backup restore करें या अपनी original files पर वापस जाएँ।
- **फ्री और ओपन सोर्स (MIT)।** कोई ads नहीं, कोई अकाउंट नहीं, कोई telemetry नहीं। एकमात्र network request GitHub Releases पर update check है, और आप उसे बंद कर सकते हैं।

<a id="features"></a>
## फ़ीचर्स

<table>
<tr>
<td width="50%" valign="top">

### एक क्लिक में optimize
Optimize स्क्रीन 12 recommended बदलाव और उनका मापा गया असर दिखाती है। **Apply all** उन्हें क्रम से लिखता है, पहले backup save करता है, और एक छोटा check चलाता है ताकि आप नया average FPS, 1% low, प्रति मिनट stutters और PC latency देख सकें।

</td>
<td width="50%"><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="CS2 FPS boost: Optimize स्क्रीन, average FPS 341, 1% low 197 और recommended video settings के साथ"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-launch-options.png" alt="Best CS2 launch options builder, हर flag की वजह के साथ और -high व -threads जैसे myths छोड़े हुए"></td>
<td width="50%" valign="top">

### CS2 launch options बिल्डर
Flags को on और off करें और पढ़ें कि हर flag क्या करता है। नतीजा Steam बंद होने पर Steam की `localconfig.vdf` में लिखा जाता है, या आप उसे खुद *Steam › Counter-Strike 2 › Properties › Launch options* में copy कर सकते हैं। जो flags CS2 में कुछ नहीं करते, वे **Left out on purpose** के नीचे दिखाए जाते हैं।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### आसानी से पढ़ने लायक autoexec.cfg editor
`game\csgo\cfg\autoexec.cfg` के लिए एक सीधा-सादा editor, जिसमें recommended lines हैं जिन्हें आप tick करके on या off कर सकते हैं। हर line के साथ एक छोटा नोट है। आपकी खुद लिखी lines बनी रहती हैं। आपके launch options में `+exec autoexec` जोड़ा जाता है ताकि file सच में चले।

</td>
<td width="50%"><img src="assets/screenshots/cs2-autoexec-editor.png" alt="CS2 autoexec.cfg editor, fps_max, rate और frame time overlay जैसी recommended commands के साथ"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/cs2-benchmark.gif" alt="CS2 benchmark: 60 सेकंड तक frames per second, पहले और बाद में, 1% lows और प्रति मिनट stutters के साथ"></td>
<td width="50%" valign="top">

### Before और after benchmark
PresentMon से 60 s के frame times रिकॉर्ड करता है और आपके पिछले run के बगल में average FPS, **1% lows**, प्रति मिनट stutters और PC latency दिखाता है। गेम में कुछ भी inject नहीं किया जाता। Run को CSV में export करें।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Backups और एक क्लिक में restore
हर write से एक backup बनता है। Restore स्क्रीन setting-दर-setting ठीक-ठीक दिखाती है कि क्या वापस आएगा, और restore करने से पहले मौजूदा state का भी backup लिया जाता है, यानी restore को भी undo किया जा सकता है।

</td>
<td width="50%"><img src="assets/gifs/cs2-restore.gif" alt="CS2 settings restore करें: launch options, cs2_video.txt और autoexec.cfg backup वाली values पर लौट आते हैं"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="CS2 FPS Fix settings: game folder, Steam अकाउंट, backups और benchmark की लंबाई"></td>
<td width="50%" valign="top">

### Settings जो बीच में नहीं आतीं
Game folder और Steam अकाउंट अपने-आप मिल जाते हैं। ऐप सिर्फ़ तब लिखता है जब Steam और CS2 बंद हों, आखिरी 20 backups रखता है, और बदलाव बनाए रखने के लिए इसे background में चलने की ज़रूरत नहीं होती।

</td>
</tr>
</table>

<a id="screenshots"></a>
## स्क्रीनशॉट्स

<table>
<tr>
<td><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="CS2 FPS boost की optimize स्क्रीन"></td>
<td><img src="assets/screenshots/cs2-launch-options.png" alt="CS2 launch options builder"></td>
<td><img src="assets/screenshots/cs2-autoexec-editor.png" alt="CS2 autoexec editor"></td>
</tr>
<tr>
<td align="center"><sub><b>Optimize</b></sub></td>
<td align="center"><sub><b>Launch options</b></sub></td>
<td align="center"><sub><b>autoexec.cfg</b></sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/cs2-benchmark-1-percent-lows.png" alt="1% lows के साथ CS2 benchmark"></td>
<td><img src="assets/screenshots/cs2-restore-backup.png" alt="Backup से CS2 settings restore करें"></td>
<td><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="CS2 FPS Fix की settings"></td>
</tr>
<tr>
<td align="center"><sub><b>Benchmark</b></sub></td>
<td align="center"><sub><b>Restore</b></sub></td>
<td align="center"><sub><b>Settings</b></sub></td>
</tr>
</table>

<a id="download-and-install"></a>
## Download और install

| पैकेज | लिंक / command |
|---|---|
| Installer (Windows 10 / 11, x64) | [CS2-FPS-Fix-Setup-1.0.0-x64.exe](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| Portable `.zip` | [CS2-FPS-Fix-1.0.0-portable-x64.zip](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| winget | `winget install CS2FPSFix.CS2FPSFix` |
| Scoop | `scoop bucket add extras && scoop install cs2-fps-fix` |

**ज़रूरतें:** Windows 10 या 11 (x64), Steam से इंस्टॉल किया हुआ Counter-Strike 2, और लगभग 40 MB disk space। Admin rights की ज़रूरत नहीं।

> Releases code-signed होते हैं और SHA-256 checksums के साथ publish किए जाते हैं। सिर्फ़ [GitHub Releases](https://github.com/bandmovercottage78/cs2-fps-fix/releases) से ही download करें।

<a id="quick-start"></a>
## जल्दी शुरू करें

1. **CS2 और Steam बंद करें**, फिर CS2 FPS Fix खोलें। यह game folder और आपका Steam अकाउंट खुद ढूँढ लेता है।
2. **Optimize** पर बदलाव देखें और **Apply all** पर क्लिक करें। पहले एक backup save होता है।
3. CS2 शुरू करें। अगर आपको अपने खुद के before और after नंबर चाहिए, तो एक match के बाद **Benchmark** चलाएँ।

Undo करने के लिए **Restore** खोलें और **Restore this backup** पर क्लिक करें।

<a id="cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone"></a>
## CS2 FPS Fix बनाम manual guides, paid FPS boosters, Razer Cortex और Hone

| | **CS2 FPS Fix** | YouTube / Reddit guides | आम paid "FPS boosters" | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| कीमत | **फ्री (MIT)** | फ्री | Paid या subscription | फ्री | फ्री, साथ में paid plan |
| CS2 की अपनी config files के लिए बना | ✓ | ✓ | शायद ही कभी | — (general game booster) | कुछ हद तक |
| हर बदलाव की वजह दिखाता है | ✓ | अलग-अलग | शायद ही कभी | छोटे नोट्स | छोटे नोट्स |
| `-high`, `-threads`, `-tickrate` को छोड़ देता है | ✓ | अलग-अलग | अलग-अलग | n/a | अलग-अलग |
| Backup और एक क्लिक में restore | हर बदलाव | हाथ से | अलग-अलग | कुछ tweaks | कुछ tweaks |
| 1% lows के साथ before / after benchmark | ✓ | अलग tools | अलग-अलग | — | — |
| ओपन सोर्स | ✓ | n/a | शायद ही कभी | — | — |

Guides सीखने का अच्छा तरीका हैं, और CS2 FPS Fix वही edits करता है जो एक सावधानी से लिखी guide बताती है, बस backup के साथ। Razer Cortex और Hone बड़े दायरे वाले PC और game optimizers हैं; CS2 FPS Fix सिर्फ़ एक गेम को कवर करता है और उसमें ज़्यादा गहराई तक जाता है।

<sub>v1.0.0 के समय की सार्वजनिक जानकारी पर आधारित। Products बदलते रहते हैं; सुधार के लिए [issue](https://github.com/bandmovercottage78/cs2-fps-fix/issues) खोलें, स्वागत है। Trademarks उनके मालिकों के हैं।</sub>

<a id="use-cases"></a>
## इस्तेमाल के उदाहरण

### Mid-range PC पर CS2 stutter fix
CS2 में stutter आमतौर पर frame-time spikes से आता है, कम average FPS से नहीं। V-Sync बंद करने, shader detail कम करने, driver update के बाद shader cache साफ़ करने और Reflex On + Boost इस्तेमाल करने से हमारे टेस्ट PC पर ज़्यादातर spikes हट गए (प्रति मिनट 14 → 2 stutters)।

### CS2 में बेहतर 1% lows
1% lows तय करते हैं कि fights के दौरान गेम कितना smooth लगता है। Benchmark इन्हें average के बगल में दिखाता है, ताकि आप देख सकें कि किसी बदलाव ने वहाँ मदद की या नहीं जहाँ सबसे ज़्यादा ज़रूरत है (हमारे टेस्ट PC पर 118 → 197)।

### 240 Hz मॉनिटर के लिए CS2 की best settings
Exclusive fullscreen, V-Sync नहीं, Reflex के साथ बिना cap वाला `fps_max 0`, और boost player contrast on। ऐप हर choice की वजह बताता है, ताकि आप सिर्फ़ वही रखें जिनसे आप सहमत हैं।

### Update के बाद CS2 में FPS drop
गेम और driver updates के बाद पुराना shader cache पड़ा रह सकता है। CS2 FPS Fix video बदलावों के बाद उसे साफ़ कर देता है और अगली बार शुरू होने पर गेम उसे फिर से बना लेता है।

### Files को हाथ से edit किए बिना CS2 autoexec
जो lines चाहिए उन्हें tick करें, हर line के बगल का छोटा नोट पढ़ें और save करें। Launch options में `+exec autoexec` जोड़ा जाता है ताकि file हर बार चले।

### Laptops के लिए Counter-Strike 2 FPS fix
यही बदलाव laptops पर भी काम करते हैं। Charger लगाकर रखें और power plan वाला बदलाव on रखें, वरना Windows CPU को limit कर सकता है।

<a id="faq"></a>
## FAQ (अक्सर पूछे जाने वाले सवाल)

<details>
<summary><b>क्या CS2 FPS Fix फ्री है?</b></summary>

हाँ। यह MIT लाइसेंस के तहत फ्री और ओपन सोर्स है। कोई ads नहीं, कोई paid plan नहीं, कोई अकाउंट नहीं।
</details>

<details>
<summary><b>क्या CS2 FPS Fix इस्तेमाल करने से मुझे (VAC) बैन मिल सकता है?</b></summary>

हमें उम्मीद नहीं है कि इससे आपको बैन मिलेगा, लेकिन कोई भी थर्ड-पार्टी टूल Valve की ओर से कोई वादा नहीं कर सकता, और हम भी नहीं करते। CS2 FPS Fix सिर्फ़ वही करता है जो आप खुद हाथ से कर सकते हैं: यह launch options, `autoexec.cfg`, `cs2_video.txt` और Windows power plan को edit करता है, और वो भी सिर्फ़ तब जब गेम बंद हो। गेम के process को कुछ भी नहीं छूता: कोई injection नहीं, कोई memory access नहीं, कोई overlay नहीं, process में कोई बदलाव नहीं। देखें [Anti-cheat और VAC](#anti-cheat-and-vac)।
</details>

<details>
<summary><b>CS2 के best launch options कौन-से हैं?</b></summary>

ज़्यादातर PCs के लिए: `-novid -nojoy +exec autoexec -fullscreen`। `-novid` intro video skip करता है, `-nojoy` controller support बंद करता है, `+exec autoexec` पक्का करता है कि आपका autoexec चले, और `-fullscreen` गेम को exclusive fullscreen में शुरू करता है। बाकी सब आपके PC पर निर्भर है और optional है।
</details>

<details>
<summary><b>क्या -high, -threads और -tickrate 128 से CS2 में फ़ायदा होता है?</b></summary>

नहीं। `-high` process priority बढ़ाता है और audio व input threads को resources से वंचित कर सकता है। `-threads` engine के अपने thread count को override करता है, और गलत value से FPS कम हो जाते हैं। `-tickrate 128` सिर्फ़ उन servers पर असर डालता है जिन्हें आप खुद host करते हैं; matchmaking Valve के servers पर sub-tick updates के साथ चलता है। ऐप इन्हें जानबूझकर छोड़े गए flags के रूप में दिखाता है।
</details>

<details>
<summary><b>CS2 में stutter और FPS drop कैसे ठीक करें?</b></summary>

V-Sync बंद करें, Reflex On + Boost (NVIDIA) इस्तेमाल करें, shader detail कम करें, exclusive fullscreen इस्तेमाल करें और driver या game updates के बाद shader cache साफ़ करें। CS2 FPS Fix यह सब एक क्लिक में करता है और benchmark पहले और बाद के प्रति मिनट stutters दिखाता है।
</details>

<details>
<summary><b>CS2 की autoexec.cfg कहाँ रखी जाती है, और वह चलती क्यों नहीं?</b></summary>

यह आपकी Steam library के अंदर `Counter-Strike Global Offensive\game\csgo\cfg\autoexec.cfg` में जाती है। CS2 इसे हमेशा अपने-आप भरोसेमंद तरीके से नहीं चलाता, इसलिए अपने launch options में `+exec autoexec` जोड़ें। ऐप ये दोनों काम करता है।
</details>

<details>
<summary><b>मेरे FPS कितने बढ़ेंगे?</b></summary>

यह आपके hardware पर और इस पर निर्भर है कि पहले क्या सेट था; पहले से tuned setup पर फ़ायदा कम होता है। हमारे RTX 4060 और Ryzen 5 7600 वाले टेस्ट PC पर: average 286 → 341 FPS, 1% lows 118 → 197। अपने खुद के नंबर देखने के लिए benchmark चलाएँ।
</details>

<details>
<summary><b>क्या यह AMD और Intel graphics cards के साथ काम करता है?</b></summary>

हाँ। Launch options, `autoexec.cfg`, video settings और power plan हर GPU पर एक जैसे हैं। जहाँ CS2 आपके card के लिए कोई मिलती-जुलती in-game option देता है, वहाँ NVIDIA Reflex वाली row की जगह वही option दिखाई जाती है।
</details>

<details>
<summary><b>बदलावों को undo कैसे करें?</b></summary>

**Restore** खोलें, कोई backup चुनें और **Restore this backup** पर क्लिक करें। *Original files* वाली entry आपको वहीं वापस ले जाती है जैसा सब कुछ ऐप पहली बार इस्तेमाल करने से पहले था। Backup files आपको `%LOCALAPPDATA%\CS2 FPS Fix\backups` में भी मिल जाएँगी।
</details>

<details>
<summary><b>क्या यह background में चलता है या data इकट्ठा करता है?</b></summary>

नहीं। Apply करने के बाद इसे बंद कर दें; बदलाव बने रहते हैं। कोई telemetry नहीं है। एकमात्र network request GitHub Releases पर update check है, जिसे आप Settings में बंद कर सकते हैं।
</details>

<a id="anti-cheat-and-vac"></a>
## Anti-cheat और VAC

CS2 FPS Fix इस तरह बनाया गया है कि वह गेम से दूर रहे:

- यह **सिर्फ़** गेम की अपनी settings और config files (`cs2_video.txt`, `autoexec.cfg`), Steam launch options (`localconfig.vdf`) और Windows power plan बदलता है।
- यह **सिर्फ़ तब लिखता है जब CS2 और Steam बंद हों**।
- यह कोड inject **नहीं** करता, गेम की memory न पढ़ता है न लिखता है, DirectX को hook नहीं करता, कोई overlay नहीं दिखाता और गेम के process में किसी भी तरह का बदलाव नहीं करता।
- Benchmark frame times को PresentMon से पढ़ता है, जो Windows event tracing का इस्तेमाल करता है, यानी वही तरीका जो आम FPS overlays इस्तेमाल करते हैं।

यह जो कुछ भी करता है, वो आप खुद गेम के menus, Steam properties और एक text editor में कर सकते हैं। फिर भी, कोई भी टूल गेम के publisher की ओर से कोई वादा नहीं कर सकता। अगर आप पूरी सावधानी बरतना चाहते हैं, तो बदलाव हाथ से लागू करें: ऐप हर बदलाव दिखाता है और उसे copy करने देता है।

<a id="backups-and-restore"></a>
## Backups और restore

- **हर बदलाव से पहले** `%LOCALAPPDATA%\CS2 FPS Fix\backups` में एक backup लिखा जाता है।
- पहली बार शुरू होने पर ऐप उन सभी चीज़ों का एक **Original files** snapshot save करता है जिन्हें वह छू सकता है।
- Restore करते समय मौजूदा state का भी backup लिया जाता है, ताकि आप restore को undo कर सकें।
- आखिरी 20 backups रखे जाते हैं (इसे Settings में बदलें)। Backups files की सीधी copies होते हैं, जिन्हें ऐप के बिना भी पढ़ा जा सकता है।

<a id="roadmap"></a>
## रोडमैप

- [x] वजहों के साथ launch options builder
- [x] Recommended lines के साथ autoexec.cfg editor
- [x] `cs2_video.txt` के लिए video settings
- [x] 1% lows और प्रति मिनट stutters के साथ 60 s का benchmark
- [x] Backups और एक क्लिक में restore
- [ ] हर map के लिए अलग benchmark routes
- [ ] Profiles (competitive, battery पर laptop, streaming)
- [ ] और भाषाएँ

आइडियाज़ और votes [Discussions](https://github.com/bandmovercottage78/cs2-fps-fix/discussions) में।

<a id="built-with"></a>
## किससे बना है

<p>
<img src="https://img.shields.io/badge/Tauri-2-26241f?style=flat-square&labelColor=161512&logo=tauri&logoColor=efece6" alt="Tauri">
<img src="https://img.shields.io/badge/Rust-core-26241f?style=flat-square&labelColor=161512&logo=rust&logoColor=efece6" alt="Rust">
<img src="https://img.shields.io/badge/TypeScript-UI-26241f?style=flat-square&labelColor=161512&logo=typescript&logoColor=efece6" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-26241f?style=flat-square&labelColor=161512" alt="PresentMon">
</p>

UI design का source [`design/`](design/DESIGN.md) में है। इस README का हर screenshot और GIF उसी से render किया गया है।

<a id="contributing"></a>
## योगदान करें



<a href="https://github.com/bandmovercottage78/cs2-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=bandmovercottage78/cs2-fps-fix" alt="CS2 FPS Fix के contributors"></a>

### स्टार हिस्ट्री

<a href="https://star-history.com/#bandmovercottage78/cs2-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=bandmovercottage78/cs2-fps-fix&type=Date&theme=dark" alt="CS2 FPS Fix की star history का चार्ट" width="600">
</a>

<a id="license-and-disclaimer"></a>
## लाइसेंस और डिस्क्लेमर

CS2 FPS Fix [MIT License](LICENSE) के तहत जारी किया गया है।

इस README में दिए गए benchmark नंबर एक ही टेस्ट PC (RTX 4060 · Ryzen 5 7600 · 240 Hz) से हैं और आपके PC के लिए कोई वादा नहीं हैं। ऐप अपने जोखिम पर इस्तेमाल करें; हर बदलाव को backup से restore किया जा सकता है।

Valve Corporation से संबद्ध नहीं है और न ही Valve Corporation द्वारा समर्थित है। Counter-Strike और Steam, Valve Corporation के trademarks हैं।

---

<div align="center">

**अगर CS2 FPS Fix से आपका गेम ज़्यादा smooth चला, तो repo को star करें ताकि दूसरे players भी इसे ढूँढ सकें।**

<sub>कीवर्ड्स: CS2 FPS कैसे बढ़ाएं · CS2 FPS boost · CS2 stutter fix · CS2 lag कैसे ठीक करें · CS2 FPS drop · CS2 best settings · CS2 launch options · CS2 1% lows · CS2 autoexec · counter strike 2 fps fix</sub>

</div>
