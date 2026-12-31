[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Чинҗа үсг- төрComment

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Replaces hold-CapsLock-to-talk with a Ctrl+Space toggle, and fixes restart failures, console windows, missing cues and unrecovered processes.

## Хоhн

- Ctrl+Space-түсҗ, тогдхнь эн модфикатор+клавиша нийлдсн; тугддг кедүнь автаһад, әмтә клавиша Space эс йовад
- Синтездсн чн/стоп аудио чигллтн кодт үүсгдҗ (нүцтә эд- эдлмүдәр дутна); лишнь пунктуациар үнгнә бәәдлиг медхлә
- Дефективн двигательнь SenseVoice-д шилжв (хутһр, CPU-н бәәдлтә, байрллһна төр); модельмүд болн протоколмуд энүг бәрҗ автн
- Supervisor checks every 4 s: process tree health, BrokenPipe, port 6016, connection state, and restarts the failed part
- CREATE_NO_WINDOW (нүүртә консолин терүлҗәннь бәәнә); VBS-н сѳгсн бәәдлтәһәр болн эндән өөрсдәр ик үзлтән

## Хоhн-хаҗа

Рекомендовано: скачать [полный пакет с моделью, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), извлечь из системного диска и запустить `启动语音输入.bat`.
ЗТПБЗCtrl+Space**
Мануальн җомга: эн официальный v2.6 client.zip / server.zip болн SenseVoice модель, запус `git apply patch.diff` тить в root (или копирова `overlay/` ть ), потом копир `scripts/` овать к установочному корню.
Модельн маршрут: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Нууцла

Windows with official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Нууц

- Модельн болн эксплуатационн файлнр эн репо-д бәәнә — чигннь сурһулин патчс болн скрипт (негәнә тоонд кедү десятки КБ).
- Уст-н нәрндврнь орҗигдсн бәәдлд, изменения в перекрытии надписываются и требуют повторного исправления; Ctrl+Space reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Лицензь

Upstream HaujetZhao/CapsWriter-Offline is MIT; patches and scripts here are also MIT — see README.md.

---

Хальмг улсин нерн болҗ, эннь хальмг келн-улсин гермүдин тускар келх. [Бүтэн Хялбаршуулсан Хятад README](../../../README.md)

