[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](../../../README.md)

