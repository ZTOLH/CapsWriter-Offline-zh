[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Toggle Space)

Patch sumber klien plus skrip pengawas Windows / otomatis kanggo HaujetZhao / CapsWriter-Offline v2.6. Ganti hold-CapsLock-to-talk kanthi toggle Ctrl + Space, lan ndandani kegagalan restart, windows console, isyarat sing ilang lan proses sing ora dibalekake.

## Fitur

- Ctrl+Space tekan-kanggo-toggle karo nyata modifier+key matching; terus tombol ora mbatalake, lan kosong Space ora kena pengaruh
- Tandha audio wiwitan / mandheg sing disintesis digawe ing kode (ora dibutuhake aset); meneng mung tandha wacan ora dilebokake
- Mesin standar ngalih menyang SenseVoice (luwih cepet lan luwih akurat ing CPU, tandha wacan internal); model lan protokol ora kena pengaruh
- Supervisor mriksa saben 4 s: proses wit kesehatan, BrokenPipe, port 6016, negara sambungan, lan miwiti maneh bagean gagal
- Bocah-bocah diluncurake kanthi CREATE_NO_WINDOW (ora ana windows konsol ireng); wiwitan VBS sing didhelikake lan wiwitan otomatis boot opsional

## Wiwit cepet

Dianjurake: download [bundel lengkap karo model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract njaba drive sistem lan mbukak `启动语音输入.bat`.
Pencet **Ctrl+Space** ing lapangan input kanggo miwiti ngrekam, banjur pencet maneh kanggo masang teks.
Patch manual: extract official v2.6 client.zip / server.zip and the SenseVoice model, run `git apply patch.diff` in the root (or copy `overlay/`), then copy `scripts/` to the install root.
Path model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Syarat

Windows karo resmi v2.6 klien / server plus model SenseVoice-Small-ONNX (~ 414 MB, diundhuh saka rilis upstream, ora kalebu ing kene).

## Cathetan

- Model lan executable ora ana ing repo iki ⁇ mung patch sumber lan skrip (sawetara rolas KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Lisensi & Kredit

Upstream HaujetZhao / CapsWriter-Offline yaiku MIT; patch lan skrip ing kene uga MIT ⁇ waca README.md.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

