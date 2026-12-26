[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Kiriya kizamini cy'umushakashatsi hamwe na Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Ihindura hold-CapsLock-to-talk ikoresheje Ctrl+Space, kandi ikosora ibibazo byo kongera gutangiza, amadirishya ya console, ibimenyetso byatakaye n'imihango itarakira.

## Imirimo

- Ctrl+Ahantu ho guhuza guhanahana n'igishushanyo+ibikoresho byukuri; gufata igishushanyo ntibihindura, kandi ahantu hisanzwe ntihagira ingaruka
- Ibimenyetso by'amajwi byo gutangira / guhagarika byakozwe mu kode (nta mitungo ikenewe); nta cyubahiro cyo guhitamo gusa cyinjijwe
- Moteri itangirwa na SenseVoice (yihuta kandi ifite uburinganizi kuri CPU, inyuguti z'ibanga); amodoka n'ikoranabuhanga bitagira icyo bigeraho
- Umugenzuzi agenzura buri masegonda 4: ubuzima bw'igiti cy'umushinga, BrokenPipe, icyambu 6016, uko ikorana n'umuntu, hanyuma agasubukura igice cyananiwe
- Abana batangiye bafite CREATE_NO_WINDOW (nta madirishya y'igikoresho cy'umukara); gutangira VBS yihishe no gutangiza itangizwa

## Gutangira vuba

Inama: kanda [Icyifuzo cyose gifite icyitegererezo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ujye ku ruhande rw'imodoka ya sisitemu maze ukore `启动语音输入.bat`.
Kanda **Ctrl+Space** mu bushobozi bwose bwo kwinjira kugira ngo utangire kwandika, hanyuma ukande ikindi gihe kugirango ushyireho inyandiko.
Gushyiraho igicapo: gukuraho v2.6 ya client.zip / server.zip n'icyitegererezo cya SenseVoice, gukoramo `git apply patch.diff` mu musingi (cyangwa kopi `overlay/`), hanyuma ukopye `scripts/` muri root yo gushyirwamo.
Inzira y'icyitegererezo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ibyo usabwa

Windows ifite client / server ya v2.6 yemewe hamwe na moderi SenseVoice-Small-ONNX (~ 414 MB, yakuwe muri serivisi zo hejuru, ntiyijyanywe hano).

## Ibimenyetso

- Imyiteguro n'ibikoresho by'ubugenzuzi ntabwo biri muri iyi repo ⁇ gusa ama patches y'isoko na scripts (bimwe mu mirongo ibiri KB).
- Ivugurura rya mbere rirengaho impinduka zo gusimbuza kandi risaba kongera gufatanya; Ctrl+Ahabanza ni ahagarariye, uyishyiremo amabarabara ya `config_client.py` (urugero F9, Alt+Q).

## Imirimo y'ubucuruzi

Upstream HaujetZhao/CapsWriter-Offline ni MIT; patches na scripts hano nabyo ni MIT ⁇ reba README.md.

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)

