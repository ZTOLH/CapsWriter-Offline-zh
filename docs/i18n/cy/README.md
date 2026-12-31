[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch ffynhonnell y cleient ynghyd â sgriptiau goruchwyliwr/cychwyn awtomatig Windows ar gyfer HaujetZhao/CapsWriter-Offline v2.6. Mae'n disodli hold-CapsLock-to-talk gyda togl Ctrl+Space, ac yn datrys methiannau ailgychwyn, ffenestri consol, nodweddion sy'n colli a phrosesau heb eu hadfer.

## Mae'r nodweddion

- Ctrl+Space pwys-i-toggle gyda modifier + allweddol cyfatebol go iawn; nid yw cadw'r allwedd yn ganslo, ac nid oes unrhyw effaith ar y lle syml
- Nodweddion sain cychwyn / stopio synthetig a gynhyrchir mewn cod (nid oes angen asedau); nid yw distawrwydd sy'n cael ei roi i mewn
- Mae'r peiriant diffygol yn cael ei newid i SenseVoice (mwy cyflym ac yn fwy cywir ar y CPU, ponctio wedi'i adeiladu); modelau a phrotokol heb eu cyffwrdd
- Mae goruchwyliwr yn gwirio bob 4 s: iechyd coed proses, BrokenPipe, porthladd 6016, cyflwr cysylltiad, ac yn ailgychwyn y rhan methu
- Mae plant yn cael eu lansio gyda CREATE_NO_WINDOW (dim ffenestri consol du); cychwyn VBS cudd a chychwyn awtomatig boot dewisol

## Dechreuad cyflym

Cynghorir: lawrlwytho'r [bwnclen llawn gyda model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), tynnu allan o driw y system a rhedeg `启动语音输入.bat`.
Pwyswch **Ctrl+Space** mewn unrhyw faes mewnbwn i ddechrau recordio, yna pwyswch eto i fewnosod y testun.
Patch llaw: echdynnu swyddogol v2.6 client.zip / server.zip a'r model SenseVoice, rhedeg `git apply patch.diff` yn y gwreiddyn (neu gopïo `overlay/`), yna copïo `scripts/` i'r gwreiddynt gosod.
Llwybr y model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Gofynion

Windows gyda chlient / gweinyddwr swyddogol v2.6 ynghyd â model SenseVoice-Small-ONNX (~ 414 MB, wedi'i lawrlwytho o ryddhau uwchraddol, nad yw'n cael ei gynnwys yma).

## Nodynnau

- Nid yw modelau a ffeiliau gweithredol yn y repo hwn ⁇ patches ffynhonnell a sgriptiau (fechan ddwsinau KB) yn unig.
- Mae uwchraddiadau i fyny'r strwythur yn gorlleisio newidiadau gor-gwrando ac yn gofyn am ail-faddasu; Ctrl+Space yn cael ei gadw, a'i ail-mapio mewn byrffyrdd `config_client.py` (e.e. F9, Alt+Q).

## Cyfarwydded & Credyd

Upstream HaujetZhao/CapsWriter-Offline yw MIT; mae patches a sgriptiau yma hefyd yn MIT ⁇ gweler README.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

