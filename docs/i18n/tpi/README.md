[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Klient source patch plus Windows supervisor/autostart script bilong HaujetZhao/CapsWriter-Offline v2.6. Replaces hold-CapsLock-to-talk with a Ctrl+Space toggle, na fixes restart failures, console windows, missing cues and unrecovered processes.

## Ol samting

- Ctrl+Space press-to-toggle with real modifier+key matching; holim ki i no ken cancel, na plain Space i no inap
- Ol i kamapim ol tok bilong kirapim/pasim long kod (no gat wok long kisim ol samting); no gat pawa bilong putim tok
- Ol i senisim ol mak bilong en long SenseVoice (ol i mekim wok hariap na stret moa long CPU, ol i wokim pinis ol tok bilong makim taim); ol man i no senisim ol model na protokol
- Supervisor i sekim olgeta 4-pela seken: proses diwai helt, BrokenPipe, port 6016, koneksen stat, na kirapim gen dispela hap i no wok gut
- Ol pikinini i stat wantaim CREATE_NO_WINDOW (no gat ol blakpela windo bilong konsole); hait VBS stat na opsional boot autostart

## Kisim Wok hariap

Rekomenda: Daunloodim [full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), rausim long sistem draiv na ronim `启动语音输入.bat`.
Putim **Ctrl+Space** long wanpela hap bilong rait na bai yu ken statim rekoding, na bihain putim gen dispela pes bilong putim teks.
Man i yusim patch: kisim toksave long v2.6 client.zip / server.zip na SenseVoice model, `git apply patch.diff` ran long rot (o kopim ), `overlay/` na bihain kopim Z `scripts/` TF2Z long root bilong putim.
Rot bilong ol samting i kamap: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ol samting ol i mas mekim

Windows wantaim v2.6 klient/server na SenseVoice-Small-ONNX model (~414 MB, ol i bin daunlod long ol nupela pablikesen, no stap insait long dispela).

## Ol not

- Ol model na executable i no stap long dispela repo ol source patch na skrip (a few dozen KB).
- Ol nupela senis long ol samting i kamap long taim bilong ol dispela senis bai senisim ol senis na bai yu mas stretim gen; Ctrl+Space em i reserve, redim gen long `config_client.py` shortcut (olsem F9, Alt+Q).

## Tok Pisin na Ol Kredit

Upstream HaujetZhao/CapsWriter-Offline em MIT; ol patch na skrip tu i bilong MIT lukim README.md.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

