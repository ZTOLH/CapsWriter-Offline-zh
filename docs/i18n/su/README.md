[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline versi Cina Diperkaya (Ctrl+Space toggle)

Patch sumber klien plus skrip supervisor/autostart Windows ke HaujetZhao/CapsWriter-Offline v2.6. Ganti fungsi "tahan CapsLock untuk berbicara" jadi toggle Ctrl+Space, sareng perbaiki kegagalan restart, jendela console, kehilangan petunjuk, sareng proses yang tidak dipulihkan.

## Fitur-fitur

- Tekan Ctrl+Space untuk toggle, dengan sesuai modifikasi + tombol nyata; menahan tombol tidak membatalkan, sementara Space biasa tetap tak terpengaruh.
- Suara petunjuk mulai/berhenti dibangkitkan di kode (tidak perlu aset); tidak dimasukkan keheningan hanya untuk tanda baca.
- Mesin default diganti jadi SenseVoice (lebih cepat dan akurat di CPU, dengan tanda baca bawaan); model dan protokol tetap tak berubah
- Sipaté wates 4 s: kesehatan pohon prosés, BrokenPipe, port 6016, status koneksi, sareng mewangun ieu di luar jeneng gagal
- Anak-anak dinaonkeun CREATE_NO_WINDOW (tida keur jendela console hitam); startup VBS tiasa dihentikkeun sareng otomatis ngeunaan saat start-up

## Mimiti Gancang

Disarankan: unduh [bundle lengkape kana model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrak di luar drive sistem, lan jalankeun `启动语音输入.bat`.
Tekan **Ctrl+Space** di wilayah input mana wae pikeun mula rekaman, lalu tekan kaneunang pikeun masukkeun teks.
Patch manual: ekstrak zip resmi v2.6 client.zip / server.zip sareng model SenseVoice, jalankan `git apply patch.diff` di akar (atau salin `overlay/`), lalu salin `scripts/` ke akar instalasi.
Jalur model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Syarat

Windows ngan kana klien/server resmi v2.6 plus model SenseVoice-Small-ONNX (~414 MB, didowahkeun tina rilis upstream, teu dihontek di sini).

## Catetan

- Model sareng eksekutabel teu dina repo ieu — cuma patch sumber sareng skrip (beberapa ratus KB).
- Pembaruan upstream mewangun perubahan overlay sareng meneuhaan re-patching; Ctrl+Space dihentikkeun, relokasikaneun di shortcut `config_client.py` (misalnya F9, Alt+Q).

## Lisénsi & Kredit

HaujetZhao/CapsWriter-Offline di upstream diizinkan MIT; patch sareng skrip di sini juga MIT — lihat README.md.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

