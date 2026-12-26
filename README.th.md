[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · **ไทย** · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline ฉบับจีนปรับปรุง (สลับด้วย Ctrl+Space)

แพตช์ซอร์สไคลเอนต์พร้อมสคริปต์ดูแล/เริ่มต้นอัตโนมัติของ Windows สำหรับ HaujetZhao/CapsWriter-Offline v2.6 เปลี่ยนจากกด CapsLock ค้างเพื่อพูดเป็นสลับด้วย Ctrl+Space และแก้ปัญหาเริ่มต้นใหม่ล้มเหลว หน้าต่างคอนโซล สัญญาณขาดหาย และกระบวนการที่กู้ไม่คืน

## ฟีเจอร์หลัก

- สลับด้วย Ctrl+Space แบบจับคู่ modifier+คีย์จริง การกดค้างไม่ยกเลิก และ Space ปกติไม่ได้รับผลกระทบ
- สร้างสัญญาณเสียงเริ่ม/หยุดในโค้ด (ไม่ต้องใช้ไฟล์ทรัพยากร) ไม่แทรกความเงียบที่มีแต่เครื่องหมายวรรคตอน
- เปลี่ยนเอนจินเริ่มต้นเป็น SenseVoice (เร็วและแม่นยำกว่าบน CPU มีเครื่องหมายวรรคตอนในตัว) ไม่เปลี่ยนโมเดลหรือโปรโตคอล
- ตัวดูแลตรวจทุก 4 s: สุขภาพต้นไม้กระบวนการ BrokenPipe พอร์ต 6016 สถานะการเชื่อมต่อ และเริ่มต้นส่วนที่ล้มเหลวใหม่
- กระบวนการลูกเปิดด้วย CREATE_NO_WINDOW (ไม่มีหน้าต่างคอนโซลสีดำ) มีการเริ่มต้น VBS แบบซ่อนและตัวเลือกเริ่มต้นตอนบูต

## เริ่มต้นอย่างรวดเร็ว

แนะนำ: ดาวน์โหลด[แพ็กเก็ตเต็มพร้อมโมเดล 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) แตกไฟล์นอกไดรฟ์ระบบแล้วรัน `启动语音输入.bat`
กด **Ctrl+Space** ในช่องพิมพ์ใด ๆ เพื่อเริ่มอัดเสียง แล้วกดอีกครั้งเพื่อแทรกข้อความ
แพตช์ด้วยมือ: แตก client.zip / server.zip v2.6 ทางการและโมเดล SenseVoice รัน `git apply patch.diff` ที่โฟลเดอร์หลัก (หรือคัดลอก `overlay/`) แล้วคัดลอก `scripts/` ไปที่โฟลเดอร์ติดตั้ง
พาธโมเดล: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`

## ความต้องการของระบบ

Windows พร้อม client/server v2.6 ทางการและโมเดล SenseVoice-Small-ONNX (~414 MB ดาวน์โหลดจากรุ่นต้นทาง ไม่ได้รวมไว้ที่นี่)

## ข้อควรระวัง

- รีโปนี้ไม่มีโมเดลและไฟล์ปฏิบัติการ มีเพียงแพตช์ซอร์สและสคริปต์ (หลายสิบ KB)
- การอัปเกรดต้นทางจะเขียนทับการเปลี่ยนแปลง overlay และต้องแพตช์ใหม่ Ctrl+Space ถูกสงวนไว้ เปลี่ยนได้ในทางลัด `config_client.py` (เช่น F9, Alt+Q)

## ใบอนุญาตและเครดิต

ต้นทาง HaujetZhao/CapsWriter-Offline เป็น MIT แพตช์และสคริปต์ที่นี่ก็เป็น MIT — ดู README.md

---

ดูรายละเอียด ภาพหน้าจอ และหมายเหตุทางเทคนิคได้ที่ [เอกสารภาษาจีนฉบับเต็ม](README.md)

