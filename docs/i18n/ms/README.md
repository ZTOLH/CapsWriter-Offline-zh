[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (suis Ctrl+Space)

Tampalan sumber klien serta skrip penyelia/autorun Windows untuk HaujetZhao/CapsWriter-Offline v2.6. Menggantikan tahan CapsLock dengan suis Ctrl+Space dan membetulkan kegagalan but semula, tetingkap konsol, isyarat hilang dan proses yang tidak pulih.

## Ciri Utama

- Penukaran Ctrl+Space dengan padanan pengubah+kunci sebenar; menahan tidak membatalkan dan ruang biasa tidak terjejas
- Isyarat bunyi mula/berhenti sintesis dijana dalam kod (tiada aset); tiada senyap hanya tanda baca dimasukkan
- Enjin lalai ditukar ke SenseVoice (lebih pantas dan tepat pada CPU, tanda baca terbina); model dan protokol tidak diubah
- Penyelia menyemak setiap 4 s: kesihatan pokok proses, BrokenPipe, port 6016, status sambungan dan but semula bahagian yang gagal
- Proses anak dilancarkan dengan CREATE_NO_WINDOW (tiada tetingkap konsol hitam); autorun VBS tersembunyi dan pilihan untuk mula bersama sistem

## Mula Pantas

Disyorkan: muat turun [pakej penuh bersama model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrak di luar pemacu sistem dan jalankan `启动语音输入.bat`.
Tekan **Ctrl+Space** dalam mana-mana medan input untuk mula merakam, dan tekan sekali lagi untuk memasukkan teks.
Tampalan manual: ekstrak client.zip / server.zip v2.6 rasmi dan model SenseVoice, jalankan `git apply patch.diff` di akar (atau salin `overlay/`), then salin `scripts/` ke akar pemasangan.
Laluan model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Keperluan Sistem

Windows dengan klien/pelayan rasmi v2.6 dan model SenseVoice-Small-ONNX (~414 MB, dimuat turun daripada keluaran upstream, tidak disertakan).

## Nota

- Model dan fail boleh laku tidak ada dalam repo ini — hanya tampalan sumber dan skrip (beberapa puluh KB).
- Naik taraf upstream menimpa perubahan overlay dan memerlukan tampalan semula; Ctrl+Space dikhaskan, tetapkan semula dalam `config_client.py` (contoh F9, Alt+Q).

## Lesen & Penghargaan

Upstream HaujetZhao/CapsWriter-Offline adalah MIT; tampalan dan skrip di sini juga MIT — lihat README.md.

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](../../../README.md)

