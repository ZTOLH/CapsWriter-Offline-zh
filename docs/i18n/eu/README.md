[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Txinako Edizio Indartuak (Ctrl+Space sakatu)

HaujetZhao/CapsWriter-Offline v2.6rentzako Windowseko gainbegiratzailearen / auto martxan jarrizko gidoia.

## Berezitasunak

- Ctrl+Space prentsa-to-toggle egiazko eraldatzailearekin + gako bat egokitzen; gakoa eusten ez du balioesten, eta espazio hutsa ez da kalteturik
- Kodeaz sortutako audio-izenazio sintetikoak (ez da beharrezkoa); ez dago sartuko puntuaketa-ilargi isiltasuna bakarrik
- Motoreak SenseVoice-ra pasatu dira (CPUan azkarrago eta zehatzagoa, puntuaketa barne); modeloak eta protokoloa ukitu gabe
- Zaintzaileak 4 segundoan behin egiaztatzen du: prozesua, BrokenPipe, 6016 portua, konexio egoera eta porrot egin duen atala berriro martxan jartzen da.
- Umeak CREATE_NO_WINDOW-rekin abian jarri dira (konsola-zelak beltzik gabe); VBS abiarazlea ezkutatua eta martxan jarriz automata aukeratzea

## Azkar hasi

Gomendioa: deskargatu [modeloarekin osatua, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), atera sistema-pintatik kanpo eta martxan jarri `启动语音输入.bat`.
Sakatu **Ctrl+Space** edozein sarrera-eremu grabatzen hasteko, eta sakatu berriro testua sartzeko.
Eskuzko konponketa: atera v2.6 ofiziala client.zip / server.zip eta SenseVoice eredua, martxan jarri `git apply patch.diff` erroan (edo kopiatu `overlay/`), ondoren kopia egin `scripts/` instalazio- erroan.
Modeloaren bidea: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Beharrezkoak

Windows-ek 2.6 client/server ofiziala eta SenseVoice-Small-ONNX modeloa (~414 MB, aurreko argitalpenetatik deskargatuta, hemen ez dago barnean).

## Oharrak

- Modeloak eta exekutable ez dira repo honetan ⁇ soilik iturri patch eta scripts (dozenaka KB).
- Goi mailako eguneratzeek gainetik idazten dituzte overlay- aldaketak eta berriro patxatzea eskatzen dute; Ctrl+Space erreserbatu da, `config_client.py` lasterbideetan (adibidez F9, Alt+Q) berriz ere mapa ezazu.

## Lizentzia eta kredituak

HaujetZhao/CapsWriter-Offline-ren gaineko lerroa MIT da; hemen patch eta scriptak ere MIT dira ⁇ irakurri README.md.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

