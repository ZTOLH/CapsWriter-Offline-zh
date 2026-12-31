[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Çin Geliştirilmiş Sıralamasy (Ctrl+Space toggle)

HaujetZhao/CapsWriter-Offline v2.6 üçin Klient çeşme täzedi plus Windows gözegçi/awtostart skriptleri. hold-CapsLock-to-talk bilen Ctrl+Space geçirişini çalşyrýar we başdan geçirmek hatalaryny, konsol äpişgelerini, ýitirilýän nyşanlary we dikeldilmedik prosesi düzedýär.

## Öňki aýratynlyklar

- Ctrl+Space çap-to-toggle with real modifier+key matching; açaryñ saklanmagy ýatyrylmaýar, we plain Space täsir edilmeýär
- Kodda döredilen sintetik başlamak/durmak sesli nyşanlar (hassasy gerek däl); kesgitlemede diňe dymyk goýulmaýar
- Öň bellenen modely SenseVoice'a geçirilýär (CPU-da çalt we has anyk, daşyny işleme kesgitlemesi); modeller we protokol üýtgedilmedi
- Gözegçi her 4s seredýär: prosesi agajynyň saglygy, BrokenPipe, port 6016, baglanyş haly we hata batan bölegi gaýtadan başlaýar
- Çagalar CREATE_NO_WINDOW bilen başlanyldy (qara konsol äpişgeleri ýok); gizlin VBS başlatma we meýilnamasyz öndürme awtostart

## Tizden başlamak

Önerilen: https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip nusgasy bilen [tälim paketini, 553 MB] ýükle we ondan çykaryp `启动语音输入.bat`-i başla.
Çykgytlama başlamak üçin islendik girit meýdançasynda **Ctrl+Space** düymesini basyň, soňra metin eklemek üçin ýene bir gezek basyň.
Elýeterli düzediş: resmi v2.6 client.zip / server.zip we SenseVoice nusgasyny çykar, `git apply patch.diff`-i kökde işlet (ýa-da `overlay/`-i nusgala), soňra `scripts/`-i gurluşyk köki bilen nusgala.
nusga ýoly: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Çykgytlar

Resmi v2.6 klient/serwer bilen Windows we SenseVoice-Kiçi-ONNX modeli (~414 MB, ýokarky çykarylanlardan alyndy, bu ýerde ulanylmady).

## Ýapyklamalar

- &amp; quot; % s &amp;quot; faýly açylyp başarmady çünki ol faýly gaýd etmek üçin ulanylmaýar.
- Ýokary derejä geçirilýän täzeden bejergiler üst üsti üýtgeşleri ýazýar we täzeden düzeltmegi talap edýär; Ctrl+Space saklanýar, `config_client.py` gysga ýolagynda (meselem F9, Alt+Q) gaýtadan ýerleşdir.

## Lisans we kreditler

Upstream HaujetZhao/CapsWriter-Offline MIT; ýapgytlar we skriptler hem MIT ⁇ README.md seret.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

