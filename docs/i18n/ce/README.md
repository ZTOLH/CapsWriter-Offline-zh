[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

#  ⁇ CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

 ⁇ Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Replaces hold-CapsLock-to-talk with a Ctrl+Space toggle, and fixes restart failures, console windows, missing cues and unrecovered processes.

## Функции

-  ⁇ Ctrl+Space-press-to-toggle with real modifier+key matching; holding the key does not cancel, and plain Space is unaffected. Ctrl + Space-press to toggle with real modificator + key matching; keeping the key doesn't cancel, and Plain Space is unaffected.
-  ⁇ Synthesized start/stop audio cues generated in code (no assets needed); punctuation-only silence is not inserted
-  ⁇ Default engine switched to SenseVoice (faster and more accurate on CPU, built-in punctuation); models and protocol untouched
-  ⁇ ️ ⁇ ️ ⁇ 🏻 ⁇ 🏼 ⁇ ️ ⁇ 🏼 ⁇ 🏼 ⁇ ♀️ ⁇ ♂️ ⁇ 🏼 ⁇ 🏼 ⁇ ♂️
-  ⁇ Children launched with CREATE_NO_WINDOW (no black console windows); hidden VBS startup and optional boot autostart

## Quick Start

 ⁇ https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip, extract outside the system drive and run `启动语音输入.bat`.
 ⁇ ️ ⁇ ️ ⁇ 🏻 ⁇ ️ ⁇ 🏼 ⁇ ️ ⁇ 🇪 ⁇ 🇪 ⁇ 🏼 ⁇ 🇪 ⁇ ⁇ 🇪 ⁇ 💪 ⁇ 🇪 ⁇ 
 ⁇ ️ Manual patch: extract official v2.6 client.zip / server.zip and the SenseVoice model, run `git apply patch.diff` in the root (or copy `overlay/`), then copy `scripts/` to the install root.
 ⁇ ⁇ ⁇ 

## Рекомендации

 ⁇ Windows with official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Ноты

-  ⁇ Only source patches and scripts (a few dozen KB).
-  ⁇ ️ Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Licence & Credits

 ⁇ Upstream HaujetZhao/CapsWriter-Offline is MIT; patches and scripts here are also MIT ⁇ see README.md.

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

