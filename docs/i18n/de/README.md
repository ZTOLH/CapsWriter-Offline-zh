[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · **Deutsch** · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline — verbesserte chinesische Edition (Ctrl+Leertaste)

Client-Quellcode-Patch plus Windows-Supervisor-/Autostart-Skripte für HaujetZhao/CapsWriter-Offline v2.6. Ersetzt CapsLock-Halten durch Ctrl+Leertaste-Umschalten und behebt Ausfälle nach Neustart, schwarze Fenster, fehlende Signaltöne und nicht selbstheilende Prozesse.

## Hauptfunktionen

- Ctrl+Leertaste zum Umschalten mit echter Modifikator+Taste-Erkennung; Halten bricht nicht ab, Leertaste ohne Ctrl bleibt normal
- Start-/Stopp-Signaltöne im Code synthetisiert (ohne Audiodateien); Stille fügt kein reines Satzzeichen ein
- Standard-Engine auf SenseVoice umgestellt (schneller/genauer auf CPU, eingebaute Zeichensetzung); Modelle und Protokoll unverändert
- Supervisor prüft alle 4 s Prozessbaum, BrokenPipe, Port 6016 und Verbindungen und startet gezielt neu
- Kindprozesse mit CREATE_NO_WINDOW (keine schwarzen Konsolen); versteckter VBS-Start und optionaler Autostart

## Schnellstart

Empfohlen: [Vollpaket mit Modell, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) außerhalb des Systemlaufwerks entpacken und `启动语音输入.bat` starten.
In einem Eingabefeld **Ctrl+Leertaste** drücken zum Starten, erneut zum Einfügen.
Manuell: offizielle v2.6 client.zip / server.zip und SenseVoice-Modell entpacken, im Root `git apply patch.diff` ausführen (oder `overlay/` kopieren), dann `scripts/` ins Installationsroot kopieren.
Modellpfad: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Systemanforderungen

Windows mit offiziellem Client/Server v2.6 und SenseVoice-Small-ONNX-Modell (~414 MB, vom Upstream separat herunterladen).

## Hinweise

- Modelle und Exes sind nicht enthalten — nur Quellpatches und Skripte (wenige Dutzend KB).
- Ein Upstream-Upgrade überschreibt overlay und erfordert erneutes Patchen; Ctrl+Leertaste ist reserviert, in shortcuts der config_client.py umbelegen (z. B. F9, Alt+Q).

## Lizenz und Nachweise

Upstream HaujetZhao/CapsWriter-Offline ist MIT; Patches und Skripte hier ebenfalls MIT, siehe README.md.

---

Alle Details, Screenshots und technische Hinweise finden Sie in [Vollständige chinesische Dokumentation](../../../README.md)
