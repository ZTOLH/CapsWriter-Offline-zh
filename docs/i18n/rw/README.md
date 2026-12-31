[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Igishinwa cyongerewe (Ctrl+Icyumba cyo guhinduranya)

Ikirego cy'isoko ryabakiriya hamwe na Windows supervisor / autostart scripts ya HaujetZhao / CapsWriter-Offline v2.6. Isimbuza guhagarika-CapsLock-kuganira na Ctrl + Space guhinduranya, no gukosora gusubukura inenge, amadirishya ya console, ibimenyetso bibuze n'ibikorwa bitarasubira.

## Imirimo

- Ctrl+Space-capa kugirango uhindure hamwe na modifier + urufunguzo nyabyo; guhagarika urufunguzo ntabwo bihanagura, kandi umwanya usanzwe nta ngaruka ugira
- Ibimenyetso byamajwi yo gutangira / guhagarika bikozwe muri code (nta bikoresho bikenewe); guceceka kw'indangagaciro gusa ntabwo bishyirwa
- Moteri yibanze yahinduwe kuri SenseVoice (yihuta kandi ikora neza kuri CPU, interuro yubatswe); imiterere na protocole nta ngaruka
- Umuyobozi agenzura buri 4 s: ubuzima bw'igiti cy'ibikorwa, BrokenPipe, porutu 6016, imiterere y'umurongo, hanyuma asubiremo igice cyananiwe
- Abana batangijwe na CREATE_NO_WINDOW (nta madirishya y'umukara ya console); gutangira VBS yihishe no gutangira kubira ibyifuzo byubusa

## Gutangira vuba

Inama: gukuramo [igiteranyo cyuzuye hamwe na moderi, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ukure hanze ya sisitemu yo gutwara hanyuma ukore `启动语音输入.bat`.
Kanda **Ctrl+Space** mu mwanya uwo ariwo wose wo kwinjizamo kugirango utangire gufata amajwi, hanyuma wongere ukande kugirango ushyiremo inyandiko.
Igitabo cyo gukosora: gukuramo verisiyo ya v2.6 client.zip / server.zip hamwe na SenseVoice model, kora `git apply patch.diff` mu gitsina (cyangwa wandukura `overlay/`), hanyuma wandukure `scripts/` ku gitsina cy'ishyirirwaho.
Inzira y'icyitegererezo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ibyo usabwa

Windows hamwe na v2.6 umukiriya / seriveri yemewe wongeyeho SenseVoice-Small-ONNX (~ 414 MB, yakuwe mubitangazo byo hejuru, ntabwo byashyizwe hano).

## Ibimenyetso

- Imideli n'ibishobora gukorwa ntabwo biri muri iyi repo ⁇ gusa ibisubizo by'isoko na script (ibice bike bya KB).
- Ibikorwa byo kuzamura byandika hejuru yimpinduka zo gusimbuza kandi bisaba kongera gukosora; Ctrl + Ahantu hihariye, bisubireho muburyo bugufi bwa `config_client.py` (urugero: F9, Alt + Q).

## Imirimo y'ubucuruzi

HaujetZhao/CapsWriter-Offline yo hejuru ni MIT; ibyuzi na script hano nabyo ni MIT ⁇ reba README.md.

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)

