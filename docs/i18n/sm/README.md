[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Saina Faʻaleleia Lomiga (Ctrl+Space toggle)

Client puna faaleleia faaopoopo Pupuni pule / autostart tusitusiga mo HaujetZhao/CapsWriter-Offline v2.6. suia taofi-CapsLock-e talanoa i se Ctrl + avanoa toggle, ma faasaʻo toe amata toilalo, faamalama console, leiloa faailoilo ma faagasologa e lei toe maua.

## Vaega

- Ctrl+Space press-to-toggle ma moni modifier+key fetaui; taofi le ki e le faaleaogaina, ma avanoa faigofie e le aafia
- Faʻatulagaina amata / taofi leo faʻailoina i le code (leai ni aseta manaʻomia); na o punctuation-vaai le filemu e le aofia ai
- Faʻasologa o afi masani i le SenseVoice (sili atu le saoasaoa ma le saʻo i luga o le CPU, tuʻufaʻatasia punctuation); faʻataʻitaʻiga ma maliega e leʻi paʻi
- E siaki e le pule i le 4 sekone taʻitasi: tulaga o le laau faagasologa, BrokenPipe, port 6016, tulaga fesootaiga, ma restarts vaega ua toilalo
- Tamaiti amataina ma CREATE_NO_WINDOW (leai ni faamalama uliuli console); VBS afifi startup ma le filifiliga boot autostart

## Amata vave

Fautuaina: sii mai le [faaputuga atoa ma faataitaiga, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ave i fafo o le taavale faiga ma tamoe `启动语音输入.bat`.
Press **Ctrl+Space** i so o se fanua sao e amataina le faamaumauina, ona toe fetaomi atu lea e tuu ai le tusitusiga.
Faʻapipiʻi tusi lesona: ave le aloaia v2.6 client.zip / server.zip ma le SenseVoice faʻataʻitaʻiga, tamoʻe `git apply patch.diff` i le aʻa (po kopi `overlay/`), ona kopiina lea o le `scripts/` i le faʻapipiʻiina o le aʻau.
Faataitaiga ala: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Manaoga

Pupuni ma aloaia v2.6 tagata e faaaogāina auaunaga / faigaluega faaopoopo SenseVoice-Small-ONNX faataitaiga (~ 414 MB, sii mai lomiga upstream, e le aofia ai iinei).

## Faʻamatalaga

- Models ma executables e le o i lenei repo ⁇ na puna patches ma tusitusiga (o ni nai dozen KB).
- Upstream upgrades overwrite suiga overlay ma manaomia toe patching; ua taofia Ctrl+Space, re-mapa i `config_client.py` shortcuts (eg F9, Alt+Q).

## Laisene & Faaunetupe

Upstream HaujetZhao/CapsWriter-Offline o MIT; patches ma tusitusiga iinei o MIT foi ⁇ tagai README.md.

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

