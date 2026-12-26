[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. E emisetsa hold-CapsLock-to-talk ka Ctrl+Space toggle, mme e baakanya go palelwa ke go simolola sesha, difensetere tsa console, dikakantsho tse di tlhaelang le dithulaganyo tse di sa rekolweng.

## Dikarolo

- Ctrl+Space press-to-toggle le modifier+key matching; go tshwara senotlolo ga go phimolwe, mme Plain Space ga e ame
- Ditshwantsho tsa modumo tse di simololang/di emisang go dirisiwa mo khouting (ga go tlhokege gore o nne le didirisiwa); ga go tsenye modumo wa go didimala fela ka ntlha ya matshwao a khutso
- Enjene e e sa rulaganngwang e fetogile go SenseVoice (e potlakile le e e tlhomameng mo CPU, e na le dipharologano tse di tsentsweng mo teng); dikai le porokeramo ga di a kgorelediwa
- Mookamedi o tlhatlhoba metsotso e le 4 nngwe le nngwe: botsogo jwa setlhare sa thulaganyo, BrokenPipe, port 6016, boemo jwa go nna mo tseleng, mme a boele a simolole karolo e e senyegileng
- Bana ba simolotse ka CREATE_NO_WINDOW (ga go na difensetere tse ntsho tsa khonsolo); VBS e a fitlhegile e simolola le boot e e sa kgonegeng go simologa ka boithaopo

## Simolola ka Bonako

Go kgothalediwa gore: itseele [phuthuntshwana e e tletseng le modelo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), o ntshe kwa ntle ga sedirisiwa sa tsamaiso mme o tsamaise `启动语音输入.bat`.
Tlanya **Ctrl+Space** mo lefapheng lengwe le lengwe la go tsenya gore o kgone go simolola go rekota, mme morago ga moo o boele o tobetse gape go tsenya temana.
Patch ya seatla: ntsha v2.6 ya semmuso client.zip / server.zip le modula wa SenseVoice, tsamaisa `git apply patch.diff` mo motsweding (kana o kopolole `overlay/`), go tswa foo o kopolole zTP2Z kwa mothong wa go tsenya.
Tsela ya sekao: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ditlhokego

Windows e na le modiri wa semmuso wa motlhokomedi/server v2.6 mmogo le modiri ya SenseVoice-Small-ONNX (~414 MB, e e ntshiwang go tswa mo dikgatisong tsa pele ga yone, ga e akareditswe fano).

## Dintlha

- Ditshwantsho le dilo tse di ka dirisiwang ga di mo repo eno ⁇ fela diphuthelwana tsa motswedi le dikwalo (diketekete tsa KB).
- Go tokafatsa go ya pele go akaretsa diphetogo tsa overlay mme go tlhoka gore di boele di tshwaraganngwe; Ctrl+Space e bolokilwe, e dirisiwe gape mo dikarolong tse di khutshwane tsa `config_client.py` (kga.

## Laesense & Dikadimo

Kwa godimo ga HaujetZhao/CapsWriter-Offline ke MIT; diphitšhe le dikwalo tsa go kwala fano gape ke MIT ⁇ bona README.md.

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

