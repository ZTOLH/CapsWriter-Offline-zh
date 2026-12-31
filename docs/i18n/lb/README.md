[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinesesch Enhanced Edition (Ctrl+Space Toggle)

Client Quell Patch plus Windows Supervisor / Autostart Scripte fir HaujetZhao / CapsWriter-Offline v2.6. Ersetzt Hold-CapsLock-to-Talk mat engem Ctrl+Space Toggle, a fixéiert Neistartfehler, Konsolfenster, fehlend Hiweiser an net erholl Prozesser.

## Features

- Ctrl+Space dréckt fir ze wiesselen mam richtege Modifikateur + Schlësselmatching; de Schlëssel hält annuléiert net, a Einfache Raum ass net beaflosst
- Synthetiséiert Start / Stop Audio Cues am Code generéiert (keng Verméigen néideg); Punktuatioun-nëmmen Rou ass net agebaut
- Default-Moteur gewiesselt op SenseVoice (méi séier a méi präzis op CPU, agebaute Punctuatioun); Modeller a Protokoll onberéiert
- De Supervisor iwwerpréift all 4 s: Prozess Bam Gesondheet, BrokenPipe, Port 6016, Verbindungszoustand, a restart de gescheiterten Deel
- Kanner lancéiert mat CREATE_NO_WINDOW (keng schwaarz Konsolfenster); verstoppt VBS Startup an fakultativ Boot Autostart

## Schnell Start

Recommandéiert: Luet de [voll Bündel mat Modell, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) erof, extrahéiert ausserhalb vum System Drive a lafen `启动语音输入.bat`.
Dréckt **Ctrl+Space** an all Inputfeld fir opzehuelen, dréckt dann nach eng Kéier fir den Text anzeginn.
Manuell Patch: Extrait offiziell v2.6 client.zip / server.zip an de SenseVoice Modell, lafen `git apply patch.diff` an der Root (oder kopéiert `overlay/`), kopéiert dann `scripts/` op d'Installatiounsroot.
Modell Wee: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## D'Erfuerderunge

Windows mat offiziellen v2.6 Client / Server plus SenseVoice-Small-ONNX Modell (~ 414 MB, erofgeluede vun Upstream Releases, net hei abegraff).

## Notzen

- Modeller an ausführbar sinn net an dësem Repo - nëmme Quellpatches a Skripte (e puer Dutzend KB).
- Upstream Upgrades iwwerschreiwe Overlay Ännerungen a verlaangen nei Patching; Ctrl + Space ass reservéiert, remap et an `config_client.py` Ofkiirzungen (zB F9, Alt + Q).

## Lizenz & Kreditt

Upstream HaujetZhao/CapsWriter-Offline ass MIT; Patches a Skripte hei sinn och MIT - kuckt README.md.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

