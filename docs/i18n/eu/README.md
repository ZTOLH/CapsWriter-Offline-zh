[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline txinerazko edizio hobetua (Ctrl+Espazioaren aldaketa)

HaujetZhao/CapsWriter-Offline v2.6-rentzako Windows Supervisor / Autostart gidoia gehi bezeroaren iturburuaren patxa. Ctrl + Space etengailu batekin hold-CapsLock-to-talk ordezkatzen du, eta berriro martxan jartzeko akatsak, kontsolaren leihoak, falta diren pistak eta berreskuratu gabeko prozesuak konpontzen ditu.

## Berezitasunak

- Ctrl+Espazio sakatu, benetako modifikatzailea+teklatuaren parekidetasunarekin aldatzeko; tekla mantenduz ez da ezeztatzen, eta espazio arrunta ez da eragiten
- Hasiera / gelditzeko audio-seinale sintetizatuak kodean sortutakoak (ez da beharrezkoa baliabiderik); puntuazio-soilik isiltasuna ez da txertatzen
- Ahalmen gabeko motorra SenseVoice-ra pasatu da (azkarragoa eta zehatzagoa CPUan, puntuazioa barne); ereduak eta protokoloa ukitu gabe
- Supervisor 4 s behin egiaztatzen du: prozesua zuhaitza osasuna, BrokenPipe, 6016 portu, konexio egoera, eta huts egin zati berrabiarazi
- Haurrak CREATE_NO_WINDOW-rekin abiarazten dira (kontsolaren leiho beltzik ez); VBS hasiera ezkutatua eta aukerako martxan jartze automatikoa

## Azkar hasi

Gomendatzen da: deskargatu [pakete osoa ereduarekin, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), atera sistemako diskotik eta exekutatu `启动语音输入.bat`.
Sakatu **Ctrl+Space** edozein sarrera eremutan grabatzen hasteko, eta gero sakatu berriro testua txertatzeko.
Eskuz egindako patch-a: extract official v2.6 client.zip / server.zip eta SenseVoice eredua, `git apply patch.diff` martxan jarri erroan (edo kopiatu `overlay/`), eta ondoren kopiatu ZPT2Z instalazio erroan.
Modeloaren ibilbidea: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Beharrezkoak

Windows v2.6 bezero/zerbitzari ofizialarekin eta SenseVoice-Small-ONNX ereduarekin (~414 MB, aurreko argitalpenetatik deskargatua, hemen ez dago barne).

## Oharrak

- Modeloak eta exekutagarriak ez daude errepertorio honetan ⁇ soilik sorburu patch-ak eta gidoia (dozena batzuk KB).
- Aurrerako eguneratzeek gainjartze aldaketak gainidazten dituzte eta berriro konpondu behar dira; Ctrl+Espazioa erreserbatuta dago, `config_client.py` lasterbideetan birmapa ezazu (adibidez F9, Alt+Q).

## Lizentzia eta kredituak

Upstream HaujetZhao/CapsWriter-Offline MIT da; patch eta gidoiak ere MIT dira ⁇ ikusi README.md.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

