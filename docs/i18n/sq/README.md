[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Edicioni i përmirësuar kinez jashtë linje (Ctrl+Space ndërrimi)

Patch burimi i klientit plus skriptet e mbikëqyrësit/autostart të Windows për HaujetZhao/CapsWriter-Offline v2.6. Zëvendëson hold-CapsLock-to-talk me një çelës Ctrl+Space dhe rregullon dështimet e rinisjes, dritaret e konsolës, sinjalet e munguara dhe proceset e parikthyera.

## Karakteristikat

- Ctrl+Space shtypni për të ndërruar me përshtatjen reale të modifikuesit+çelës; mbajtja e çelësit nuk anulon dhe Hapësira e thjeshtë nuk ndikohet
- Sintetizimi i sinjaleve audio të fillimit/ndalimit të krijuar në kod (nuk nevojiten asete); heshtja vetëm me shenja pikësimi nuk është futur
- Motori i parazgjedhur kaloi në SenseVoice (më i shpejtë dhe më i saktë në CPU, shenja pikësimi e integruar); modelet dhe protokolli i paprekur
- Mbikëqyrësi kontrollon çdo 4 sekonda: shëndetin e pemës së procesit, BrokenPipe, portin 6016, gjendjen e lidhjes dhe rinis pjesën e dështuar
- Fëmijët e lëshuar me CREATE_NO_WINDOW (pa dritare të zeza të konsolës); nisja e fshehur e VBS dhe nisja automatike opsionale

## Filloni shpejt

Rekomandohet: shkarkoni [paketën e plotë me modelin, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), nxirrni jashtë diskut të sistemit dhe ekzekutoni `启动语音输入.bat`.
Shtypni **Ctrl+Space** në çdo fushë hyrëse për të filluar regjistrimin, më pas shtypni përsëri për të futur tekstin.
Patch manual: nxirrni versionin zyrtar të v2.6 client.zip / server.zip dhe modelin SenseVoice, ekzekutoni `git apply patch.diff` në rrënjë (ose kopjoni `overlay/`), më pas kopjoni `scripts/` në rrënjën e instalimit.
Rruga e modelit: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Kërkesat

Windows me klient/server zyrtar v2.6 plus model SenseVoice-Small-ONNX (~414 MB, i shkarkuar nga versionet në rrjedhën e sipërme, nuk përfshihet këtu).

## Notat

- Modelet dhe ekzekutuesit nuk janë në këtë depo - vetëm arna dhe skriptet burimore (disa dhjetëra KB).
- Përmirësimet në rrjedhën e sipërme mbishkruajnë ndryshimet e mbivendosjes dhe kërkojnë ri-patching; Ctrl+Hapësira është e rezervuar, rimarrë atë në shkurtoret `config_client.py` (p.sh. F9, Alt+Q).

## Licenca & Kredite

Upstream HaujetZhao/CapsWriter-Offline është MIT; arna dhe skriptet këtu janë gjithashtu MIT - shikoni README.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

