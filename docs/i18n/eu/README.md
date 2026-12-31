[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Lineaz kanpoko txinatar edizio hobetua (Ktrl+Zunea txandakatu)

Bezeroaren iturburuko adabakia eta Windows gainbegiratzailea/autostart scriptak HaujetZhao/CapsWriter-Offline v2.6. Eutsi-CapsLock-to-talk Ktrl+Space etengailuarekin ordezkatzen du, eta berrabiarazi akatsak, kontsolaren leihoak, falta diren seinaleak eta berreskuratu gabeko prozesuak konpontzen ditu.

## Berezitasunak

- Ktrl+Space sakatu to/toggle benetako modifikatzaile+tekla bat etortzearekin; tekla mantenduz ez da bertan behera uzten, eta zuriune arruntak ez du eragiten
- Kodean sortutako audio-seinaleak abiarazteko/gelditzeko sintetizatuak (ez dago aktiborik behar); puntuazio-silunea soilik ez da txertatzen
- Motor lehenetsia SenseVoice-ra aldatu da (azkarragoa eta zehatzagoa CPUan, puntuazio integratua); ereduak eta protokoloak ukitu gabe
- Begiraleak 4 s behin egiaztatzen du: prozesuaren zuhaitzaren osasuna, BrokenPipe, 6016 ataka, konexioaren egoera eta huts egin duen zatia berrabiarazten du.
- CREATE_NO_WINDOW-rekin abiarazitako haurrak (ez dago kontsolaren leiho beltzetan); ezkutuko VBS abiarazte eta aukerako abiarazte automatikoa

## Azkar hasi

Gomendatua: deskargatu [sorta osoa modeloarekin, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), atera sistemako unitatetik kanpo eta exekutatu `启动语音输入.bat`.
Sakatu **Ctrl+Space** edozein sarrera-eremutan grabatzen hasteko, eta sakatu berriro testua txertatzeko.
Eskuzko adabakia: atera v2.6 client.zip / server.zip ofiziala eta SenseVoice eredua, exekutatu `git apply patch.diff` erroan (edo kopiatu `overlay/`), eta ondoren kopiatu `scripts/` instalazio erroan.
Ereduaren bidea: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Beharrezkoak

Windows v2.6 bezero/zerbitzari ofiziala eta SenseVoice-Small-ONNX ereduarekin (~ 414 MB, upstream bertsioetatik deskargatuta, hemen ez dago sartuta).

## Oharrak

- Ereduak eta exekutagarriak ez daude reposi honetan: iturburu-adabakiak eta script-ak soilik (dozena bat KB).
- Upstream berritzeek gainidazten dituzte gainjarri aldaketak eta berriro adabakia eskatzen dute; Ktrl+Space erreserbatuta dago, birmapa ezazu `config_client.py` lasterbideetan (adibidez, F9, Alt+Q).

## Lizentzia eta kredituak

Upstream HaujetZhao/CapsWriter-Offline MIT da; adabakiak eta script-ak hemen ere MIT dira - ikus IRAKURRI.md.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

