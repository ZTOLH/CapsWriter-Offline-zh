[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Iterambere ry'umufasha w'umushikiranganji hamwe n'ibikoresho vyo guhagarikira Windows/auto-start vya HaujetZhao/CapsWriter-Offline v2.6.

## Ibimenyetso

- Ctrl+Agahari-guca mu guhanahana n'ihindagurika ry'ukuri+igikoresho gihuye; guhagarika igikoresho ntibihindura, kandi aho hantu hisanzwe ntihaba hakoreshejwe
- Amashusho y'amajwi yo gutangura no guhagarika ashingwa mu kode (nta kintu gikenewe); nta gacerere gatangwa gusa n'amatangazo
- Injini y'ibanze yahindutse SenseVoice (yihuta kandi irimwo amakosa menshi kuri CPU, ikoreshwa ry'ibiharuro vyashizwe mu nzu); amoderi n'ingingo ngenderwako ntibikora
- Umukozi w'umurongozi araraba uko haciye amasegonda ane: amagara y'igiti c'umushinga, BrokenPipe, port 6016, aho ikorana n'umuhuza, hanyuma agasubiza mu ngiro igice kitari cifashe neza
- Abana batanguye gukoresha CREATE_NO_WINDOW (nta madirisha y'igikoresho c'amabara atukura); VBS yo gutangura yihishe n'iyo gutangura itangura

## Gutangura ningoga

Inama: nuce uronka [urupapuro rwuzuye rufise imodero, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), uce urukura hanze y'igicapo c'urutonde maze ukoreshe `启动语音输入.bat`.
Fyonda **Ctrl+Space** mu kibanza ico ari co cose c'insiguro kugira utangure kwandika, uce usubira ku mfurakazi kugira ngo winjize icanditswe.
Gushiraho icandikano: nuce ukuraho v2.6 client.zip / server.zip n'umuduga SenseVoice, ugende `git apply patch.diff` mu musoko (canke uharure `overlay/`), hanyuma ucike kuri `scripts/` mu musokoro wo kwinjiza.
Inzira y'urugero: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ibisabwa

Windows ifise client/server v2.6 yemewe hamwe na SenseVoice-Small-ONNX (~ 414 MB, yakurikiwe kuva mu mpapuro z'imbere y'aho, ntiyirimwo ngaha).

## Amanota

- Imoderi n'ibikoresho vy'ubuhinga bwo gushinga amategeko si vyo biri muri ico repo ⁇ gusa ama patches y'isôko be n'ivyandikano (bimwe mu mirongo ibiri vya KB).
- Amavugurura yo imbere y'igihe aratuma amahinduka ahinduka mu gisata c'amabwirizwa agirwa ku buryo ataco aba akenewe; Ctrl+Space irazigamwa, uyisubiremwo mu nzira zihanitse `config_client.py` (nk'akarorero F9, Alt+Q).

## Urutonde rw'ibitabu vy'umutsindo

HaujetZhao/CapsWriter-Offline ni MIT; patches na scripts hano navyo nyene ni MIT ⁇ raba README.md.

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

