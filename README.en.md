[简体中文](README.md) · **English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Replaces hold-CapsLock-to-talk with a Ctrl+Space toggle, and fixes restart failures, console windows, missing cues and unrecovered processes.

## Key Features

- Ctrl+Space press-to-toggle with real modifier+key matching; holding the key does not cancel, and plain Space is unaffected
- Synthesized start/stop audio cues generated in code (no assets needed); punctuation-only silence is not inserted
- Default engine switched to SenseVoice (faster and more accurate on CPU, built-in punctuation); models and protocol untouched
- Supervisor checks every 4 s: process tree health, BrokenPipe, port 6016, connection state, and restarts the failed part
- Children launched with CREATE_NO_WINDOW (no black console windows); hidden VBS startup and optional boot autostart

## Quick Start

Recommended: download the [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract outside the system drive and run `启动语音输入.bat`.
Press **Ctrl+Space** in any input field to start recording, then press again to insert the text.
Manual patch: extract official v2.6 client.zip / server.zip and the SenseVoice model, run `git apply patch.diff` in the root (or copy `overlay/`), then copy `scripts/` to the install root.
Model path: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requirements

Windows with official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Notes

- Models and executables are not in this repo — only source patches and scripts (a few dozen KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## License & Credits

Upstream HaujetZhao/CapsWriter-Offline is MIT; patches and scripts here are also MIT — see README.md.

---

For full details, screenshots and technical notes, see [Full Chinese documentation](README.md)
