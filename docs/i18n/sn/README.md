[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Inotsiva hold-CapsLock-to-talk neCtrl+Space toggle, uye inogadzirisa kutadza kutangazve, mahwindo ekunyaradza, zviratidzo zvisipo uye maitiro asina kudzorerwa.

## Zvinhu

- Ctrl+Space press-to-toggle with real modifier+key matching; holding the key does not cancel, uye plain Space haina kukanganiswa
- Synthesized kutanga / kumisa Audio zviratidzo kunotangira muna bumbiro (hapana zvinhu zvinodiwa); punctuation chete runyararo haina akaisa
- Default injini akachinjira kuna SenseVoice (nokukurumidza uye yakarurama pane CPU, pakuvara punctuation); mienzaniso uye dzakati untouched
- Supervisor anoongorora ose 4 s: muitiro muti utano, BrokenPipe, chengarava 6016, kubatana mamiriro, uye restarts vakakundikana chikamu
- Vana vakatanga neCREATE_NO_WINDOW (hapana mahwindo erima console); yakavanzwa VBS kutanga uye sarudzo yekutanga auto

## Kutanga Nokukurumidza

Yakakurudzirwa: download the [full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract kunze kwesystem drive uye runza `启动语音输入.bat`.
Dzvanya **Ctrl+Space** mune chero munda wekupinda kuti utange kurekodha, wobva wadzvanya zvakare kuti uise zvinyorwa.
Manual patch: bvisa v2.6 yepamutemo client.zip / server.zip uye SenseVoice modhi, mhanya `git apply patch.diff` mumudzi (kana kuteedzera `overlay/`), wobva wateedzera `scripts/` kumudzi wekuisa.
Nzira yemuenzaniso: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zvinodikanwa

Windows ne official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Mashoko

- Models uye executables havasi repo ichi ⁇ chete mabviro patches uye manyorero (mazana mashoma KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Zviremera & Credits

Upstream HaujetZhao/CapsWriter-Offline ndeye MIT; zvigadziriso uye zvinyorwa pano zvakare zviri MIT ⁇ ona README.md.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

