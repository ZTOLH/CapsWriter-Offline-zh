[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Cina Édisi Enhanced (Ctrl+Space toggle)

Patch sumber klien ditambah Windows supervisor / autostart skrip pikeun HaujetZhao/CapsWriter-Offline v2.6. Ngagantikeun hold-CapsLock-to-talk ku Ctrl + Space toggle, sarta ngalereskeun gagal restart, jandéla konsol, sinyal leungit jeung prosés teu pulih.

## Fitur-fitur

- Ctrl+Space press-to-toggle jeung modifier nyata+konci cocog; nahan konci teu ngabatalkeun, sarta kosong spasi henteu kapangaruhan
- Synthesized start/stop audio sinyal dihasilkeun dina kode (teu asset diperlukeun); ngan titik-titik silence teu diasupkeun
- Mesin standar ngalih kana SenseVoice (gancangna sareng langkung akurat dina CPU, titik-titik diwangun); modél sareng protokol henteu disentuh
- Supervisor mariksa unggal 4 s: kaséhatan tangkal prosés, BrokenPipe, port 6016, kaayaan sambungan, sarta restarts bagian gagal
- Barudak diluncurkeun ku CREATE_NO_WINDOW (teu jandéla konsol hideung); VBS boot boot disumputkeun jeung boot boot otomatis opsional

## Mimiti Gancang

Disarankeun: ngundeur [full bundle kalawan model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), nimba kaluar tina drive sistem jeung ngajalankeun `启动语音输入.bat`.
Pencét **Ctrl+Space** dina widang input mana wae pikeun ngamimitian ngarékam, teras pencét deui pikeun masang téks.
Patch manual: nimba v2.6 resmi client.zip / server.zip jeung modél SenseVoice, ngajalankeun `git apply patch.diff` dina root (atawa nyalin `overlay/`), teras nyalin ZTF2Z ka root instalasi.
Jalan modél: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Syarat

Windows kalawan v2.6 klien / server resmi ditambah model SenseVoice-Small-ONNX (~ 414 MB, diundeur ti rilis upstream, teu kaasup di dieu).

## Catetan

- Modél jeung executables teu di repo ieu ⁇ ngan patches sumber na skrip (sababaraha belasan KB).
- Upgrades upstream overwrites parobahan overlay jeung merlukeun patching ulang; Ctrl+Space ditangtayungan, remap eta di shortcuts `config_client.py` (e.g., F9, Alt+Q).

## Lisénsi & Kredit

Upstream HaujetZhao/CapsWriter-Offline nyaéta MIT; patches jeung skrip di dieu ogé MIT ⁇ tingali README.md.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

