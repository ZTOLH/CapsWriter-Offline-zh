[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Saina Faʻaleleia Lomiga (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Replaces hold-CapsLock-to-talk with a Ctrl+Space toggle, and fixes restart failures, console windows, missing cues and unrecovered processes.

## Vaega

- Ctrl+Space press-to-toggle with real modifier+key matching; o le taofiofia o le ki e lē faalēaogāina, ma e lē aafia ai le avanoa
- Synthesized amata / taofi leo faʻailo na faia i le code (leai ni mea taua manaʻomia); o le punctuation-na o le filemu e le faʻaofiina
- afi faaletonu fesuiaʻi i SenseVoice (televave ma sili atu le saʻo i luga o CPU, fausia-i faailoga tusi); faataitaiga ma maliega untouched
- Siaki e le supavaisa 4 s uma: faagasologa o le soifua maloloina laau, BrokenPipe, taulaga 6016, sootaga tulaga, ma restarts le vaega ua lē mafai
- Tamaiti faalauiloa ma CREATE_NO_WINDOW (leai se faamalama uliuli console); natia VBS startup ma tuu i le faitalia seevae autostart

## Amata vave

Fautuaina: download le [atoatoa faaputuga ma faataitaiga, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), aveese mai fafo o le faiga taavale ma taufetuli `启动语音输入.bat`.
Press **Ctrl+Space** i so o se fanua sao e amata ai le faamaumauina, ona toe fetaomi lea e faaofi ai le mau.
Tusi lesona patch: aveese aloaia v2.6 client.zip / server.zip ma le SenseVoice faʻataʻitaʻiga, tamoe `git apply patch.diff` i le aʻa (poʻo kopi `overlay/`), ona kopi lea o le `scripts/` i le faʻapipiʻi aʻa.
Faataitaiga ala: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Manaoga

Pupuni ma aloaia v2.6 kalani / faigaluega faaopoopo SenseVoice-Laiti-ONNX faataitaiga (~ 414 MB, sii mai i luga o le tuusaunoaga, e le o aofia ai iinei).

## Faʻamatalaga

- Faataitaiga ma executables e le o i lenei repo ⁇ na puna patches ma tusitusiga (a nai tasene KB).
- Upstream faaleleia overwrite suiga overlay ma manaomia toe patching; ua taofia Ctrl + Space, remap ai i auala 'alo `config_client.py` (eg F9, Alt + Q).

## Laisene & Faaunetupe

Upstream HaujetZhao/CapsWriter-Offline o MIT; patches ma tusitusiga iinei e MIT foi ⁇ vaʻai README.md.

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

