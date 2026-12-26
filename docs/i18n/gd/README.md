[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch stòr neach-dèiligidh a bharrachd air Windows supervisor / autostart sgriobtan airson HaujetZhao/CapsWriter-Offline v2.6. A 'cur àite hold-CapsLock-to-talk le Ctrl + Space toggle, agus a' fuasgladh ath-thòiseachadh mearachdan, uinneagan console, dìomhair a dhìth agus pròiseasan nach eil air an faighinn air ais.

## Feartan

- Ctrl+Space press-to-toggle le fìor modifier+key match; cha toir an tasgadh air a 'chleach dheth, agus chan eil Plain Space air a h-amachadh
- Tha comharran fuaimeachaidh / stad air an stoidhleadh ann am còd (chan eil feum air stuth); chan eil dìon a 'cur a-steach ach sìonachd punctuation
- Inneal-inneal bunaiteach air atharrachadh gu SenseVoice (leasair agus nas cruinne air CPU, punctuation a chaidh a thogail ann); modailean agus pròtacal gun teagamh
- Bidh an neach-cumail sùil air gach 4 s: trioblaid craobh pròiseas, BrokenPipe, port 6016, stàit ceangal, agus ath-thòiseachadh an phàirt mì-fhillte
- Chaidh clann a chuir air bhog le CREATE_NO_WINDOW (ga bhith a ' toirt uinneagan console dubh); tòiseachadh VBS falaichte agus fèin-tòiseachadh ath-thòiseachadh roghainneil

## Tòisich luath

Moladh: luchdachadh a-nuas an [bhuntail iomlan le modail, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), tarraing a-mach às an draibhear siostam agus ruith `启动语音输入.bat`.
Press **Ctrl+Space** ann an raon inntrigidh sam bith gus tòiseachadh air clàradh, agus an uairsin press a-rithist gus an teacsa a chur a-steach.
Patch làimhe: a thoirt a-mach oifigeil v2.6 client.zip / server.zip agus an SenseVoice modail, ruith `git apply patch.diff` ann am fuath (no lethbhreac `overlay/`), an uairsin lethbhreach `scripts/` gu root stàlaidh.
Modal slighe: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Riatanasan

Windows le v2.6 oifigeil neach-dèiligidh / seirbheis a bharrachd air model SenseVoice-Small-ONNX (~ 414 MB, luchdachadh sìos bho sgaoilidhean suas-sruth, chan eil e air a thoirt a-steach an seo).

## Notaichean

- Chan eil modailean agus cur-seachadan anns an repo seo ⁇ ach pàirtean stòr agus sgriobtan (beagan de dhusan KB).
- Bidh ùrachaidhean suas air adhart a 'sgrìobhadh atharrachaidhean còmhdach agus a' toirt feum air ath-cheangal; Tha Ctrl+Space air a shònrachadh, ath-chapaich e ann an geàrr-chuairteachan `config_client.py` (me F9, Alt+Q).

## Cead & Crìdean

Tha HaujetZhao/CapsWriter-Offline a 'dol suas MIT; tha pàirtean agus sgrìobhainnean an seo cuideachd MIT ⁇ faic README.md.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

