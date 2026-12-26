[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · **Hausa** · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Sigar Sinanci da Ingantacciya (maɓallin Ctrl+Space)

Faci na lambar abokin ciniki tare da rubutun sa ido/farawa ta atomatik na Windows don HaujetZhao/CapsWriter-Offline v2.6. Yana maye gurbin riƙe CapsLock don magana da maɓallin Ctrl+Space, kuma yana gyara gazawar sake farawa, tagogin console, rashin alamomi da matakai da ba a dawo da su ba.

## Manyan Siffofi

- Ctrl+Space don canzawa tare da daidaita maɓalli na modifier+maɓalli na gaskiya; riƙe maɓalli bai soke ba, kuma Space na yau da kullun bai shafa ba
- Alamomin sauti na fara/tsayawa da lambar ta ƙirƙira (babu fayilolin albarkatun da ake buƙata); ba a saka shiru mai alamar rubutu kaɗai ba
- An canza injin da aka saba zuwa SenseVoice (yana da sauri kuma madaidaici a CPU, tare da alamomin rubutu); ba a canza samfurin ko yarjejeniya ba
- Mai sa ido yana dubawa kowace 4 s: lafiyar bishiyar matakai, BrokenPipe, tashar 6016, yanayin haɗi, kuma yana sake farawa ɓangaren da ya gaza
- Ana ƙaddamar da matakai na yara da CREATE_NO_WINDOW (babu baƙaƙen tagogin console); farawa VBS mai ɓoye da farawa ta atomatik na zaɓi

## Fara Da Sauri

An ba da shawara: sauke [cikakken kunshin tare da samfurin, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), cire a wajen faifan tsarin sannan gudanar da `启动语音输入.bat`.
Danna **Ctrl+Space** a kowane filin shigarwa don fara rikodi, sannan danna kuma don saka rubutu.
Faci na hannu: cire client.zip / server.zip na hukuma v2.6 da samfurin SenseVoice, gudanar da `git apply patch.diff` a tushe (ko kwafi `overlay/`), sannan kwafi `scripts/` zuwa tushen shigarwa.
Hanyar samfurin: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Abubuwan Da Ake Bukata

Windows tare da abokin ciniki/server na hukuma v2.6 da samfurin SenseVoice-Small-ONNX (~414 MB, ana saukewa daga fitowar asali, ba a haɗa shi nan ba).

## Bayanan Kula

- Samfura da fayilolin aiwatarwa ba su cikin wannan repo — faci da rubutun tushe kaɗai (daruruwan KB).
- Haɓaka asali yana share canje-canjen overlay kuma yana buƙatar sake faci; an keɓe Ctrl+Space, canza shi a gajerun hanyoyin `config_client.py` (misali F9, Alt+Q).

## Lasisi da Godiya

Asalin HaujetZhao/CapsWriter-Offline MIT ne; faci da rubutun nan ma MIT ne — duba README.md.

---

Don cikakkun bayanai, hotunan allo da bayanan fasaha, duba [Cikakken Takardar Sinanci](README.md)

