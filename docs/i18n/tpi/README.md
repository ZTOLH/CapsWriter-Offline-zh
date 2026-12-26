[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Em i senisim hold-CapsLock-to-talk wantaim Ctrl+Space switch, na stretim ol fail long restart, windo bilong konsol, ol samting i no stap long en na ol wok i no kamap gen.

## Ol samting

- Ctrl+Space press-to-toggle wantaim toksave bilong senisim tok + key; holim dispela tok i no inap pinisim tok, na plain space i no gat bikpela samting
- Ol tok i stap long buk bilong statim na stopim tok (no gat samting i mas); no save putim toktok tasol
- Default engine switched to SenseVoice (fastest and more accurate on CPU, built-in punctuation); ol model na protocol i no bin bagarap
- Ol man i save skelim ol samting long olgeta 4-pela seken: pasin bilong diwai, BrokenPipe, port 6016, stat bilong koneksen, na kirapim gen hap i no stap gut
- Ol pikinini i bin statim wantaim CREATE_NO_WINDOW (no gat ol blaken windo bilong konsol); hait VBS stating na opsional boot autostart

## Kisim Wok hariap

Tok bilong helpim: Download [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), kisim long narapela hap na ranim `启动语音输入.bat`.
Paitim **Ctrl+Space** long olgeta input paitim bilong statim rekod, na paitim gen bilong putim tok.
Man i yusim patch: kisim toksave long v2.6 client.zip / server.zip na SenseVoice model, ran `git apply patch.diff` long rot (o kopim `overlay/`), na bihain kopim ZTF2Z long root bilong putim.
Model rot: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ol samting ol i mas mekim

Ol Windows i gat wok bilong v2.6 client/server na SenseVoice-Small-ONNX (~414 MB, ol i bin kisim long ol upstream version, ol i no insait long dispela hap).

## Ol not

- Ol modela na ol samting bilong mekim wok i no stap long dispela repo ⁇ tasol ol patch na skripts (wanpela tupela dozen KB).
- Ol upgrade i save senisim ol senis long overlay na i mas stretim gen; Ctrl+Space i stap, na redim dispela long `config_client.py` shortcuts (empela F9, Alt+Q).

## Tok Pisin na Ol Kredit

Long hapsait bilong HaujetZhao/CapsWriter-Offline em MIT; ol patch na skriptim tok long dispela hap tu i MIT ⁇ lukim README.md.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

