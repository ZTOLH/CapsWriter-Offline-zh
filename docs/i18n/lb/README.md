[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline chinesesch Verstäerkung (Ctrl+Space Towgle)

Client Quellpatch plus Windows Supervisor/Auto Start Skript fir HaujetZhao/CapsWriter-Offline v2.6. Ersetzt hold-CapsLock-to-talk mat engem Ctrl+Space Touggle, a fixéiert Neustartfehler, Konsolfenster, verluer Signaler an net erholt Prozesser.

## Features

- Ctrl+Space Press-to-Toggle mat realen Modifier+Schlüssel Match; Halt de Schëlder net annuléiert, an einfach Plaz ass net beaflosst
- Synthetesch Start/Stop Audio Signaler generéiert an Code (nicht Assets gebraucht); nëmmen d'Punktuéierung-Still ass net uginn
- Standardmotor op SenseVoice gestuerwen (schneller a méi präzis op der CPU, e gebaut Punktur); Modeller an Protokoll net beréiert
- Den Supervisor kontrolléiert all 4 S: Prozessbaumgesundheet, BrokenPipe, Port 6016, Verbindungszäit, an de gescheitene Deel erëmstart
- Kanner mat CREATE_NO_WINDOW gestart (keen schwaarzen Konsolfenster); verstoppt VBS Start an optionell Autostart Boot

## Schnell Start

Recommandéiert: Download de [Full Bundle mat Modell, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extrahéieren ausserhalb vum System Drive an lafen `启动语音输入.bat`.
Dréckt **Ctrl+Space** an all Inputfeld fir d'Aufnahme ze starten, dann dréit nach eng Kéier fir den Text opzehuelen.
Manuell Patch: extrahéiert offiziell v2.6 client.zip / server.zip an de SenseVoice Modell, lafen `git apply patch.diff` an der Wuerzel (oder kopéieren `overlay/`), dann kopéieren ZTF2Z op d'Installatioun Wuerzel.
Modellwee: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## D'Erfuerderunge

Windows mat offizieller Client/Server v2.6 plus SenseVoice-Small-ONNX Modell (~414 MB, aus Upstream Verëffentlechungen erofgelueden, net hei abegraff).

## Notzen

- Modeller an Exekutabel sinn net an dësem repo ⁇ nëmmen Quellpatches a Skript (e puer Dutzend KB).
- Upstream Upgrades iwwerschreiwen d'Verännerungen vun der Iwwerlagerung an erfuerderen nei Patch; Ctrl+Space ass reservéiert, remap et an `config_client.py` Schnëttwierker (zB F9, Alt+Q).

## Lizenz & Kreditt

Upstream HaujetZhao/CapsWriter-Offline ass MIT; Patches an Skript hei sinn och MIT ⁇ kuckt README.md.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

