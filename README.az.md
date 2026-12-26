[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · **Azərbaycan** · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space keçidi)

HaujetZhao/CapsWriter-Offline v2.6 üçün klient mənbə yaması və Windows nəzarət/avtobaşlatma skriptləri. Danışmaq üçün CapsLock-u basıb saxlamağı Ctrl+Space keçidi ilə əvəz edir və yenidən başlatma xətalarını, konsol pəncərələrini, itmiş siqnalları və bərpa olunmamış prosesləri düzəldir.

## Əsas Xüsusiyyətlər

- Həqiqi modifier+klaviş uyğunluğu ilə Ctrl+Space keçidi; basıb saxlamaq ləğv etmir, adi Space təsirə məruz qalmır
- Kodda sintez edilmiş başlama/dayanma səs siqnalları (resurs faylı tələb olunmur); yalnız durğu işarələrindən ibarət sükut əlavə edilmir
- Standart mühərrik SenseVoice-a dəyişdirilib (CPU-da daha sürətli və dəqiq, daxili durğu işarələri); modellər və protokol dəyişməz
- Nəzarətçi hər 4 s yoxlayır: proses ağacının sağlamlığı, BrokenPipe, 6016 portu, bağlantı vəziyyəti və zədələnmiş hissəni yenidən başladır
- Uşaq proseslər CREATE_NO_WINDOW ilə açılır (qara konsol pəncərələri yoxdur); gizli VBS avtobaşlatma və sistemlə başlama seçimi

## Sürətli Başlanğıc

Tövsiyə: [model ilə tam paket, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) yükləyin, sistem diskindən kənara açın və `启动语音输入.bat` faylını işə salın.
İstənilən daxil etmə sahəsində **Ctrl+Space** basaraq yazını başladın, mətni daxil etmək üçün yenidən basın.
Əl ilə yama: rəsmi v2.6 client.zip / server.zip və SenseVoice modelini açın, kökdə `git apply patch.diff` işə salın (və ya `overlay/` kopyalayın), sonra `scripts/` qovluğunu quraşdırma kökünə kopyalayın.
Model yolu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Sistem Tələbləri

Rəsmi v2.6 klient/server və SenseVoice-Small-ONNX modeli (~414 MB, upstream buraxılışlarından yüklənir, burada daxil deyil) olan Windows.

## Qeydlər

- Bu repoda modellər və icra faylları yoxdur — yalnız mənbə yamaları və skriptlər (bir neçə on KB).
- Upstream yeniləmələri overlay dəyişikliklərinin üstünə yazır və yenidən yama tələb edir; Ctrl+Space ayrılmışdır, `config_client.py` qısayollarında yenidən təyin edin (məs. F9, Alt+Q).

## Lisenziya və Kreditlər

Upstream HaujetZhao/CapsWriter-Offline MIT-dir; buradakı yamalar və skriptlər də MIT-dir — README.md-ə baxın.

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](README.md)

