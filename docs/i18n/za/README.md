[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Vahgun Gyakgaep (Ctrl+Space Geizswd)

Gin yinz HaujetZhao/CapsWriter-Offline v2.6 caeuq Windows daemon. Cingq giz Ctrl+Space sij, giz daengx cawx; gvanz mbouj saed, mbinz laj mbouj miz, gizhwnq mbouj ndaej gizcawx.

## Sawfungz

- Ctrl+Space giz ndei sij/cawx, mbouj ndaej giz haeh
- Sij/cawx miz seng ndei, mbouj saeuq senz; mbouj miz seng mbouj gemh
- Sij ndei SenseVoice (CPU vaih cingq ndei, miz dauhgeiq)
- Daemon 4 miz giemq proses, BrokenPipe, port 6016, cingq gizhwnq
- CREATE_NO_WINDOW mbouj miz mbinz laj; vbs mbouj miz

## Sijmiz Daegbied

Dawz [baugvangq miz model (553 MB)](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), cingqcingq giz `启动语音输入.bat`.
Youq mbinz sij **Ctrl+Space** gangj, giz daengx cawx.
Gin fungz: `git apply patch.diff`, caeuq `scripts/` caeuq `overlay/`.
Model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Sawjyauzgiuz

Windows; v2.6 caeuq SenseVoice-Small-ONNX (~414 MB, mbouj youq ndaw repo).

## Cingjgeiz

- Model caeuq exe mbouj youq ndaw repo, cij miz gin yinz caeuq scripts.
- Gengq upstream cingq gin fungz gvaq; Ctrl+Space saeuq cingq giz `shortcuts`.

## Cingzsaep caeuq Gunghcienz

Upstream MIT; gin yinz caeuq scripts MIT, yiemq README.md.

---

Gyawj haeh saedsaeh, dozsiengz caeuq vwnzsaenq daegbied, yiemq [Vahcuengh Genzcienz README](../../../README.md)

