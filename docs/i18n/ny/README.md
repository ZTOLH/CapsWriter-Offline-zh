[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

kasitomala gwero patch kuphatikiza Mawindo woyang'anira / autostart script kwa HaujetZhao/CapsWriter-Offline v2.6. m'malo chikhomo-CapsLock-to-talk ndi Ctrl + Space kusinthana, ndipo kukonza kuyambiranso zolakwa, mawindo konsoli, zizindikiro akusowa ndi ndondomeko osachiritsidwa.

## Zinthu Zake

- Ctrl+Space press-to-toggle ndi kusintha kwenikweni+kiyi match; kugwira kiyi si kuchotsedwa, ndipo Plain Space sichikhudzidwa
- Zizindikiro zoyambitsa / kuyimitsidwa zopangidwa ndi code (zosatengera zida); palibe phokoso lokhalo la punctuation lomwe limalowetsedwa
- Makina osasinthika amasintha ku SenseVoice (mofulumira komanso molondola pa CPU, kusinthasintha kwapamtima); zitsanzo ndi protocol zosawonongeka
- Woyang'anira amafufuza pa masekondi 4 alionse: mtengo wa ndondomeko, BrokenPipe, doko 6016, kugwirizana kwa boma, ndi kuyambiranso mbali zosalongosoka
- Ana oyamba ndi CREATE_NO_WINDOW (palibe mawindo akuda); VBS yobisika yoyambira ndi boot yoyenera kuyambitsa

## Yambani Mwamsanga

Lankhulani: Koperani [zonse pamodzi ndi chitsanzo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), kutulutsa kunja kwa dongosolo galimoto ndi kuthamanga `启动语音输入.bat`.
Dinani **Ctrl+Space** mu gawo lililonse kulowa kuyamba kujambula, ndiye dinani kachiwiri kulowetsa lemba.
Chotsani pamanja: chotsani v2.6 yovomerezeka client.zip / server.zip ndi chitsanzo cha SenseVoice, yambani `git apply patch.diff` mu mizu (kapena lembani `overlay/`), kenako lembani ZTF2Z ku mizu yoyikapo.
Njira ya chitsanzo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zofunika

Mawindo ndi v2.6 boma kasitomala / seva kuphatikiza SenseVoice-Small-ONNX chitsanzo (~ 414 MB, dawunilodi kuchokera upstream Mabaibulo, si anaphatikizidwa pano).

## Zosonyeza

- Zitsanzo ndi executables si mu repo ⁇ kokha gwero mapikisidwe ndi script (makumi angapo KB).
- Upstream zosintha overwrite kusintha pa overlay ndi amafuna re-patching; Ctrl+Space ali kusungidwa, remap izo mu `config_client.py` njira zazifupi (mwachitsanzo F9, Alt+Q).

## Chilolezo & Zopatsidwa

Pamwamba pa HaujetZhao/CapsWriter-Offline ndi MIT; mapikisiki ndi ma script pano ali MIT ⁇ onani README.md.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

