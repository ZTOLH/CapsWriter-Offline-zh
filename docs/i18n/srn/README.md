[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinees Verbeterde Editie (Ctrl+Spatie omschakelen)

Kliënt-bronpatch plus Windows supervisor/autostart scripts fu HaujetZhao/CapsWriter-Offline v2.6 Erseigi a hold-CapsLock-to-talk nanga wan Ctrl+Spasi-switifasi, èn e fiksi reboot fayo, konsole wini, mankeri sani di de na ini en èn no-recover prosessi.

## Feiti

- Ctrl+Spasi-presi fu meki wan skowru nanga a tru modifier+toets match; te yu e hori na tapu a toes no annuleert, èn normali Spasi no abi krakti tapu
- Sintetis fu audio start/stop-cues di ben de ini a kodon (no abi furu sani fanowdu); no seti wan silenti nanga teken
- A defa-enjin kon na SenseVoice (noiti moro leki dati, nanga bun-ati opname); den waktiman èn a protokol no e kenki
- A supervisor e luku ala 4 s: a bun-ati fu a prosessi-tree, BrokenPipe, portu 6016, konnektiestatus, èn a e restart a failed parti
- Den pikin ben de lansi nanga CREATE_NO_WINDOW (no wan srafu konsole-fenster); VBS starto gi den no si èn opsjoneel autostart

## Start

Rekomendashon: meki download fu a [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), poti na ini wan tra parti fu a system drive èn luku `启动语音输入.bat`.
Druk na **Ctrl+SpaceZTPBz in een willekeurig invoerveld om te beginnen met opnemen, dan druk nogmaals om de tekst in te voegen.
Manus-patch: poti a 2.6-versi client.zip / server.zip nanga a SenseVoice-model, meki `git apply patch.diff` na ini a root (of kopiëer `overlay/`), dan kopiër `scripts/` na den install-root.
A nen fu a fosi model ben de `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Reki

Windows nanga a wrokoman v2.6 kliënt/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Noti

- Models nanga executables no de na ini a repo — nomo source patch's and scripts (a few dozen KB).
- Upstream-updates e skrifi a kopi fu den kenki di de na ini a skin èn den no man meki wan reti-ati patch; Ctrl+Spasi is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Lisensi & Credits

Upstream HaujetZhao/CapsWriter-Offline de MIT; den patch nanga skript na ini disi de tu MIT — si README.md.

---

Fu moro deki-ati, screenshots nanga furu tra sani, luku a wiki fu [Futu Simplified Chinese README](../../../README.md)

