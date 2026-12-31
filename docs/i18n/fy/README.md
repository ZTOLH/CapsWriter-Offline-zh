[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Sineeske ferbettere edysje (Ctrl+Space toggle)

Client boarne patch plus Windows supervisor / autostart skripts foar HaujetZhao / CapsWriter-Offline v2.6. Ferfangt hold-CapsLock-to-talk mei in Ctrl+Space-skeakel, en reparearret herstartfouten, konsolefinsters, ûntbrekkende oanwizings en net herstelde prosessen.

## Funksjes

- Ctrl+Space druk-om te wikseljen mei echte modifier+toets oerienkomst; hâld de kaai net ôfbrekke, en plain Space wurdt net beynfloede
- Synthesized start / stop audio cues generearre yn koade (gjin aktiva nedich); stilte allinnich foar ynterpunksje wurdt net ynfoege
- Standert motor oerskeakele nei SenseVoice (flugger en krekter op CPU, ynboude ynterpunksje); modellen en protokol ûnoantaaste
- Supervisor kontrolearret elke 4 s: prosesbeam sûnens, BrokenPipe, poarte 6016, ferbiningstatus, en start it mislearre diel opnij
- Bern lansearre mei CREATE_NO_WINDOW (gjin swarte konsole-finsters); ferburgen VBS opstarten en opsjoneel boot autostart

## Snelstart

Oanrikkemandearre: download de [folsleine bondel mei model, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrahearje bûten it systeemstasjon en útfiere `启动语音输入.bat`.
Druk op **Ctrl+Space** yn elk ynfierfjild om de opname te begjinnen, druk dan nochris om de tekst yn te foegjen.
Hânlieding patch: ekstrahearje offisjele v2.6 client.zip / server.zip en it SenseVoice-model, rinne `git apply patch.diff` yn 'e root (of kopiearje `overlay/`), kopiearje dan `scripts/` nei de ynstallaasje root.
Model paad: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Fersiken

Windows mei offisjele v2.6 client / server plus SenseVoice-Small-ONNX-model (~ 414 MB, ynladen fan streamopútjeften, hjir net opnommen).

## Notysje

- Modellen en útfierbere bestannen binne net yn dizze repo - allinich boarnepatches en skripts (in pear tsientallen KB).
- Upstream upgrades oerskriuwe overlay feroarings en fereaskje re-patching; Ctrl + Spaasje is reservearre, remap it yn `config_client.py` fluchtoetsen (bgl. F9, Alt + Q).

## Lisinsje en tankbewiis

Upstream HaujetZhao/CapsWriter-Offline is MIT; patches en skripts hjir binne ek MIT - sjoch README.md.

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

