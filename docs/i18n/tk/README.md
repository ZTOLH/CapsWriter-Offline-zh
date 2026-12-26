[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Çinçe köpelgen neşir (Ctrl+Space toggle)

HaujetZhao/CapsWriter-Offline v2.6 üçin mysalçynyň özbaşdak başlatma ýüküsi we Windows serkerdesiniň / otomatik başlanyş skriptleri.

## Öňki aýratynlyklar

- Ctrl+Space-iň düýbüni üýtgetýän + açaryň deňleşmegi bilen basyp-düşürip; açary saklamak ýatyrmaýar, we ýönekeý ýer täsir etmeýär
- Kodda döredilen süntetik başlanma/tökme ses görkezmeleri (geýnişleri gerek däl); diňe nyşanlama bilen gürlemäge rugsat berilmeýär
- Default motor SenseVoice (CPUda tiz we has dogry, gurluşykly nyşanlama); modelleri we protokollar täsirsiz
- Serkerde her 4 s: iş agajynyň saglygy, BrokenPipe, port 6016-i barlaýar we ýitgi bölümi ýene-de başlaýar
- Çagalar CREATE_NO_WINDOW (kara konsol penjireleri ýok) bilen başlandy; gizlin VBS başlanmagy we saýlap-seçen boot avtomatik başlanmagy

## Tizden başlamak

Önerilýän: [toý paket bilen nusga, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip]ny indirip, sistemanyň sürüjüsinden daşary çykaryp, `启动语音输入.bat`-ni işletip geç.
Kaydany başlamak üçin **Ctrl+Space** diýen her bir girdeji meýdança basyň, soňra metni eklemek üçin ýene basyň.
El ýükü: resmi v2.6 client.zip / server.zip we SenseVoice modeliny çykaryp, `git apply patch.diff` köki bilen (Ýakynda `overlay/` nusgasyny) alyp, `scripts/`-ni installasiýa köki bilen nusgasyna al.
Model ýolu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Çykgytlar

Windows resmi v2.6 klient/server + SenseVoice-Small-ONNX modeli bilen (~414 MB, öňki serişdelerden alynýar, bu ýerde goşulmaýar).

## Ýapyklamalar

- Modeldeler we ýerine ýetirilýän zatlar bu repo ⁇ diňe esbaplar we skriptler (birnäçe düzinä KB) bar.
- Öňki modernizalar üstüni örtme üýtgeşiklerini ýazýar we ýene-de ýapyşmagy talap edýär; Ctrl+Space saklanýar, ony `config_client.py` gysga ýollarda (my, F9, Alt+Q) gaýta-ýapa alyň.

## Lisans we kreditler

HaujetZhao/CapsWriter-Offline MIT; bu ýerde ýapyklamalar we skriptler hem MIT ⁇ gör README.md

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

