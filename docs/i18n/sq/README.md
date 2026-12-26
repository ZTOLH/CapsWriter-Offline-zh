[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Klient i shtresës së shkarkimit plus Windows supervisor / autostart skriptet për HaujetZhao/CapsWriter-Offline v2.6. zëvendëson hold-CapsLock-to-talk me një Ctrl + Space ndërprerë, dhe fiksion të dështimeve të rifillimit, dritarë konsolës, gjigje të mungonshme dhe procese të pashëruara.

## Karakteristikat

- Ctrl+Space shtyp-për t'u bashkuar me modifikatorin e vërtetë + pasojë e çelës; mbajtja e çeljes nuk anulon, dhe hapësira e thjeshtë është pa ndikuar
- Sindikime audio të sintetizuar start/stop të gjeneruara në kod (nuk kërkohen aktive); nuk futet heshtje vetëm me pikëpyetje
- Motori i domosdoshëm u ndërrua në SenseVoice (më shpejt dhe më saktë në CPU, shënim të integruar); modelet dhe protokolli nuk preken
- Supervisori kontrollon çdo 4 sekonda: shëndetin e pemës së procesit, BrokenPipe, port 6016, gjendjen e lidhjes dhe rifillojnë pjesën e dështuar
- Fëmijët filluan me CREATE_NO_WINDOW (të pa dritaret e zeza të konsolës); fillimi i fshehur i VBS dhe fillimi automatik i fillimit opcional

## Filloni shpejt

Rekomandohet: shkarkoni [paketin e plotë me model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), nxjerrni jashtë diskut të sistemit dhe drejtohni `启动语音输入.bat`.
Shtypni **Ctrl+Space** në çdo fushë hyrje për të filluar regjistrimin, pastaj shtypni përsëri për të futur tekstin.
Patch manual: nxjerrni v2.6 zyrtar client.zip / server.zip dhe modeli SenseVoice, drejtohuni `git apply patch.diff` në rrënjë (ose kopjoni `overlay/`), pastaj kopjoni ZTF2Z në rrrën e instalimit.
Rruga e modelit: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Kërkesat

Windows me klient / server zyrtar v2.6 plus model SenseVoice-Small-ONNX (~ 414 MB, shkarkuar nga versionet e sipërme, nuk përfshihet këtu).

## Notat

- Modelet dhe ekzekutueshmjet nuk janë në këtë repo ⁇ vetëm patches burimi dhe skripte ( disa dhjetra KB).
- Përmirësimet e sipërme mbikëqyrin ndryshimet e mbiplasjes dhe kërkojnë riparimin; Ctrl+Space është i rezervuar, ri-mapp atë në shkurtrafshikjet `config_client.py` (p.sh. F9, Alt+Q).

## Licenca & Kredite

Upstream HaujetZhao/CapsWriter-Offline është MIT; shenja dhe skriptimet këtu janë gjithashtu MIT ⁇ shih README.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

