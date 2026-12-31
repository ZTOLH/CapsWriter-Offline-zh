[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinesesch Enhanced Edition (Ctrl+Space Schalter)

Client Source Patch plus Windows Supervisor/Autostart Scripts fir HaujetZhao/CapsWriter-Offline v2.6. Ersetzt Hold-CapsLock-to-talk mat engem Ctrl+Space Schalter, a fixéiert nei Startfehler, Konsolfenster, fehlend Tipps an net erholte Prozesser.

## Features

- Ctrl+Space-Press-to-toggle mat realer Modifier+Key Matching; den Schlëssel hält net annuléiert, an einfach Space ass onberéiert
- Synthetiséiert Start-/Stop-Audiosignaler, déi am Code generéiert ginn (keng Assets néideg); nëmmen d'Punktuatiounsstëmmung gëtt net agefouert
- De Standardmotor ass op SenseVoice gewiesselt (séier a méi präzis op der CPU, agebaute Punktuatioun); Modeller a Protokoll net beréiert
- Supervisor iwwerpréift all 4 s: Prozess Bam Gesondheet, BrokenPipe, port 6016, Verbindung Staat, an ufänkt de gescheitert Deel
- Kanner gestart mat CREATE_NO_WINDOW (no schwaarz Konsolfensteren); verstoppt VBS Start an optional Boot Autostart

## Schnell Start

Recommandéiert: download [full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extrahéieren ausserhalb vum System Drive a lafen `启动语音输入.bat`.
Dréckt **Ctrl+Space** an engem Inputfeld fir d'Opnam ze starten, da dréckt nach eng Kéier fir den Text anzesetzen.
Manuell Patch: extrahéiert offiziell v2.6 client.zip / server.zip an de SenseVoice Modell, leeft `git apply patch.diff` am Root (oder kopéiert `overlay/`), kopéiert dann `scripts/` op d'Installatioun Root.
Modellwee: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## D'Erfuerderunge

Windows mat offiziellen v2.6 Client/Server plus SenseVoice-Small-ONNX Modell (~414 MB, erofgeluede vu Upstream Releases, net hei abegraff).

## Notzen

- Modeller an ausféierbar Dateien sinn net an dësem Repo ⁇ nëmmen Quell Patches a Skripte (e puer Dosende KB).
- Upstream Upgrades iwwerschreiwen d'Overlay Ännerungen an erfuerderen nei Patching; Ctrl+Space ass reservéiert, remapt et an `config_client.py` Shortcuts (zB F9, Alt+Q).

## Lizenz & Kreditt

Upstream HaujetZhao/CapsWriter-Offline ass MIT; Patches a Skripte hei sinn och MIT ⁇ kuckt README.md.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

