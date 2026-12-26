[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edisi Tambahan Bahasa Tionghoa (tombol Ctrl+Space)

Patch kode sumber klien plus skrip supervisor/autostart Windows untuk HaujetZhao/CapsWriter-Offline v2.6. Mengganti tahan-CapsLock-untuk-bicara dengan tombol Ctrl+Space, serta memperbaiki kegagalan restart, jendela konsol, petunjuk yang hilang, dan proses yang tidak pulih.

## Fitur Utama

- Ctrl+Space tekan-untuk-mengalih dengan pencocokan modifier+kopi yang nyata; menahan tombol tidak membatalkan, dan Space biasa tidak terpengaruh
- Petunjuk audio mulai/berhenti disintesis dalam kode (tanpa berkas aset); jeda hanya tanda baca tidak disisipkan
- Mesin default diganti SenseVoice (lebih cepat dan akurat di CPU, tanda baca bawaan); model dan protokol tidak diubah
- Supervisor memeriksa tiap 4 s: kesehatan pohon proses, BrokenPipe, port 6016, status koneksi, dan memulai ulang bagian yang gagal
- Proses anak diluncurkan dengan CREATE_NO_WINDOW (tanpa jendela konsol hitam); startup VBS tersembunyi dan autostart boot opsional

## Mulai Cepat

Disarankan: unduh [paket lengkap beserta model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrak di luar drive sistem, lalu jalankan `启动语音输入.bat`.
Tekan **Ctrl+Space** di kolom masukan apa pun untuk mulai merekam, lalu tekan lagi untuk menyisipkan teks.
Patch manual: ekstrak client.zip / server.zip resmi v2.6 serta model SenseVoice, jalankan `git apply patch.diff` di root (atau salin `overlay/`), lalu salin `scripts/` ke root instalasi.
Jalur model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Persyaratan Sistem

Windows dengan client/server resmi v2.6 dan model SenseVoice-Small-ONNX (~414 MB, diunduh dari rilis hulu, tidak disertakan di sini).

## Catatan

- Model dan executable tidak ada di repo ini — hanya patch sumber dan skrip (puluhan KB).
- Pembaruan hulu menimpa perubahan overlay dan memerlukan patch ulang; Ctrl+Space dikunci, ubah di pintasan `config_client.py` (mis. F9, Alt+Q).

## Lisensi & Kredit

Hulu HaujetZhao/CapsWriter-Offline berlisensi MIT; patch dan skrip di sini juga MIT — lihat README.md.

---

Untuk detail lengkap, tangkapan layar dan catatan teknis, lihat [Dokumentasi lengkap bahasa Mandarin](../../../README.md)

