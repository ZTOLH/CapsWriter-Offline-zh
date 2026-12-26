[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space-kontakt)

Klientkildekodepatch plus Windows-overvågnings-/autostartskript til HaujetZhao/CapsWriter-Offline v2.6. Erstatter hold-CapsLock-for-at-tale med en Ctrl+Space-kontakt og retter genstartsfejl, konsolvinduer, manglende signaler og ikke-genoprettede processer.

## Hovedfunktioner

- Ctrl+Space-skift med ægte modifier+tast-matchning; at holde tasten annullerer ikke, og almindelig mellemrum påvirkes ikke
- Syntetiserede start-/stoplydsignaler genereret i koden (ingen ressourcer nødvendige); ingen stilhed med kun tegnsætning indsættes
- Standardmotor ændret til SenseVoice (hurtigere og mere præcis på CPU, indbygget tegnsætning); modeller og protokol uændrede
- Overvåger kontrollerer hvert 4. sekund: procestræets sundhed, BrokenPipe, port 6016, forbindelsestilstand og genstarter den fejlbehæftede del
- Barnprocesser startes med CREATE_NO_WINDOW (ingen sorte konsolvinduer); skjult VBS-autostart og valgfri opstart med systemet

## Hurtig start

Anbefalet: download [fuld pakke med model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), pak ud uden for systemdrevet og kør `启动语音输入.bat`.
Tryk **Ctrl+Space** i et hvilket som helst indtastningsfelt for at starte optagelsen, og igen for at indsætte teksten.
Manuel patch: pak officiel v2.6 client.zip / server.zip og SenseVoice-modellen ud, kør `git apply patch.diff` i roden (eller kopiér `overlay/`), og kopiér derefter `scripts/` til installationsroden.
Modelsti: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Systemkrav

Windows med officiel v2.6 klient/server samt SenseVoice-Small-ONNX-modellen (~414 MB, hentes fra upstream-udgivelser, ikke inkluderet).

## Noter

- Modeller og eksekverbare filer er ikke i dette repo — kun kildekodepatches og scripts (få titaller KB).
- Opstrømsopdateringer overskriver overlay-ændringer og kræver ny patchning; Ctrl+Space er reserveret, omtildel i `config_client.py` (f.eks. F9, Alt+Q).

## Licens og kreditering

Opstrøms HaujetZhao/CapsWriter-Offline er MIT; patches og scripts her er ligeledes MIT — se README.md.

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](../../../README.md)

