[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · **Nigerian Pidgin** · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. E dey replace hold-CapsLock-to-talk with Ctrl+Space toggle, and e fix restart failure, console windows, missing cues and processes wey no recover.

## Di Main Thing Dem

- Ctrl+Space press-to-toggle with real modifier+key matching; holding di key no go cancel am, and plain Space no dey affect
- Synthesized start/stop audio cues wey code itself generate (no asset file needed); silence wey only get punctuation no dey insert
- Default engine don switch to SenseVoice (faster and more accurate for CPU, punctuation dey inside); model and protocol no change
- Supervisor dey check every 4 s: process tree health, BrokenPipe, port 6016, connection state, and e go restart di part wey fail
- Children dey launch with CREATE_NO_WINDOW (no black console window); hidden VBS startup and optional boot autostart

## How to Start Am Quick

Best way: download di [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract am outside system drive and run `启动语音输入.bat`.
Press **Ctrl+Space** for any input field to start recording, then press am again to insert di text.
Manual patch: extract official v2.6 client.zip / server.zip and SenseVoice model, run `git apply patch.diff` for di root (or copy `overlay/`), then copy `scripts/` to install root.
Model path: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Wetin You Need

Windows with official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, download from upstream releases, e no dey inside here).

## Take Note

- Model and executable no dey inside this repo — only source patches and scripts (few dozen KB).
- Upstream upgrade go overwrite overlay changes and you go need patch again; Ctrl+Space dey reserved, change am for `config_client.py` shortcuts (like F9, Alt+Q).

## License & Credit

Upstream HaujetZhao/CapsWriter-Offline na MIT; patches and scripts here also MIT — check README.md.

---

For all di details, screenshots and technical notes, check [Full Chinese Doc](README.md)

