[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Onye ahịa isi iyi patch plus Windows onye nlekọta / autostart scripts maka HaujetZhao/CapsWriter-Offline v2.6. Na-anọchi anya jide-CapsLock-to-talk na Ctrl+Space toggle, ma dozie ịmalitegharịa ọdịda, windo console, akara ngosi efu na usoro ndị a na-enwetaghị.

## Ihe Ndị Dị Mkpa

- Ctrl+Space press-to-toggle with real modifier+key matching; ijide igodo anaghị akagbu, na oghere nkịtị adịghị emetụta
- Synthesized mmalite / kwụsị audio cues eme na koodu (ọ dịghị mkpa akụ); akara edemede-na-agbachi nkịtị na-adịghị tinye
- Njikwa ndabara gbanwere na SenseVoice (ngwa ngwa na nke ziri ezi na CPU, akara edemede wuru n'ime); ụdị na protocol adịghị emetụ
- Onye nlekọta na-enyocha kwa 4 s: usoro osisi ahụike, BrokenPipe, ọdụ ụgbọ mmiri 6016, njikọ njikọ, ma malitegharịa akụkụ ahụ mebiri emebi
- Ụmụaka malitere na CREATE_NO_WINDOW (enweghị windo ojii console); zoro ezo VBS mmalite na nhọrọ buut autostart

## Malite Ngwa ngwa

Na-atụ aro: budata [ngwugwu zuru ezu na ihe nlereanya, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), wepụ n'èzí usoro mbanye ma gbaa `启动语音输入.bat`.
Pịa **Ctrl+Space** na mpaghara ntinye ọ bụla iji malite ndekọ, wee pịa ọzọ iji tinye ederede.
Ntuziaka ntuziaka: wepụ onye ọrụ v2.6 client.zip / server.zip na ụdị SenseVoice, na-agba ọsọ `git apply patch.diff` na mgbọrọgwụ (ma ọ bụ detuo `overlay/`), wee depụtaghachi `scripts/` n'ime mgbọrọgwụ wụnye.
Ụzọ nlereanya: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ihe Ndị A Chọrọ

Windows na onye ọrụ v2.6 ahịa / ihe nkesa tinyere SenseVoice-Small-ONNX nlereanya (~ 414 MB, ebudatara site na mbipụta elu, etinyeghị ebe a).

## Ihe odide

- Ụdị na ndị a na-agba ọsọ adịghị n'ime ụlọ ahịa a ⁇ naanị isi iyi patches na scripts (ọtụtụ iri na abuo KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space bụ ihe echekwara, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Akwụkwọ ikike & Ebe E Si Nweta

Upstream HaujetZhao/CapsWriter-Offline bụ MIT; patches na scripts ebe a bụkwa MIT ⁇ lee README.md.

---

Maka nkọwa ndị ọzọ, nseta ihuenyo na akwụkwọ zuru ezu, lee [Ịgụ Ihe Ndị Dịịrị Ọgụgụ Chinese](../../../README.md)

