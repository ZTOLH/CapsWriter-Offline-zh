[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Ikosa ry'umukozi w'imashini hamwe n'inyandiko z'ubugenzuzi bwa Windows/gutangura kw'imashine ku vyerekeye HaujetZhao/CapsWriter-Offline v2.6. Isubiriza hold-CapsLock-to-talk na Ctrl+Space, ikongera igatunganya ingorane zo gutangura gusubiramwo, amadirisha y'ibikoresho, ibimenyetso bibuze n'ibikorwa bitagaruwe.

## Ibimenyetso

- Ctrl+Space-capa-guhindura hamwe n'umwunganire w'imfunguruzo y'ukuri; guhagarika urufunguzo ntibihindura, kandi umwanya usanzwe nta ngaruka ugira
- Amajwi yo gutanguza/guhagarika avurwa mu buryo bw'imvugo (nta bintu bikenewe); nta gacerere k'indongorazina gusa gashobora gushirwa
- Moteri y'ibisanzwe yahinduwe kuri SenseVoice (yihuta kandi irusha kugenzura neza CPU, indongorazina yubatswe); imiterere n'amabwirizwa ntakibazo
- Umuhagarikizi aragenzura buri masegonda 4: ubuzima bw'igiti c'ingendo, BrokenPipe, port 6016, uko ihuzwa, hanyuma agasubira gutangura igice kitagenze neza
- Abana batanguzwa na CREATE_NO_WINDOW (nta madirisha y'umukara ya console); VBS yihishe gutangura no gutangura kwihitiramwo

## Gutangura ningoga

Inama: kura [igiteramo cose hamwe n'imashini, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ukure hanze ya drive y'igisata maze utanguze `启动语音输入.bat`.
Fyonda **Ctrl+Space** mu kibanza ico ari co cose co kwinjiza kugira ngo utangure gufata amajwi, hanyuma wongere ufyonde kugira ngo ushiremwo igisomwa.
Gukurikiza urutonde rw'ibikoresho: gukuraho client.zip / server.zip na SenseVoice, ukoresha `git apply patch.diff` mu mizi (canke ukore kopi ya `overlay/`), hanyuma ukore kopi y'iyo `scripts/` ku mizi yo kwinjiza.
Inzira y'igishushanyo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ibisabwa

Windows n'ivyavugiwe na v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, yavuye mu zindi mpinduro za mbere, ntiyishirwa aha).

## Amanota

- Imigwi n'ibikoresho bitunganijwe ntibiri muri iyi repo ⁇ gusa impapuro z'inyanduruko n'ivyandikano (ibice bikeyi vy'amagarama).
- Ibikorwa vyo kwongereza ubuhinga bwo kurengera birasubiramwo impinduka z'inyongera kandi bisaba gusubiriza; Ctrl+Space irabitswe, ihindure mu nzira ngufi `config_client.py` (nk'akarorero F9, Alt+Q).

## Urutonde rw'ibitabu vy'umutsindo

HaujetZhao/CapsWriter-Offline ni MIT; impapuro n'inyandiko ngaha na zo nyene ni MIT ⁇ raba README.md.

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

