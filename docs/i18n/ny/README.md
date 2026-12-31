[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Ndondomeko ya kasitomala ndi mawindo a Windows supervisor / autostart kwa HaujetZhao / CapsWriter-Offline v2.6. Amalowetsa hold-CapsLock-to-talk ndi Ctrl + Space toggle, ndikukonzanso zolephera zoyambiranso, mawindo otonthoza, zizindikiro zosapezeka komanso njira zomwe sizinapezeke.

## Zinthu Zake

- Ctrl+Space press-to-toggle with real modifier+key matching; holding the key does not cancel, and plain Space is unaffected
- Synthesized kuyamba / kusiya Audio zizindikiro kwaiye mu code (palibe chuma chofunika); punctuation-okha chete si anaikapo
- injini kusakhulupirika kusinthidwa kwa SenseVoice (mofulumira ndi zolondola pa CPU, anamanga-mu punctuation); zitsanzo ndi protocol osasokonezedwa
- Woyang'anira amafufuza 4 aliyense s: ndondomeko mtengo thanzi, BrokenPipe, doko 6016, kugwirizana boma, ndi restarts mbali analephera
- Ana anapezerapo ndi CREATE_NO_WINDOW (palibe wakuda kutonthoza mawindo); chobisika VBS oyambitsa ndi optional jombo autostart

## Yambani Mwamsanga

Analimbikitsa: download [zonse phukusi ndi chitsanzo, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), wachotsa kunja dongosolo pagalimoto ndi kuthamanga `启动语音输入.bat`.
Dinani **Ctrl+Space** m'munda uliwonse wa zolowetsa kuti muyambe kujambula, kenaka dinani kachiwiri kuti muike mawuwo.
Buku chigamba: kuchotsa boma v2.6 client.zip / server.zip ndi SenseVoice chitsanzo, kuthamanga `git apply patch.diff` muzu (kapena kukopera `overlay/`), ndiye kukopera ZPT2Z ku kukhazikitsa muzu.
Njira ya chitsanzo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zofunika

Mawindo ndi boma v2.6 kasitomala / Seva kuphatikiza SenseVoice-Small-ONNX chitsanzo (~ 414 MB, dawunilodi kuchokera kumtunda kutulutsidwa, osati m'gulu pano).

## Zosonyeza

- Zitsanzo ndi executables si mu repo izi ⁇ gwero okha yamawangamawanga ndi zolemba (mazana angapo KB).
- Upstream kukweza overwrite kusintha overlay ndi amafuna re-patching; Ctrl + Space ali osungidwa, remap mu `config_client.py` shortcuts (mwachitsanzo F9, Alt + Q).

## Chilolezo & Zopatsidwa

Upstream HaujetZhao / CapsWriter-Offline ndi MIT; Zojambula ndi zolemba pano ndizonso MIT ⁇ onani README.md.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

