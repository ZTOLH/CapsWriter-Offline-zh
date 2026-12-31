[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Ndryshimi i burimit të klientit plus skriptet e mbikëqyrësit / fillimit automatik të Windows për HaujetZhao/CapsWriter-Offline v2.6. Zëvendëson hold-CapsLock-to-talk me një ndërprerje Ctrl+Space, dhe korrigjon dështimet e rifillimit, dritaret e konsolesë, shenjat që mungojnë dhe proceset e pa rikuperuara.

## Karakteristikat

- Ctrl+Space shtyp-to-toggle me modifikator të vërtetë + key matching; mbajtja e çelës nuk anulohet, dhe plain Space është i paprekur
- Sinjalizimi i sinjaleve audio për fillimin/ndalesën e gjeneruar në kod (nuk nevojiten asete); nuk futet heshtje vetëm me shkronja
- Motori i paracaktuar u ndërrua në SenseVoice (më i shpejtë dhe më i saktë në CPU, interpunksion i integruar); modelet dhe protokolli të paprekur
- Mbikëqyrësi kontrollon çdo 4 sekonda: shëndetin e pemës së procesit, BrokenPipe, portën 6016, gjendjen e lidhjes dhe rifillojë pjesën e dështuar
- Fëmijët e nisur me CREATE_NO_WINDOW (pa dritare të zeza konsolë); VBS startup i fshehur dhe opsional boot autostart

## Filloni shpejt

Rekomandohet: shkarkoni [paketa e plotë me model, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), nxirrni jashtë diskut të sistemit dhe ekzekutoni `启动语音输入.bat`.
Shtypni **Ctrl+Space** në çdo fushë të hyrjes për të filluar regjistrimin, pastaj shtypni përsëri për të futur tekstin.
Ndryshimi manual: nxjerr v2.6 zyrtar client.zip / server.zip dhe modelin SenseVoice, drejto `git apply patch.diff` në rrënjë (ose kopjo `overlay/`), pastaj kopjo ZPT2Z në rrrënjën e instalimit.
Rruga e modelit: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Kërkesat

Windows me klient / server zyrtar v2.6 plus modeli SenseVoice-Small-ONNX (~ 414 MB, shkarkuar nga lëshimet e sipërme, nuk përfshihen këtu).

## Notat

- Modelet dhe ekzekutuesit nuk janë në këtë repo ⁇ vetëm korrigjimet burimore dhe skriptet (disa dhjetra KB).
- Përmirësimet e sipërme mbizotërojnë ndryshimet e mbështjelljes dhe kërkojnë ri-përshtatje; Ctrl + Hapësira është rezervuar, rihartojeni atë në shkurtore `config_client.py` (p.sh. F9, Alt + Q).

## Licenca & Kredite

Upstream HaujetZhao/CapsWriter-Offline është MIT; patches dhe skriptet këtu janë gjithashtu MIT ⁇ shih README.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

