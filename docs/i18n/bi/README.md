[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter- Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch blong source client mo Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Replaces hold-CapsLock-to-talk with a Ctrl+Space toggle, and fixes restart failures, console windows, missing cues and unrecovered processes.

## Feature

- Ctrl+Space-prese-to-toggle with real modifier+key matching; holding the key does not cancel, and plain Space is unaffected
- Synthesized start/stop audio cues generated in code (no assets needed); silence-only punctuation is not inserted
- Default engine switched to SenseVoice (faster and more accurate on CPU, built-in punctuation); models and protocol untouched
- Supervisor i checkem taem 4: process tree health, BrokenPipe, port 6016, connection state, and restarts the failed part
- Children i start long CREATE_NO_WINDOW (no black konsole fenestr); VBS startup i save go hem, mo boot autostart i no moa stap

## Start

Recommended: download the [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract outside the system drive and run `启动语音输入.bat`.
Pres **Ctrl+SpaceZTPBz long wan field blong input blong start recording, from we pres wetem i save insert text.
Manual patch: extract official v2.6 client.zip / server.zip and the SenseVoice mode `git apply patch.diff` l, run in the root (or `overlay/` copy ), then cop `scripts/` y ZT2Z to the install root.
Model path: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requirements

Windows with official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Not blong

- Models and executables no i long hem — nomo source patches mo scripts (some dozen KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Lisensi mo Credits

Upstream HaujetZhao/CapsWriter-Offline i MIT; patch mo script blong hem oli long MIT — see README.md.

---

For more details, screenshots and full documentation, see the [Full Simplified Chinese README](../../../README.md)

