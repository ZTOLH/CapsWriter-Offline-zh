[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Заменяет hold-CapsLock-to-talk с Ctrl+Space toggle, и исправляет рестартовые неудачи, консольные окна, отсутствующие указания и невозвращенные процессы.Заменяет Hold-CapSlock-то-Talk с Ctl+Space точкей переключения, и устраняет рестартовочные неудач, консоли вендов, отсуствовающих указаний и невостребованных процессов.

## Функции

- Ctrl + Space press-to-toggle with real modifier + key matching; holding the key does not cancel, and plain Space is unaffected
- Синтезирани старт/стоп аудио сигнали генерирани в код (без активи); само пунктуационно мълчание не е вмъкнато
- Default engine switched to SenseVoice (faster and more accurate on CPU, built-in punctuation); models and protocol untouched
- Supervisor checks every 4 s: process tree health, BrokenPipe, port 6016, connection state, and restarts the failed part - Apache Web Server
- Children launched with CREATE_NO_WINDOW (no black console windows); hidden VBS startup and optional boot autostart

## Quick Start

Recommended: download the [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract outside the system drive and run `启动语音输入.bat`.
Press **Ctrl + SpaceZTPBz in any input field to start recording, then press again to insert the text.
Куьйга патч: официалан v2.6 client.zip / server.zip а, SenseVoice модель а схьаяккха, `git apply patch.diff` орамехь дӀаяхьа (я `overlay/` копировать е), тӀаккха `scripts/` копировать е инсталляцин орамехь.
Model path: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Рекомендации

Windows with official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Ноты

- Модель и исполняемые файлы не находятся в этом репо — только источниковые патчи и скрипт (несколько десятков КБ).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Licence & Credits

Upstream HaujetZhao/CapsWriter-Offline is MIT; patchs and scripts here are also MIT — see README.md.

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

