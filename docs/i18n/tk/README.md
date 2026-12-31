[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Hytaýyň ösen neşiri (Ctrl + Space üýtgetmek)

Müşderi çeşmesi patch we HaujetZhao / CapsWriter-Offline v2.6 üçin Windows gözegçisi / awtostart skriptleri. Hold-CapsLock-to-talk-i Ctrl + Space üýtgetmek bilen çalyşýar we täzeden başlamakdaky näsazlyklary, konsol penjirelerini, ýiten ýerleri we açylmadyk amallary düzedýär.

## Öňki aýratynlyklar

- Ctrl + Kosmos, hakyky üýtgediji + açar bilen gabat gelmek bilen basyň; açary saklamak ýatyrmaýar we ýönekeý giňişlik täsir etmeýär
- Kodda döredilen ses ýazgylaryny sintez etmek / duruzmak (zerur aktiw ýok); dyngy belgisi diňe dymmak goýulmaýar
- Bellenen hereketlendiriji SenseVoice-a geçdi (CPU-da has çalt we has takyk, gurlan dyngy belgisi); modeller we protokol degilmedik
- Gözegçi her 4 sekuntda barlaýar: agaçlaryň saglygyny gaýtadan işlemek, BrokenPipe, port 6016, birikme ýagdaýy we şowsuz bölegini täzeden açýar
- CREATE_NO_WINDOW bilen işe girizilen çagalar (gara konsol penjireleri ýok); gizlin VBS başlangyjy we islege bagly boot autostart

## Tizden başlamak

Maslahat berilýär: [model bilen doly bukjany, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) göçürip alyň, ulgam sürüjisiniň daşynda çykaryň we `启动语音输入.bat` işlediň.
Ordingazga başlamak üçin islendik giriş meýdanynda **Ctrl + Space** basyň, soňra teksti goýmak üçin ýene basyň.
El bilen ýasama: resmi v2.6 client.zip / server.zip we SenseVoice modelini çykaryň, kökünde `git apply patch.diff` işlediň (ýa-da `overlay/` göçüriň), soňra gurmak köküne `scripts/` göçüriň.
Model ýoly: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Çykgytlar

Resmi v2.6 müşderi / serwer we SenseVoice-Small-ONNX modeli bolan Windows (4 414 MB, ýokarky akymlardan göçürildi, bu ýere girmeýär).

## Ýapyklamalar

- Modeller we ýerine ýetirip bolýanlar bu repoda ýok - diňe çeşme ýamalary we skriptleri (birnäçe KB).
- Stokarky akym täzelenmeleri üst-üstündäki üýtgeşmeleriň üstünden ýazýar we täzeden ýamany talap edýär; Ctrl + Space ätiýaçlandyrylan, ony `config_client.py` gysga ýollarynda üýtgediň (meselem F9, Alt + Q).

## Lisans we kreditler

Stokarky akym HaujetZhao / CapsWriter-Offline MIT; bu ýerdäki ýamalar we skriptler hem MIT - README.md serediň.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

