[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client Source Patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Inotsiva hold-CapsLock-to-talk neCtrl+Space toggle, uye inogadzirisa kutadza kutangazve, mahwindo emagetsi, zviratidzo zvisiripo uye maitiro asina kudzorerwa.

## Zvinhu

- Ctrl+Space Press-to-toggle nechinhu chaicho chinoshandura + kiyi inoenderana; kuchengeta kiyi hakubvisi, uye nzvimbo yakajeka haina kukanganiswa
- Synthesized kutanga / kumisa ruzha zviratidzo akagadzirwa mumanyorerwo (hapana zvinhu zvinodiwa); chete punctuation-kunyaradza hakusi kuiswa
- Injini yekusaita yakashandurwa kuita SenseVoice (yakakurumidza uye yakarurama pane CPU, yakavakirwa-mukati punctuation); mamodheru uye protocol isina kukanganiswa
- Supervisor anoongorora ose 4 s: muitiro muti utano, BrokenPipe, chiteshi 6016, kubatana mamiriro, uye restarts zvikanganiso chikamu
- Vana vanotanga neCREATE_NO_WINDOW (hapana mahwindo ematema emakonzo); VBS startup yakavanzika uye sarudzo yekutanga otomatiki

## Kutanga Nokukurumidza

Zano: kudhawunirodha [zvakazara bhokisi nemhando, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), tora kunze kwechikwata chehurongwa uye kumhanya `启动语音输入.bat`.
Dzvanya **Ctrl+Space** mune chero munda wekupinda kuti utange kunyora, wobva wadzvanyazve kuisa rugwaro.
Manual patch: tora v2.6 yepamutemo client.zip / server.zip uye iyo SenseVoice modhi, kumhanya `git apply patch.diff` mudzi (kana kuteedzera `overlay/`), wobva watora `scripts/` kune yekuisa midzi.
Muenzaniso nzira: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zvinodikanwa

Windows ine yepamutemo v2.6 mutengi / server pamwe SenseVoice-Small-ONNX modhi (~ 414 MB, yakadhindwa kubva kumusoro kwekuburitswa, haina kuverengerwa pano).

## Mashoko

- Models uye executables havasi mu repo ⁇ chete manyuko patches uye magwaro (zvikamu zviduku KB).
- Upstream upgrades overwrite overlay kuchinja uye zvinoda patching zvakare; Ctrl+Space yakachengetwa, remap nayo `config_client.py` shortcuts (semuenzaniso F9, Alt+Q).

## Zviremera & Credits

Upstream HaujetZhao/CapsWriter-Offline iri MIT; patches uye manyorerwo pano variwo MIT ⁇ ona README.md.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

