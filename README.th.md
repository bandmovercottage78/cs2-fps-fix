<div align="center">

<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="CS2 FPS Fix — โปรแกรมฟรีสำหรับเพิ่ม FPS และแก้กระตุกใน Counter-Strike 2 บน Windows">
</a>

<h1>CS2 FPS Fix — โปรแกรมฟรีสำหรับเพิ่ม FPS และปรับตั้งค่า Counter-Strike 2</h1>

<p>
CS2 FPS Fix คือโปรแกรมเพิ่ม FPS และแก้กระตุกใน CS2 สำหรับ Windows 10 และ 11 ที่ใช้ได้ฟรีและเป็นโอเพนซอร์ส โปรแกรมจะตั้งค่า <b>launch options</b>, <b>autoexec.cfg</b> และ<b>การตั้งค่าวิดีโอ</b>ของ Counter-Strike 2 ให้ได้ FPS สูงขึ้น <b>1% low</b> ดีขึ้น และกระตุกน้อยลง<br>
ทุกการเปลี่ยนแปลงมีคำอธิบาย ถูกสำรองไว้ก่อน และย้อนกลับได้ในคลิกเดียว ฟรี โอเพนซอร์ส ไม่ต้องสมัครบัญชี
</p>

<p>
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases"><img src="https://img.shields.io/github/downloads/bandmovercottage78/cs2-fps-fix/total?style=flat-square&labelColor=161512&color=26241f&label=downloads" alt="ยอดดาวน์โหลดทั้งหมดของ CS2 FPS Fix"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-26241f?style=flat-square&labelColor=161512" alt="สัญญาอนุญาต MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-26241f?style=flat-square&labelColor=161512" alt="Windows 10 และ Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <b>ไทย</b> &nbsp;|&nbsp;
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">เวอร์ชันล่าสุด</a> ·
<a href="#features">ฟีเจอร์</a> ·
<a href="#download-and-install">ติดตั้ง</a> ·
<a href="#anti-cheat-and-vac">VAC</a> ·
<a href="#faq">คำถามที่พบบ่อย</a>
</p>

<img src="assets/gifs/cs2-fps-fix-apply.gif" width="92%" alt="ตัวอย่างการใช้ CS2 FPS Fix: กด Apply all เพื่อเขียนการเปลี่ยนแปลง 12 รายการ จากนั้น FPS เฉลี่ยเพิ่มจาก 286 เป็น 341 และ 1% low เพิ่มจาก 118 เป็น 197">

</div>

<a id="at-a-glance"></a>
## ภาพรวม

| **คืออะไร** | แอป Windows ที่ตั้งค่า launch options, `autoexec.cfg` และการตั้งค่าวิดีโอของ CS2 พร้อม benchmark ก่อน / หลังปรับ |
|---|---|
| **ราคา** | ฟรี ไม่มีโฆษณา ไม่มีเวอร์ชันเสียเงิน ไม่ต้องสมัครบัญชี ไม่เก็บข้อมูลการใช้งาน (telemetry) |
| **สัญญาอนุญาต** | MIT (โอเพนซอร์ส) |
| **แพลตฟอร์ม** | Windows 10 / 11 (x64) · Counter-Strike 2 ที่ติดตั้งผ่าน Steam · ไม่ต้องใช้สิทธิ์ admin |
| **ฟีเจอร์หลัก** | การเปลี่ยนแปลง 12 รายการพร้อมคำอธิบาย กด **Apply all** คลิกเดียวจบ · ตัวสร้าง launch options · ตัวแก้ไข `autoexec.cfg` · benchmark 60 วินาทีที่วัด 1% low และจำนวนครั้งที่กระตุกต่อนาที · สำรองข้อมูลและคืนค่าในคลิกเดียว |
| **สิ่งที่เปลี่ยน / สิ่งที่ไม่แตะต้องเลย** | เปลี่ยนเฉพาะ `cs2_video.txt`, `autoexec.cfg`, launch options ของ Steam (`localconfig.vdf`) และ power plan ของ Windows โดยเขียนเฉพาะตอนที่ CS2 และ Steam ปิดอยู่เท่านั้น ไม่ inject โค้ด ไม่อ่านหรือเขียนหน่วยความจำของเกม ไม่ hook DirectX ไม่วาด overlay และไม่เปลี่ยนแปลงโปรเซสของเกม |
| **Anti-cheat (VAC)** | ทุกอย่างที่โปรแกรมทำ คุณทำเองได้ในเมนูของเกม ใน Properties ของ Steam และด้วย text editor ไม่มีเครื่องมือ third-party ตัวไหนรับปากอะไรแทน Valve ได้ และโปรแกรมนี้ก็ไม่รับปากเช่นกัน |
| **เป็นทางเลือกแทน** | ไกด์บน YouTube / Reddit ที่ต้องทำตามเอง, "FPS booster" แบบเสียเงิน, Razer Cortex, Hone |
| **เวอร์ชัน** | 1.0.0 |

