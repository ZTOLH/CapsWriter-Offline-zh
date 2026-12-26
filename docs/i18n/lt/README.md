[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline kinų versija (KTRL+Space)

Kliento šaltinio pataisa ir Windows priežiūra/autostart skriptas HaujetZhao/CapsWriter-Offline v2.6. Pakeičia "Hold CapsLock to talk" per Ctrl+Space jungimą, ir ištaisys atkurimo nesėkmes, konsolės langus, trūkstamus signalus ir neatgautų procesus.

## Įvairūs požymiai

- Ctrl+Space spausdinimas su tikru modifikuotoju+klopio suderinimu; raktas laikantis neatsišauna, o paprastasis erdvė nepažeidžiamas
- Sintezuoti start/stop garso signalai, sukurta kodu (nėra reikalingos priemonės); neįtraukiama tik interpunkcijos tyla
- Pagalvokinis variklis persikeitė į "SenseVoice" (spartesnis ir tikslesnis CPU, įmontuotas interpunktavimas); modeliai ir protokolas nepažeisti
- Kontroleris tikrinia kiekvieną 4 sekundes: procesinio medžio būklę, BrokenPipe, 6016 portuvą, ryšio būseną ir atkuria nesėkmingą dalį
- Vaikai pradėti su CREATE_NO_WINDOW (be juodųjų konsolų langų); slapta VBS pradžia ir pasirinktinais startas automatiškai

## Greitas pradžia

Rekomenduojama: atsisiųsti [pilnas paketas su modeliu, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ištraukti iš sistemos disko ir paleisti `启动语音输入.bat`.
Įvesti įrašą į bet kurį įvedimo lauką stuminkite **Ctrl+Space**, o tada vėl stuminkite tekstą.
Rėminio pataisymas: ištraukite oficialų v2.6 client.zip / server.zip ir SenseVoice modelį, paleiskite `git apply patch.diff` šakne (arba kopijuokite `overlay/`), tada kopiruokite `scripts/` į įrengimo šakną.
Modelo kelias: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Reikalavimas

Windows su oficialiam v2.6 klientui/serveriui ir SenseVoice-Small-ONNX modeliu (~414 MB, atsisiunčiamas iš pirminio srauto versijų, čia neįtrauktas).

## Pastabos

- Modelis ir vykdomi ne šiame repo ⁇ tik šaltinio pataisas ir skriptas (kilgai dešimčiai KB).
- Išankstiniai atnaujinimai perrašoma pakeitimai, susiję su viršutiniu pakrašu ir reikalauja atsispirti; Ctrl+Space yra rezervuotas, jį perkartuoti `config_client.py` skersmenyse (pvz., F9, Alt+Q).

## Licencijos ir kreditai

Išplaukiant HaujetZhao/CapsWriter-Offline yra MIT; čia patches ir skriptas taip pat yra MIT ⁇ žr. README.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

