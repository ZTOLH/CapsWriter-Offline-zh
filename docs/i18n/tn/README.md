[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle) [Tsenya faele mo sekgwameng]

Go baakanya motswedi wa client le Windows supervisor/autostart scripts tsa HaujetZhao/CapsWriter-Offline v2.6. E emisetsa hold-CapsLock-to-talk ka Ctrl+Space toggle, mme e baakanya go palelwa ga go simolola gape, difensetere tsa console, diponagalo tse di tlhaelang le dithulaganyo tse di sa tsosiweng.

## Dikarolo

- Ctrl+Space press-to-toggle with real modifier+key matching; go tshwara konopo ga go phimole, le Plain Space ga e amege
- Go simololwa/go emisa ditshupo tsa modumo tse di tlhagisitsweng mo khoutung (ga go tlhokege dilo tse dingwe); tidimalo e e dirwang ka matshwao a puo fela ga e tsenngwe
- Enjene ya default e fetiseditswe go SenseVoice (e bonako ebile e nepagetse thata mo CPU, e na le matshwao a puo a a agilweng); dimotlelara le melao ga di a amega
- Mookamedi o tlhatlhoba 4 nngwe le nngwe ya s: thulaganyo ya go aga semela, BrokenPipe, boemakepe 6016, maemo a kgokagano, mme a tsenye karolo e e paletsweng
- Bana ba simolotswe ka CREATE_NO_WINDOW (ga go na difensetere tsa console tse dintsho); VBS e e fitlhegileng ya tshimologo le boutu ya kgetho ya go simolola

## Simolola ka Bonako

Go akantshiwa: downloader [full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ntsha mo system drive mme o dirise `启动语音输入.bat`.
Tobetsa **Ctrl+Space** mo karolong nngwe le nngwe ya go tsenya tshedimosetso gore o simolole go rekota, mme o bo o tobetsa gape go tsenya mokwalo.
Go ntsha semmuso v2.6 client.zip / server.zip le SenseVoice model, run `git apply patch.diff` mo mothong (kgotsa kopisa `overlay/`), mme o kopise `scripts/` go isa mothong wa tlhomamiso.
Tsela ya mofuta: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ditlhokego

Windows ka semmuso v2.6 client/server le SenseVoice-Small-ONNX model (~414 MB, e tserwe go tswa mo upstream releases, ga e akarediwe fano).

## Dintlha

- Dimojule le di-executable ga di mo polokelong eno ⁇ ke fela dikhopi tsa motheo le dikwalo (diketekete tsa dikilobate).
- Go tokafatsa go kwa godimo go tla kwala mo godimo ga diphetogo tsa overlay mme go tlhoka gore o di tsenye gape; Ctrl+Space e boloketswe, e dire gape ka ditsela tse dikhutshwane tsa `config_client.py` (sekao F9, Alt+Q).

## Laesense & Dikadimo

Upstream HaujetZhao/CapsWriter-Offline ke MIT; di patch le dikwalo tse di fa le tsona ke tsa MIT ⁇ bona README.md.

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

