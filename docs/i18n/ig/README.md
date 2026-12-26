[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client isi patch plus Windows supervisor / autostart edemede maka HaujetZhao/CapsWriter-Offline v2.6. dochie hold-CapsLock-to-talk na a Ctrl + Space toggle, ma idozi restart ọdịda, console windo, efu cues na unrecovered usoro.

## Ihe Ndị Dị Mkpa

- Ctrl+Space pịa-to-toggle na n'ezie modifier+isi dakọtara; jide igodo adịghị kagbuo, na nkịtị Space adịghị emetụta
- Akara mmalite / nkwụsị nke synthesized na-emepụta na koodu (enweghị akụ chọrọ); naanị akara ngosi ịgbachi nkịtị adịghị etinye
- Ntọala engine gbanwere na SenseVoice (ngwa ngwa ma zie ezi na CPU, wuru na-egbu maramara); ụdị na protocol emetụbeghị
- Onye nlekọta na-enyocha ọ bụla 4 s: usoro osisi ahụ ike, BrokenPipe, ọdụ ụgbọ mmiri 6016, njikọ ọnọdụ, ma malitegharịa na-emezughị akụkụ
- Ụmụaka malitere na CREATE_NO_WINDOW (enweghị windo ojii); VBS mmalite zoro ezo na nhọrọ boot autostart

## Malite Ngwa ngwa

Atụmatụ: ibudata [njupụta zuru ezu na ụdị, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), wepụ ya n'èzí draịvụ sistemụ ma gbanye `启动语音输入.bat`.
Pịa **Ctrl+Space** na mpaghara ọ bụla iji malite ndekọ, wee pịa ọzọ iji tinye ederede.
Ntuziaka ntuziaka: wepụ v2.6 ọrụ client.zip / server.zip na ụdị SenseVoice, gbasaa `git apply patch.diff` na mgbọrọgwụ (ma ọ bụ detuo `overlay/`), wee detuo ZTF2Z na mgbịrịgba nrụnye.
Ụzọ nlereanya: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ihe Ndị A Chọrọ

Windows na ọrụ v2.6 ahịa / ihe nkesa plus SenseVoice-Small-ONNX nlereanya (~ 414 MB, ebudatara site upstream releases, adịghị gụnyere ebe a).

## Ihe odide

- Models na executables na-adịghị a repo ⁇ naanị isi iyi patches na edemede (a ole na ole iri KB).
- Upstream upgrades overwrite mgbanwe n'elu na-achọ re-patching; Ctrl+Space bụ chekwaa, remap ya na `config_client.py` shortcuts (eg F9, Alt+Q).

## Akwụkwọ ikike & Ebe E Si Nweta

Upstream HaujetZhao/CapsWriter-Offline bụ MIT; patches na edemede ebe a bụkwa MIT ⁇ lee README.md.

---

Maka nkọwa ndị ọzọ, nseta ihuenyo na akwụkwọ zuru ezu, lee [Ịgụ Ihe Ndị Dịịrị Ọgụgụ Chinese](../../../README.md)

