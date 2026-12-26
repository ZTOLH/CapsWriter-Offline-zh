[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Cyfyngedig Saesneg (Ctrl+Space toggle)

Mae'r ffynhonnell o ffasiwn cleient yn ogystal â sgriniau arweiniol/autostart Windows ar gyfer HaujetZhao/CapsWriter-Offline v2.6. Yn lleoli cadw-CapsLock-to-talk gyda newid Ctrl+Space, ac yn datrys camgymeriadau ailgychwyn, ffenestri console, syth sydd wedi colli syth a phrosesau heb eu adfer.

## Mae'r nodweddion

- Ctrl+Space pres-to-toggle gyda'r modifier + allweddol cyfateb gwirioneddol; nid yw cadw'r tasg yn anuffuso, ac mae'r lle syml ddim yn cael ei effeithio
- Mae'r ddolen hon yn cynnwys y nodweddion sy'n cael eu defnyddio i wneud cais am y wybodaeth sydd wedi'u rhoi ar gael.
- Mae'r ennydd default wedi newid i SenseVoice (mae'n gyflymach ac yn fwy cywir ar CPU, ponctuation wedi'i adeiladu); modelau a phrotokoll heb eu golli
- Mae'r archwilio yn edrych bob 4 s: iechyd y coed prosesu, BrokenPipe, port 6016, cyflwr cysylltiad, a thatrys y rhan ddi-drosedd
- Gweithredol gan blant gyda CREATE_NO_WINDOW (dim ffenestri console ddu); dechrau VBS cudd a thraws awtomatig boot dewisol

## Dechreuad cyflym

Cynghorir: lawrlwytho'r [bwnc llawn gyda model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), tynnu allan o'r draf system a rhedeg `启动语音输入.bat`.
Preswch **Ctrl+Space** mewn unrhyw lefydd mynediad i ddechrau cofnodi, yna preswch eto i osod y testun.
Patch llaw: tynnu'r v2.6 swyddogol client.zip / server.zip a'r model SenseVoice, rhedeg `git apply patch.diff` yn y gwreidd (neu copi `overlay/`), yna copio `scripts/` i'r gwreidd gosod.
Y ffordd modeil: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Gofynion

Windows gyda phlant/serwr swyddogol v2.6 a model SenseVoice-Small-ONNX (~414 MB, wedi'i lawrlwytho o ryddhau uwchradd, nid yw'n cael ei gynnwys yma).

## Nodynnau

- Modelau a gweithredadwyedd nid yn y repo hwn ⁇ dim ond patchiau ffynhonnell a sgriptiau (gan ychydig ddeg o KB).
- Mae uwchraddio cynradd yn ysgaru newidiadau y gorchuddion a'i angen i'w patch eto; mae Ctrl+Space wedi ei gadw, ail-mapasu mewn cyflymuadau `config_client.py` (e.e. F9, Alt+Q).

## Cyfarwydded & Credyd

Mae HaujetZhao/CapsWriter-Offline yn MIT; mae patches a sgriptiau yma hefyd yn MIT ⁇ gweler README.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

