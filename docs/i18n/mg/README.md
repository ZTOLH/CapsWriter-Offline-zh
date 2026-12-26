[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Sinoa Fanatsarana (Ctrl+Fiteny fifindrana)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Manolo ny hold-CapsLock-to-talk amin'ny Ctrl+Space, ary manamboatra tsy fahombiazana famerenana amin'ny laoniny, varavarankely console, teboka tsy hita sy dingana tsy sitrana.

## Endri-javatra

- Ctrl+Space tsindrio-ny-fampidirana amin'ny tena mpanova + fanalahidy mifanentana; tsy manafoana ny fanaraha-maso ny fanalahidy, ary tsotra Space dia tsy voakasik'izany
- Fampidirana feo sy famantarana ny fanombohana sy fijanonana voajanahary novokarina tamin'ny kaody (tsy ilaina ny fananana); tsy ampidirina ny fahanginana misy teboka fotsiny
- Ny motera tsy voatery dia niova ho SenseVoice (faingana sy marina kokoa amin'ny CPU, famaritana voatokana); tsy misy fiantraikany ny maodely sy ny protocol
- Ny mpanara-maso dia manamarina isaky ny 4 segondra: fahasalaman'ny hazo dingana, BrokenPipe, seranan-tsambo 6016, ny toetry ny fifandraisana, ary mamerina manomboka indray ny ampahany tsy mahomby
- Nampidirina tamin'ny CREATE_NO_WINDOW (tsy misy varavarankely mainty amin'ny console); fanombohana VBS miafina sy fanombohana mandeha ho azy tsy voatery

## Manomboka haingana

Fomba iray: misintona ny [fampidirana feno miaraka amin'ny maodely, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), esory ivelan'ny rafitra ary alefaso `启动语音输入.bat`.
Tsindrio **Ctrl+Space** ao amin'ny saha fidirana rehetra hanombohana ny firaketana, ary tsindrio indray hametraka ny lahatsoratra.
Patch an-tanana: esory ny v2.6 ofisialy client.zip / server.zip sy ny modely SenseVoice, mihazakazaka `git apply patch.diff` ao amin'ny root (na kopia `overlay/`), avy eo ampidiro `scripts/` ho any amin'ny faka fametrahana.
Fomba fitarihana: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Fepetra takiana

Windows miaraka amin'ny mpanjifa / mpizara ofisialy v2.6 miampy modely SenseVoice-Small-ONNX (~ 414 MB, alaina avy amin'ny famoahana mivantana, tsy tafiditra eto).

## Fanamarihana

- Modely sy azo ampiharina tsy ao amin'ity repo ⁇ ity ihany no loharano patches sy script (azo amby roa ambin'ny folo KB).
- Ny fanavaozana mialoha dia manisy fanitsiana ny fiovan'ny overlay ary mitaky patch indray; Ctrl+Space no voatokana, mamerina mametaka azy amin'ny famintinana `config_client.py` (ohatra F9, Alt+Q).

## Fahazoan-dàlana sy trosa

Upstream HaujetZhao/CapsWriter-Offline dia MIT; ny patches sy script eto koa dia MIT ⁇ jereo ny README.md.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

