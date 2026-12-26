[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch sumber klien plus Windows supervisor / autostart skrip kanggo HaujetZhao/CapsWriter-Offline v2.6. Ganti hold-CapsLock-to-talk karo Ctrl + Space toggle, lan ndandani kegagalan restart, windows console, sinyal sing ilang lan proses sing ora pulih.

## Fitur

- Ctrl+Space tekan-kanggo-tanggling karo modifier nyata+tombol cocog; nyekel tombol ora mbatalake, lan kosong Space ora kena pengaruh
- Sinyal audio miwiti / mandheg sing disintesis digawe ing kode (ora dibutuhake aset); mung pencetakan ora dilebokake
- Mesin standar ngalih menyang SenseVoice (luwih cepet lan luwih akurat ing CPU, titik-titik sing dibangun); model lan protokol ora kena pengaruh
- Supervisor mriksa saben 4 s: kesehatan wit proses, BrokenPipe, port 6016, status sambungan, lan miwiti maneh bagean gagal
- Anak diluncurake kanthi CREATE_NO_WINDOW (ora ana jendela konsol ireng); VBS startup sing didhelikake lan boot otomatis opsional

## Wiwit cepet

Disaranake: download [full bundle karo model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract njaba sistem drive lan mbukak `启动语音输入.bat`.
Pencet **Ctrl+Space** ing lapangan input apa wae kanggo miwiti ngrekam, banjur pencet maneh kanggo masang teks.
Patch manual: extract v2.6 resmi client.zip / server.zip lan model SenseVoice, mbukak `git apply patch.diff` ing root (utawa nyalin `overlay/`), banjur nyalin ZTF2Z kanggo nginstal root.
Path model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Syarat

Windows kanthi klien / server v2.6 resmi ditambah model SenseVoice-Small-ONNX (~ 414 MB, diundhuh saka rilis upstream, ora kalebu ing kene).

## Cathetan

- Model lan exectables ora ana ing repo iki ⁇ mung source patches lan skrip (a sawetara lusin KB).
- Upgrades upstream overwrite owah-owahan overlay lan mbutuhake patching maneh; Ctrl+Space disimpen, remap ing `config_client.py` shortcuts (eg F9, Alt+Q).

## Lisensi & Kredit

Upstream HaujetZhao/CapsWriter-Offline yaiku MIT; patch lan skrip ing kene uga MIT ⁇ delengen README.md.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