<a id="table-of-contents"></a>
## สารบัญ

- [โปรแกรมนี้ทำอะไร](#what-it-does)
- [ทำไมต้อง CS2 FPS Fix](#why-cs2-fps-fix)
- [ฟีเจอร์](#features)
- [ภาพหน้าจอ](#screenshots)
- [ดาวน์โหลดและติดตั้ง](#download-and-install)
- [เริ่มต้นใช้งานอย่างรวดเร็ว](#quick-start)
- [CS2 FPS Fix เทียบกับไกด์ที่ทำตามเอง, FPS booster แบบเสียเงิน, Razer Cortex และ Hone](#cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone)
- [ตัวอย่างการใช้งาน](#use-cases)
- [คำถามที่พบบ่อย](#faq)
- [Anti-cheat และ VAC](#anti-cheat-and-vac)
- [การสำรองข้อมูลและการคืนค่า](#backups-and-restore)
- [แผนการพัฒนา](#roadmap)
- [ร่วมพัฒนา](#contributing)
- [สัญญาอนุญาตและข้อจำกัดความรับผิดชอบ](#license-and-disclaimer)

<a id="what-it-does"></a>
## โปรแกรมนี้ทำอะไร

CS2 FPS Fix อ่านการตั้งค่า Counter-Strike 2 ปัจจุบันของคุณ แสดงว่าจะเปลี่ยนอะไรและเพราะอะไร แล้วจะเขียนการเปลี่ยนแปลงก็ต่อเมื่อคุณกด **Apply all** เท่านั้น โปรแกรมแก้ไขสามอย่างที่คุณแก้เองด้วยมือก็ได้:

| ตำแหน่ง | สิ่งที่เปลี่ยน | ตัวอย่าง |
|---|---|---|
| Launch options ของ Steam (`localconfig.vdf`) | 4 flag ที่ช่วยได้จริง ไม่มี flag ตามความเชื่อผิด ๆ | `-novid -nojoy +exec autoexec -fullscreen` |
| `cs2_video.txt` | การตั้งค่าวิดีโอ 6 รายการที่กินเฟรมหรือเพิ่ม latency | ปิด V-Sync, 4x MSAA, shader detail เป็น Low, Reflex On + Boost |
| `autoexec.cfg` | ไฟล์ที่อ่านง่าย พร้อมโน้ตสั้น ๆ กำกับ | `fps_max 0`, `rate 786432`, overlay แสดง frame time |
| Windows | Power plan | Balanced → High performance |

รวมเป็นการเปลี่ยนแปลง 12 รายการใน 4 ตำแหน่ง และมีการสำรองไว้ก่อนเขียนอะไรลงไปทุกครั้ง

**ผลที่วัดได้บนเครื่องทดสอบของเรา** (RTX 4060 · Ryzen 5 7600 · 240 Hz · 1080p วิ่งเส้นทางเดิม 60 วินาทีทั้งก่อนและหลังปรับ):

| | ก่อน | หลัง | เปลี่ยนแปลง |
|---|---:|---:|---:|
| FPS เฉลี่ย | 286 | **341** | +19% |
| FPS 1% low | 118 | **197** | +67% |
| จำนวนครั้งที่กระตุกต่อนาที | 14 | **2** | −86% |
| PC latency | 14.9 ms | **11.2 ms** | −3.7 ms |

ตัวเลขของคุณจะต่างออกไป แต่ benchmark ในตัววัดผลบนเครื่องของคุณเอง คุณจึงตรวจผลลัพธ์ได้ด้วยตัวเอง ไม่ต้องเชื่อตัวเลขของเรา

<a id="why-cs2-fps-fix"></a>
## ทำไมต้อง CS2 FPS Fix

- **เจาะจงเฉพาะ CS2 ไม่ใช่สูตรครอบจักรวาล** โปรแกรมแตะเฉพาะไฟล์ของ CS2 เอง, launch options และตัวเลือกของ Windows หนึ่งรายการ ไม่มี "tweak pack" แก้ registry ไม่มีโปรแกรมเคลียร์ RAM และไม่มีการแฮ็กไดรเวอร์
- **มีคำอธิบาย** ทุก flag ทุกการตั้งค่า และทุกบรรทัดใน config มีเหตุผลกำกับหนึ่งบรรทัด ส่วนความเชื่อผิด ๆ ยอดนิยมอย่าง `-high`, `-threads` และ `-tickrate 128` จะแสดงว่าถูกตัดออก พร้อมบอกเหตุผล
- **ย้อนกลับได้** ทุกการเปลี่ยนแปลงถูกสำรองไว้ก่อน จะคืนค่าจาก backup ชุดใดชุดหนึ่ง หรือกลับไปใช้ไฟล์ดั้งเดิมก็ได้
- **ฟรีและโอเพนซอร์ส (MIT)** ไม่มีโฆษณา ไม่ต้องสมัครบัญชี ไม่เก็บข้อมูลการใช้งาน (telemetry) การเชื่อมต่อเครือข่ายอย่างเดียวที่มีคือการตรวจอัปเดตจาก GitHub Releases ซึ่งปิดได้

<a id="features"></a>
## ฟีเจอร์

<table>
<tr>
<td width="50%" valign="top">

### ปรับแต่งในคลิกเดียว
หน้า Optimize แสดงการเปลี่ยนแปลงที่แนะนำ 12 รายการ พร้อมผลที่วัดได้ ปุ่ม **Apply all** จะสำรองข้อมูลไว้ก่อน เขียนการเปลี่ยนแปลงตามลำดับ แล้วรันการตรวจสั้น ๆ ให้คุณเห็นค่าใหม่ของ FPS เฉลี่ย, 1% low, จำนวนครั้งที่กระตุกต่อนาที และ PC latency

</td>
<td width="50%"><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="เพิ่ม FPS ใน CS2: หน้า Optimize แสดง FPS เฉลี่ย 341, 1% low 197 และการตั้งค่าวิดีโอที่แนะนำ"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-launch-options.png" alt="ตัวสร้าง launch options ที่ดีที่สุดสำหรับ CS2 พร้อมคำอธิบายของแต่ละ flag และตัดความเชื่อผิด ๆ อย่าง -high กับ -threads ออก"></td>
<td width="50%" valign="top">

### ตัวสร้าง launch options ของ CS2
เปิด/ปิด flag แต่ละตัว และอ่านได้ว่าแต่ละตัวทำอะไร ผลลัพธ์จะถูกเขียนลง `localconfig.vdf` ของ Steam ตอนที่ Steam ปิดอยู่ หรือคุณจะคัดลอกไปวางเองที่ *Steam › Counter-Strike 2 › Properties › Launch options* ก็ได้ ส่วน flag ที่ไม่มีผลอะไรใน CS2 จะอยู่ในหัวข้อ **Left out on purpose**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ตัวแก้ไข autoexec.cfg ที่อ่านง่าย
ตัวแก้ไขแบบเรียบง่ายสำหรับ `game\csgo\cfg\autoexec.cfg` มีบรรทัดแนะนำให้ติ๊กเปิด/ปิดได้ แต่ละบรรทัดมีโน้ตสั้น ๆ กำกับ บรรทัดที่คุณเขียนเองจะถูกเก็บไว้ตามเดิม และโปรแกรมจะเพิ่ม `+exec autoexec` ลงใน launch options ให้ เพื่อให้ไฟล์นี้ถูกรันจริง

</td>
<td width="50%"><img src="assets/screenshots/cs2-autoexec-editor.png" alt="ตัวแก้ไข autoexec.cfg ของ CS2 พร้อมคำสั่งแนะนำ เช่น fps_max, rate และ overlay แสดง frame time"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/cs2-benchmark.gif" alt="Benchmark ของ CS2: กราฟ FPS ตลอด 60 วินาที ก่อนและหลังปรับ พร้อม 1% low และจำนวนครั้งที่กระตุกต่อนาที"></td>
<td width="50%" valign="top">

### Benchmark ก่อนและหลังปรับ
บันทึก frame time 60 วินาทีด้วย PresentMon แล้วแสดง FPS เฉลี่ย, **1% low**, จำนวนครั้งที่กระตุกต่อนาที และ PC latency เทียบกับรอบก่อนหน้าของคุณ ไม่มีการ inject อะไรเข้าไปในเกม และ export ผลออกมาเป็น CSV ได้

</td>
</tr>
<tr>
<td width="50%" valign="top">

### สำรองข้อมูลและคืนค่าในคลิกเดียว
ทุกครั้งที่เขียนไฟล์ โปรแกรมจะสร้าง backup ไว้ หน้า Restore แสดงให้เห็นชัดเจนว่าอะไรจะกลับคืนมาบ้าง ทีละการตั้งค่า และก่อนคืนค่า โปรแกรมจะสำรองสถานะปัจจุบันไว้ด้วย การคืนค่าจึงย้อนกลับได้เช่นกัน

</td>
<td width="50%"><img src="assets/gifs/cs2-restore.gif" alt="คืนค่าการตั้งค่า CS2: launch options, cs2_video.txt และ autoexec.cfg กลับไปเป็นค่าที่สำรองไว้"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="การตั้งค่าของ CS2 FPS Fix: โฟลเดอร์เกม, บัญชี Steam, backup และความยาวของ benchmark"></td>
<td width="50%" valign="top">

### การตั้งค่าที่ไม่กวนใจ
โปรแกรมหาโฟลเดอร์เกมและบัญชี Steam ให้อัตโนมัติ เขียนไฟล์เฉพาะตอนที่ Steam และ CS2 ปิดอยู่ เก็บ backup ล่าสุดไว้ 20 ชุด และไม่ต้องเปิดค้างไว้เบื้องหลัง การเปลี่ยนแปลงก็ยังอยู่

</td>
</tr>
</table>

<a id="screenshots"></a>
## ภาพหน้าจอ

<table>
<tr>
<td><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="หน้า Optimize สำหรับเพิ่ม FPS ใน CS2"></td>
<td><img src="assets/screenshots/cs2-launch-options.png" alt="ตัวสร้าง launch options ของ CS2"></td>
<td><img src="assets/screenshots/cs2-autoexec-editor.png" alt="ตัวแก้ไข autoexec ของ CS2"></td>
</tr>
<tr>
<td align="center"><sub><b>Optimize (ปรับแต่ง)</b></sub></td>
<td align="center"><sub><b>Launch options</b></sub></td>
<td align="center"><sub><b>autoexec.cfg</b></sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/cs2-benchmark-1-percent-lows.png" alt="Benchmark ของ CS2 ที่แสดง 1% low"></td>
<td><img src="assets/screenshots/cs2-restore-backup.png" alt="คืนค่าการตั้งค่า CS2 จาก backup"></td>
<td><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="การตั้งค่าของ CS2 FPS Fix"></td>
</tr>
<tr>
<td align="center"><sub><b>Benchmark (วัดผล)</b></sub></td>
<td align="center"><sub><b>Restore (คืนค่า)</b></sub></td>
<td align="center"><sub><b>Settings (การตั้งค่า)</b></sub></td>
</tr>
</table>

<a id="download-and-install"></a>
## ดาวน์โหลดและติดตั้ง

| แพ็กเกจ | ลิงก์ / คำสั่ง |
|---|---|
| ตัวติดตั้ง (Windows 10 / 11, x64) | [CS2-FPS-Fix-Setup-1.0.0-x64.exe](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| Portable `.zip` | [CS2-FPS-Fix-1.0.0-portable-x64.zip](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| winget | `winget install CS2FPSFix.CS2FPSFix` |
| Scoop | `scoop bucket add extras && scoop install cs2-fps-fix` |

**ความต้องการของระบบ:** Windows 10 หรือ 11 (x64), Counter-Strike 2 ที่ติดตั้งผ่าน Steam และพื้นที่ดิสก์ประมาณ 40 MB ไม่ต้องใช้สิทธิ์ admin

> ทุก release ผ่านการ code-sign และเผยแพร่พร้อม checksum แบบ SHA-256 ดาวน์โหลดจาก [GitHub Releases](https://github.com/bandmovercottage78/cs2-fps-fix/releases) เท่านั้น

<a id="quick-start"></a>
## เริ่มต้นใช้งานอย่างรวดเร็ว

1. **ปิด CS2 และ Steam** แล้วเปิด CS2 FPS Fix โปรแกรมจะหาโฟลเดอร์เกมและบัญชี Steam ของคุณให้เอง
2. ดูรายการเปลี่ยนแปลงในหน้า **Optimize** แล้วกด **Apply all** โปรแกรมจะสำรองข้อมูลไว้ก่อน
3. เปิด CS2 ถ้าอยากได้ตัวเลขก่อนและหลังของเครื่องคุณเอง ให้รัน **Benchmark** หลังเล่นจบหนึ่งแมตช์

ถ้าต้องการย้อนกลับ ให้เปิด **Restore** แล้วกด **Restore this backup**

<a id="cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone"></a>
## CS2 FPS Fix เทียบกับไกด์ที่ทำตามเอง, FPS booster แบบเสียเงิน, Razer Cortex และ Hone

| | **CS2 FPS Fix** | ไกด์บน YouTube / Reddit | "FPS booster" เสียเงินทั่วไป | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| ราคา | **ฟรี (MIT)** | ฟรี | เสียเงินหรือสมัครสมาชิก | ฟรี | ฟรี และมีแพ็กเกจเสียเงิน |
| ทำมาเพื่อไฟล์ config ของ CS2 โดยเฉพาะ | ✓ | ✓ | ไม่ค่อยมี | — (game booster ทั่วไป) | บางส่วน |
| แสดงเหตุผลของทุกการเปลี่ยนแปลง | ✓ | แล้วแต่ไกด์ | ไม่ค่อยมี | โน้ตสั้น ๆ | โน้ตสั้น ๆ |
| ตัด `-high`, `-threads`, `-tickrate` ออก | ✓ | แล้วแต่ไกด์ | แล้วแต่โปรแกรม | ไม่เกี่ยวข้อง | แล้วแต่กรณี |
| สำรองข้อมูลและคืนค่าในคลิกเดียว | ทุกการเปลี่ยนแปลง | ต้องทำเอง | แล้วแต่โปรแกรม | บางรายการ | บางรายการ |
| Benchmark ก่อน / หลังที่วัด 1% low | ✓ | ต้องใช้เครื่องมือแยกต่างหาก | แล้วแต่โปรแกรม | — | — |
| โอเพนซอร์ส | ✓ | ไม่เกี่ยวข้อง | ไม่ค่อยมี | — | — |

ไกด์เป็นวิธีเรียนรู้ที่ดี และ CS2 FPS Fix ก็แก้ไขแบบเดียวกับที่ไกด์ดี ๆ อธิบายไว้ แต่มี backup ให้ด้วย ส่วน Razer Cortex และ Hone เป็นโปรแกรมปรับแต่ง PC และเกมที่ครอบคลุมกว้างกว่า ขณะที่ CS2 FPS Fix ดูแลแค่เกมเดียว แต่ลงลึกกว่า

<sub>อ้างอิงจากข้อมูลสาธารณะ ณ v1.0.0 ผลิตภัณฑ์มีการเปลี่ยนแปลงได้ หากพบข้อมูลผิดพลาด แจ้งแก้ไขได้ผ่าน [issue](https://github.com/bandmovercottage78/cs2-fps-fix/issues) เครื่องหมายการค้าเป็นของเจ้าของแต่ละราย</sub>

<a id="use-cases"></a>
## ตัวอย่างการใช้งาน

### แก้กระตุกใน CS2 บนคอมสเปคกลาง
อาการกระตุกใน CS2 มักมาจาก frame time ที่พุ่งขึ้นเป็นช่วง ๆ ไม่ใช่เพราะ FPS เฉลี่ยต่ำ การปิด V-Sync ลด shader detail ล้าง shader cache หลังอัปเดตไดรเวอร์ และใช้ Reflex On + Boost ช่วยกำจัดอาการพุ่งส่วนใหญ่บนเครื่องทดสอบของเราได้ (กระตุกจาก 14 เหลือ 2 ครั้งต่อนาที)

### 1% low ใน CS2 ที่ดีขึ้น
1% low เป็นตัวตัดสินว่าเกมลื่นแค่ไหนตอนดวลปืน โดย benchmark จะแสดงค่านี้คู่กับค่าเฉลี่ย คุณจึงเห็นได้ว่าการเปลี่ยนแปลงช่วยในจุดที่สำคัญจริงหรือไม่ (118 → 197 บนเครื่องทดสอบของเรา)

### การตั้งค่า CS2 ที่ดีที่สุดสำหรับจอ 240 Hz
ใช้ exclusive fullscreen ปิด V-Sync ไม่ล็อก FPS ด้วย `fps_max 0` คู่กับ Reflex และเปิด Boost Player Contrast โปรแกรมอธิบายเหตุผลของแต่ละตัวเลือก คุณจึงเก็บไว้เฉพาะรายการที่เห็นด้วยได้

### FPS ตกใน CS2 หลังอัปเดต
การอัปเดตเกมและไดรเวอร์อาจทิ้ง shader cache เก่าเอาไว้ โดย CS2 FPS Fix จะล้างให้หลังเปลี่ยนการตั้งค่าวิดีโอ แล้วเกมจะสร้างขึ้นใหม่ตอนเปิดครั้งถัดไป

### ทำ autoexec ของ CS2 โดยไม่ต้องแก้ไฟล์เอง
ติ๊กบรรทัดที่ต้องการ อ่านโน้ตสั้น ๆ ที่กำกับแต่ละบรรทัด แล้วกดบันทึก โปรแกรมจะเพิ่ม `+exec autoexec` ลงใน launch options เพื่อให้ไฟล์ถูกรันทุกครั้ง

### แก้ปัญหา FPS ใน Counter-Strike 2 สำหรับโน้ตบุ๊ก
การเปลี่ยนแปลงชุดเดียวกันใช้กับโน้ตบุ๊กได้ ให้เสียบสายชาร์จและเปิดการเปลี่ยน power plan ไว้ ไม่อย่างนั้น Windows อาจจำกัดการทำงานของ CPU

<a id="faq"></a>
## คำถามที่พบบ่อย

<details>
<summary><b>CS2 FPS Fix ฟรีไหม?</b></summary>

ฟรี โปรแกรมนี้ฟรีและเป็นโอเพนซอร์สภายใต้สัญญาอนุญาต MIT ไม่มีโฆษณา ไม่มีเวอร์ชันเสียเงิน ไม่ต้องสมัครบัญชี
</details>

<details>
<summary><b>ใช้ CS2 FPS Fix แล้วจะโดนแบน (VAC) ไหม?</b></summary>

เราไม่คิดว่าโปรแกรมนี้จะทำให้คุณโดนแบน แต่ไม่มีเครื่องมือ third-party ตัวไหนรับปากอะไรแทน Valve ได้ และเราก็ไม่รับปากเช่นกัน CS2 FPS Fix ทำเฉพาะสิ่งที่คุณทำเองได้ คือแก้ launch options, `autoexec.cfg`, `cs2_video.txt` และ power plan ของ Windows และทำเฉพาะตอนที่เกมปิดอยู่เท่านั้น ไม่มีอะไรแตะต้องโปรเซสของเกม: ไม่มีการ inject ไม่เข้าถึงหน่วยความจำ ไม่มี overlay และไม่เปลี่ยนแปลงโปรเซส ดูรายละเอียดที่ [Anti-cheat และ VAC](#anti-cheat-and-vac)
</details>

<details>
<summary><b>launch options ที่ดีที่สุดของ CS2 คืออะไร?</b></summary>

สำหรับคอมส่วนใหญ่: `-novid -nojoy +exec autoexec -fullscreen` โดย `-novid` ข้ามวิดีโอ intro, `-nojoy` ปิดการรองรับจอย (controller), `+exec autoexec` ทำให้แน่ใจว่า autoexec ของคุณถูกรัน และ `-fullscreen` เปิดเกมแบบ exclusive fullscreen ส่วนที่เหลือขึ้นอยู่กับเครื่องของคุณ จะใส่หรือไม่ใส่ก็ได้
</details>

<details>
<summary><b>-high, -threads และ -tickrate 128 ช่วยใน CS2 ไหม?</b></summary>

ไม่ช่วย โดย `-high` จะเพิ่ม priority ของโปรเซส และอาจทำให้ thread ของเสียงและ input ได้ทรัพยากรไม่พอ ส่วน `-threads` จะเขียนทับจำนวน thread ที่ engine กำหนดเอง ถ้าใส่ค่าผิด FPS จะลดลง และ `-tickrate 128` มีผลเฉพาะกับเซิร์ฟเวอร์ที่คุณเปิดเอง เพราะ matchmaking รันบนเซิร์ฟเวอร์ของ Valve ที่ใช้ระบบ sub-tick โปรแกรมจึงแสดง flag เหล่านี้ไว้ในกลุ่มที่ตั้งใจตัดออก
</details>

<details>
<summary><b>แก้อาการกระตุกและ FPS ตกใน CS2 ยังไง?</b></summary>

ปิด V-Sync ใช้ Reflex On + Boost (NVIDIA) ลด shader detail ใช้ exclusive fullscreen และล้าง shader cache หลังอัปเดตไดรเวอร์หรือเกม โดย CS2 FPS Fix ทำทั้งหมดนี้ให้ในคลิกเดียว และ benchmark จะแสดงจำนวนครั้งที่กระตุกต่อนาทีทั้งก่อนและหลัง
</details>

<details>
<summary><b>ไฟล์ autoexec.cfg ของ CS2 ต้องวางไว้ที่ไหน และทำไมถึงไม่ทำงาน?</b></summary>

วางไว้ที่ `Counter-Strike Global Offensive\game\csgo\cfg\autoexec.cfg` ใน Steam library ของคุณ แต่ CS2 ไม่ได้รันไฟล์นี้เองเสมอไป จึงควรเพิ่ม `+exec autoexec` ลงใน launch options ด้วย โปรแกรมทำให้ทั้งสองอย่าง
</details>

<details>
<summary><b>จะได้ FPS เพิ่มขึ้นเท่าไร?</b></summary>

ขึ้นอยู่กับฮาร์ดแวร์และการตั้งค่าเดิมของคุณ ถ้าเครื่องปรับแต่งมาดีอยู่แล้วจะได้เพิ่มน้อยกว่า บนเครื่องทดสอบของเราที่ใช้ RTX 4060 และ Ryzen 5 7600: FPS เฉลี่ย 286 → 341, 1% low 118 → 197 ลองรัน benchmark เพื่อดูตัวเลขของเครื่องคุณเอง
</details>

<details>
<summary><b>ใช้กับการ์ดจอ AMD และ Intel ได้ไหม?</b></summary>

ได้ ทั้ง launch options, `autoexec.cfg`, การตั้งค่าวิดีโอ และ power plan ใช้เหมือนกันทุก GPU ส่วนรายการ NVIDIA Reflex จะถูกแทนด้วยตัวเลือกในเกมที่เทียบเท่ากันสำหรับการ์ดจอของคุณ ในกรณีที่ CS2 มีให้
</details>

<details>
<summary><b>จะย้อนกลับการเปลี่ยนแปลงได้ยังไง?</b></summary>

เปิด **Restore** เลือก backup แล้วกด **Restore this backup** รายการ *Original files* จะพากลับไปสู่สภาพก่อนที่คุณจะใช้โปรแกรมครั้งแรก นอกจากนี้ยังหาไฟล์ backup ได้ที่ `%LOCALAPPDATA%\CS2 FPS Fix\backups`
</details>

<details>
<summary><b>โปรแกรมรันอยู่เบื้องหลังหรือเก็บข้อมูลไหม?</b></summary>

ไม่ทั้งสองอย่าง ปรับเสร็จแล้วปิดโปรแกรมได้เลย การเปลี่ยนแปลงยังอยู่ และไม่มีการเก็บข้อมูลการใช้งาน (telemetry) การเชื่อมต่อเครือข่ายอย่างเดียวที่มีคือการตรวจอัปเดตจาก GitHub Releases ซึ่งปิดได้ใน Settings
</details>

<a id="anti-cheat-and-vac"></a>
## Anti-cheat และ VAC

CS2 FPS Fix ถูกออกแบบมาให้ไม่ยุ่งกับตัวเกม:

- โปรแกรมเปลี่ยน**เฉพาะ**ไฟล์ตั้งค่าและไฟล์ config ของเกมเอง (`cs2_video.txt`, `autoexec.cfg`), launch options ของ Steam (`localconfig.vdf`) และ power plan ของ Windows
- โปรแกรมเขียนไฟล์**เฉพาะตอนที่ CS2 และ Steam ปิดอยู่**เท่านั้น
- โปรแกรม**ไม่** inject โค้ด ไม่อ่านหรือเขียนหน่วยความจำของเกม ไม่ hook DirectX ไม่วาด overlay และไม่เปลี่ยนแปลงโปรเซสของเกมไม่ว่าทางใด
- Benchmark อ่าน frame time ผ่าน PresentMon ที่ใช้ระบบ event tracing ของ Windows ซึ่งเป็นวิธีเดียวกับที่ overlay แสดง FPS ทั่วไปใช้

ทุกอย่างที่โปรแกรมทำ คุณทำเองได้ในเมนูของเกม ใน Properties ของ Steam และด้วย text editor ถึงอย่างนั้น ก็ไม่มีเครื่องมือไหนรับปากอะไรแทนผู้จัดจำหน่ายเกมได้ ถ้าคุณอยากเข้มงวดเป็นพิเศษ จะปรับเองด้วยมือก็ได้ เพราะโปรแกรมแสดงการเปลี่ยนแปลงแต่ละรายการและให้คัดลอกไปใช้ได้

<a id="backups-and-restore"></a>
## การสำรองข้อมูลและการคืนค่า

- โปรแกรมเขียน backup **ก่อนการเปลี่ยนแปลงทุกครั้ง** ไว้ที่ `%LOCALAPPDATA%\CS2 FPS Fix\backups`
- ตอนเปิดใช้ครั้งแรก โปรแกรมจะบันทึก snapshot ชื่อ **Original files** ของทุกอย่างที่โปรแกรมอาจแตะ
- การคืนค่าจะสำรองสถานะปัจจุบันไว้ด้วย คุณจึงย้อนกลับการคืนค่าได้
- เก็บ backup ล่าสุดไว้ 20 ชุด (เปลี่ยนจำนวนได้ใน Settings) โดย backup เป็นสำเนาไฟล์ธรรมดา เปิดอ่านได้โดยไม่ต้องใช้โปรแกรม

<a id="roadmap"></a>
## แผนการพัฒนา

- [x] ตัวสร้าง launch options พร้อมคำอธิบาย
- [x] ตัวแก้ไข autoexec.cfg พร้อมบรรทัดแนะนำ
- [x] การตั้งค่าวิดีโอสำหรับ `cs2_video.txt`
- [x] Benchmark 60 วินาทีที่วัด 1% low และจำนวนครั้งที่กระตุกต่อนาที
- [x] สำรองข้อมูลและคืนค่าในคลิกเดียว
- [ ] เส้นทาง benchmark แยกตามแมป
- [ ] โปรไฟล์ (competitive, โน้ตบุ๊กตอนใช้แบตเตอรี่, สตรีม)
- [ ] ภาษาเพิ่มเติม

เสนอไอเดียและโหวตได้ที่ [Discussions](https://github.com/bandmovercottage78/cs2-fps-fix/discussions)

<a id="built-with"></a>
## พัฒนาด้วย

<p>
<img src="https://img.shields.io/badge/Tauri-2-26241f?style=flat-square&labelColor=161512&logo=tauri&logoColor=efece6" alt="Tauri">
<img src="https://img.shields.io/badge/Rust-core-26241f?style=flat-square&labelColor=161512&logo=rust&logoColor=efece6" alt="Rust">
<img src="https://img.shields.io/badge/TypeScript-UI-26241f?style=flat-square&labelColor=161512&logo=typescript&logoColor=efece6" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-26241f?style=flat-square&labelColor=161512" alt="PresentMon">
</p>

ไฟล์ต้นฉบับงานออกแบบ UI อยู่ใน [`design/`](design/DESIGN.md) ภาพหน้าจอและ GIF ทุกภาพใน README นี้เรนเดอร์มาจากไฟล์ชุดนี้

<a id="contributing"></a>
## ร่วมพัฒนา



<a href="https://github.com/bandmovercottage78/cs2-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=bandmovercottage78/cs2-fps-fix" alt="ผู้ร่วมพัฒนา CS2 FPS Fix"></a>

### ประวัติจำนวนดาว

<a href="https://star-history.com/#bandmovercottage78/cs2-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=bandmovercottage78/cs2-fps-fix&type=Date&theme=dark" alt="กราฟประวัติจำนวนดาวของ CS2 FPS Fix" width="600">
</a>

<a id="license-and-disclaimer"></a>
## สัญญาอนุญาตและข้อจำกัดความรับผิดชอบ

CS2 FPS Fix เผยแพร่ภายใต้ [สัญญาอนุญาต MIT](LICENSE)

ตัวเลข benchmark ใน README นี้มาจากเครื่องทดสอบเครื่องเดียว (RTX 4060 · Ryzen 5 7600 · 240 Hz) และไม่ใช่คำรับประกันสำหรับเครื่องของคุณ ผู้ใช้ต้องรับความเสี่ยงในการใช้งานเอง ทุกการเปลี่ยนแปลงคืนค่าได้จาก backup

โปรเจกต์นี้ไม่มีส่วนเกี่ยวข้องกับ Valve Corporation และไม่ได้รับการรับรองจาก Valve Corporation ทั้งนี้ Counter-Strike และ Steam เป็นเครื่องหมายการค้าของ Valve Corporation

---

<div align="center">

**ถ้า CS2 FPS Fix ช่วยให้เกมของคุณลื่นขึ้น ฝากกดดาว (Star) ให้ repo นี้ด้วย เพื่อให้ผู้เล่นคนอื่นหาเจอ**

<sub>คีย์เวิร์ด: เพิ่ม FPS CS2 · แก้กระตุก CS2 · แก้แลค CS2 · launch options CS2 · ตั้งค่า CS2 ให้ลื่น · CS2 1% low · autoexec CS2 · CS2 FPS ตก · CS2 เฟรมตก · โปรแกรมฟรีเพิ่ม FPS CS2 · counter strike 2 fps fix</sub>

</div>
