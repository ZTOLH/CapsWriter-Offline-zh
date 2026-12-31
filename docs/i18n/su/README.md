[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Cina Enhanced Edition (Ctrl+Space toggle)

Patch sumber klien plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Ngagantikeun hold-CapsLock-to-talk kalawan Ctrl+Space toggle, sarta ngalereskeun gagal restart, jandela konsol, cue anu leungit jeung prosés nu teu cageur.

## Fitur-fitur

- Ctrl+Space pencét-to-toggle jeung nyata modifier+key cocog; nahan kenop teu ngabatalkeun, sarta polos Space henteu kapangaruhan
- Nyintésis mimiti / eureun sinyal audio dihasilkeun dina kode (euweuh aset diperlukeun); tiiseun tanda baca-hijina teu diasupkeun
- Mesin standar dialihkeun ka SenseVoice (langkung gancang sareng langkung akurat dina CPU, tanda baca internal); modél sareng protokol henteu keuna
- Supervisor cék unggal 4 s: kaséhatan tangkal prosés, BrokenPipe, port 6016, sambungan kaayaan, sarta restarts bagian gagal
- Barudak dibuka ku CREATE_NO_WINDOW (teu aya jandéla konsol hideung); VBS startup disumputkeun sareng opsional boot autostart

## Mimiti Gancang

Disarankeun: ngundeur [paket lengkep sareng modél, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ékstrak luar drive sistem sareng ngajalankeun `启动语音输入.bat`.
Pencét **Ctrl+Space** dina widang input mana wae pikeun ngamimitian ngarékam, teras pencét deui pikeun ngalebetkeun téks.
Patch manual: extract official v2.6 client.zip / server.zip and the SenseVoice model, run `git apply patch.diff` in the root (or copy `overlay/`), then copy `scripts/` to the install root.
Jalur modél: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Syarat

Windows kalayan v2.6 resmi klien / server ditambah modél SenseVoice-Small-ONNX (~ 414 MB, diundeur ti rilis upstream, henteu kalebet di dieu).

## Catetan

- Model sareng executable henteu aya dina repo ieu - ngan ukur sumber patch sareng skrip (sababaraha belasan KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Lisénsi & Kredit

Hulu HaujetZhao / CapsWriter-Offline nyaéta MIT; patch sareng skrip di dieu ogé MIT - tingali README.md.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

