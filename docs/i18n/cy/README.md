[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Argraffiad Tsieinëeg Uwch CapsWriter-All-lein (Ctrl+Togl gofod)

Clyt ffynhonnell cleient ynghyd â sgriptiau goruchwyliwr / cychwyn awtomatig Windows ar gyfer HaujetZhao/CapsWriter-Offline v2.6. Yn disodli hold-CapsLock-to-talk gyda togl Ctrl+ Space, ac yn trwsio methiannau ailgychwyn, ffenestri consol, ciwiau coll a phrosesau heb eu hadfer.

## Mae'r nodweddion

- Ctrl+Space gwasgu-i-toglo gyda addasydd go iawn + paru bysell; nid yw dal yr allwedd yn canslo, ac nid yw Gofod plaen yn cael ei effeithio
- Ciwiau sain cychwyn/stopio wedi'u syntheseiddio a gynhyrchir yn y cod (nid oes angen asedau); ni roddir tawelwch atalnodi yn unig
- Newidiodd yr injan ddiofyn i SenseVoice (yn gyflymach ac yn fwy cywir ar y CPU, atalnodi adeiledig); modelau a phrotocol heb eu cyffwrdd
- Mae'r goruchwyliwr yn gwirio bob 4 s: prosesu iechyd coed, BrokenPipe, porthladd 6016, cyflwr cysylltiad, ac yn ailgychwyn y rhan a fethwyd
- Plant yn cael eu lansio gyda CREATE_NO_WINDOW (dim ffenestri consol du); cychwyn cudd VBS a cychwyn awtomatig cist dewisol

## Dechreuad cyflym

Argymhellir: lawrlwytho'r [bwndel llawn gyda model, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), echdynnu y tu allan i'r gyriant system a rhedeg `启动语音输入.bat`.
Pwyswch **Ctrl+Space** mewn unrhyw faes mewnbwn i ddechrau recordio, yna pwyswch eto i fewnosod y testun.
Clytiad llaw: echdynnu swyddogol v2.6 client.zip / server.zip a'r model SenseVoice, rhedeg `git apply patch.diff` yn y gwraidd (neu gopïo `overlay/`), yna copïwch `scripts/` i'r gwraidd gosod.
Llwybr model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Gofynion

Windows gyda chleient / gweinydd v2.6 swyddogol ynghyd â model SenseVoice-Small-ONNX (~ 414 MB, wedi'i lawrlwytho o ddatganiadau i fyny'r afon, heb eu cynnwys yma).

## Nodynnau

- Nid yw modelau a gweithredadwy yn y repo hwn - dim ond clytiau ffynhonnell a sgriptiau (ychydig ddwsinau KB).
- Mae uwchraddio i fyny'r afon yn trosysgrifo newidiadau troshaen ac angen ail-glytio; Mae Ctrl+Space wedi'i gadw, ei ail-fapio mewn llwybrau byr `config_client.py` (e.e. F9, Alt+Q).

## Cyfarwydded & Credyd

Mae HaujetZhao/CapsWriter-Offline i fyny'r afon yn MIT; mae clytiau a sgriptiau yma hefyd yn MIT — gweler README.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

