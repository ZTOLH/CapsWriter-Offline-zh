[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Sinoa Fanatsarana ny Famoahana (Ctrl+Space mifamadika)

Manolo ny hold-CapsLock-to-talk amin'ny alalan'ny Ctrl+Space, ary manamboatra ny tsy fahombiazan'ny famerenana indray, ny varavarankelin'ny console, ny tsindry tsy hita sy ny dingana tsy azo averina.

## Endri-javatra

- Ctrl+Space tsindrio-to-toggle amin'ny tena modifier+key mifanentana; mihazona ny fanalahidy tsy hanafoana, ary tsotra Space dia tsy voakasik'izany
- Synthesized manomboka / mijanona feo famantarana niteraka ao amin'ny fehezan-dalàna (tsy ilaina ny fananana); tsipelina ihany fa ny fahanginana dia tsy nampidirina
- Default maotera niova ho SenseVoice (haingana sy marina kokoa amin'ny CPU, naorina-in punctuation); modely sy ny protocol tsy voakitika
- Mpanara-maso mijery isaky ny 4 s: dingana hazo fahasalamana, BrokenPipe, seranan-tsambo 6016, fifandraisana fanjakana, ary hamerina ilay tsy nahomby ampahany
- Ankizy natomboka tamin'ny CREATE_NO_WINDOW (tsy misy varavarankely mainty console); miafina VBS startup sy tsy voatery boot autostart

## Manomboka haingana

Soso-kevitra: misintona ny [fonosana feno miaraka amin'ny maodely, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), esory ivelan'ny rafitra drive ary mihazakazaha `启动语音输入.bat`.
Tsindrio ny **Ctrl+Space** amin'ny sehatra fidirana rehetra hanombohana ny fandraisam-peo, avy eo tsindrio indray mba hampidirana ny lahatsoratra.
Fanamboarana an-tanana: esory ny client.zip / server.zip ofisialy v2.6 sy ny maodely SenseVoice, mihazakazaha `git apply patch.diff` ao amin'ny faka (na kopia `overlay/`), avy eo kopia `scripts/` mankany amin'ny fototry ny fametrahana.
Làlan'ny modely: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Fepetra takiana

Windows miaraka amin'ny mpanjifa / mpizara ofisialy v2.6 miampy modely SenseVoice-Small-ONNX (~ 414 MB, alaina avy amin'ny famoahana ambony, tsy tafiditra eto).

## Fanamarihana

- Tsy ao anatin'ity tahiry ity ny modely sy ny rindrambaiko azo tanterahina ⁇ ny patch sy script loharano ihany (ambany am-polony KB).
- Ny fanavaozana ambony dia manoratra ny fiovan'ny overlay ary mitaky fanamboarana indray; Ctrl + Space no voatokana, mamerina azy amin'ny hitsin-dàlana `config_client.py` (ohatra F9, Alt + Q).

## Fahazoan-dàlana sy trosa

Upstream HaujetZhao/CapsWriter-Offline dia MIT; ny patch sy script eto koa dia MIT ⁇ jereo README.md.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

