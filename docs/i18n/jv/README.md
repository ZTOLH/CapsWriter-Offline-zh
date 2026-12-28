[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (tekan Ctrl+Space)

Patch sumber klien plus skrip supervisor/autostart Windows kanggo HaujetZhao/CapsWriter-Offline v2.6. Mungkina ganti hold-CapsLock-to-talk den kana toggle Ctrl+Space, lan perbaiki kegagalan restart, jendela console, cue sing hilang, lan proses sing tak bisa dipulihake.

## Fitur

- Tekan Ctrl+Space kanggo toggle, nganggo matching nyata antar modifier+key; nganggo key ora ngganti, lan space biasa ora terpengaruh.
- Suara awal/akhir sing disintesisake digawe den kana kode (tanpa aset diperlukan); tanpa simbol, tak diisi.
- Engine baku diganti menjadi SenseVoice (lebih cepat lan akurat ing CPU, sambungan internal simbol); model lan protokol tetap tak berubah
- Supervisor njaluk 4 s: kesehatan pohon proses, BrokenPipe, port 6016, status koneksi, lanjutake bagian kang gagal
- Anak-anak diluncurkan nganggo CREATE_NO_WINDOW (tidau jendela console hitam); startup VBS yen tersembunyi lan autostart ing awal sistem

## Wiwit cepet

Diwajibake: unduh [bundle lengkap karo model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrak di luar drive sistem lan jalankan `启动语音输入.bat`.
Tekan **Ctrl+Space** ing wilayah input apa pun kanggo mulai rekaman, lalu tekan lagi kanggo masukkan teks.
Patch manual: ekstrak zip resmi v2.6 klien.zip / server.zip lan model SenseVoice, jalankan `git apply patch.diff` ing akar (atau salin `overlay/`), kemudian salin `scripts/` menyang akar instalasi.
Jalur model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Syarat

Windows karo klien/server resmi v2.6 plus model SenseVoice-Small-ONNX (~414 MB, diunduh dari rilis upstream, tidak termasuk di sini).

## Cathetan

- Model lan eksekutable ora ana ing repo iki — cuma patch sumber lan skrip (beberapa ratus KB).
- Pembaruan upstream ngganti perubahan overlay lan butuh re-patching; Ctrl+Space disetel, ubah ing shortcut `config_client.py` (misalnya F9, Alt+Q).

## Lisensi & Kredit

HaujetZhao/CapsWriter-Offline upstream aman MIT; patch lan skrip di sini juga MIT — lihat README.md.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

