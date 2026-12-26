[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Китай версия (Ctrl+Space запись)

HaujetZhao/CapsWriter-Offline v2.6 патал source patch + Windows daemon. «CapsLock авун» чӏалдиз «Ctrl+Space сад клик башла, кьведлагьай акъуд» галаз патал, перезапуск, сия пенжере ва процессдин гъавур тахьун тӏахсана.

## Функциялар

- Ctrl+Space запись toggle, modifier+key точный matching; авун cancel ийизвач
- Башла/акъуд коддиз сигнал, аудио файл авач; тышикьда пунктуация авач
- SenseVoice engine (CPU-диз кьацӏур ва точный, пунктуация авай)
- Daemon 4 с чине процесс, BrokenPipe, порт 6016 ва connection тест ийида
- CREATE_NO_WINDOW, консольдин сия пенжере авач; vbs hidden + автозапуск

## Ваддик Башлаву

[Модель галаз пагьав (553 MB)](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ачир, `启动语音输入.bat` клик.
Са вахт лагьай //!: **Ctrl+Space** ягъиз, кьведлагьай тестиз.
Кьилдин patch: `git apply patch.diff`, `overlay/` ва `scripts/`.
Модель: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Талабар

Windows; v2.6 client/server + SenseVoice-Small-ONNX (~414 MB, repo-да авач).

## Кьетӏен ахвар

- Модель ва exe repo-да авач, тек patch ва scripts.
- Upstream версия обновления overlay чикӏида; `config_client.py` shortcuts патал.

## Лицензия ва рахмет

Upstream MIT; patch ва scripts MIT, README.md.

---

Вириrolysis Details, сиретар ва тафсифат патал [Китай чӏалдин сад-сад README](../../../README.md)

