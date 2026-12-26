[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · **Bahasa Indonesia** · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Untuk detail lengkap, tangkapan layar dan catatan teknis, lihat [Dokumentasi lengkap bahasa Mandarin](README.md)

