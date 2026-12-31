[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch stòr neach-dèiligidh a bharrachd air sgriobtaichean stiùiriche / tòiseachaidh fèin-ghluasadach Windows airson HaujetZhao/CapsWriter-Offline v2.6. A 'dol an àite hold-CapsLock-to-talk le togal Ctrl+Space, agus a' rèiteachadh fàilligean ath-thòiseachadh, uinneagan console, cuisean a tha a dhìth agus pròiseasan nach deach fhaighinn air ais.

## Feartan

- Ctrl+Space press-to-toggle with real modifier+key matching; cha bhith a 'cumail an iuchair a' cur dheth, agus chan eil àite sìmplidh air a bhualadh
- Stiùireadh èisteachd tòiseachaidh / stad a chaidh a chruthachadh ann an còd (chan eil feumalachdan riatanach); chan eil sàmhchair punctuation-only air a chuir a-steach
- Innealan bunaiteach air an tionndadh gu SenseVoice (nas luaithe agus nas cruinne air CPU, punctuation a-steach); modalan agus pròtacal gun mhilleadh
- Supervisor sgrùdadh gach 4 s: pròiseas craobh slàinte, BrokenPipe, port 6016, ceangal stàite, agus ath-thòiseachadh a 'phàirt fàilte
- Clann a chaidh a chur air bhog le CREATE_NO_WINDOW (gun uinneagan console dubh); tòiseachaidh VBS falaichte agus tòiseachaidh fèin-ghluasadach tòiseachaidh roghainneil

## Tòisich luath

Air a mholadh: luchdaich sìos an [buidheann iomlan le modail, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), thoir às taobh a-muigh draibhear an t-siostaim agus ruith `启动语音输入.bat`.
Brùth **Ctrl+Space** ann an raon inntrigidh sam bith gus tòiseachadh air clàradh, agus brùth a-rithist gus an teacsa a chur a-steach.
Patch làimhe: a 'toirt a-mach oifigeil v2.6 client.zip / server.zip agus am modail SenseVoice, ruith `git apply patch.diff` anns an fhrith (no lethbhreac `overlay/`), an uairsin lethbhreach `scripts/` chun fhrith stàlaidh.
Slighe mhodail: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Riatanasan

Windows le v2.6 oifigeil neach-dèiligidh / frithealaiche a bharrachd air modail SenseVoice-Small-ONNX (~ 414 MB, a chaidh a luchdachadh sìos bho sgaoilidhean upstream, nach eil air an toirt a-steach an seo).

## Notaichean

- Chan eil modalan agus executables anns an repo seo ⁇ chan eil ach pàistean agus sgriobtaichean tùsail (feadhainn de dhusan KB).
- Bidh ùrachaidhean suas-shruth a 'cur thairis air atharrachaidhean còmhdaich agus a' feumachdainn ath-leasachaidh; Tha Ctrl+Space glèidhte, ath-mhapaich e ann an geàrr-chunntasan `config_client.py` (me F9, Alt+Q).

## Cead & Crìdean

Upstream HaujetZhao/CapsWriter-Offline is MIT; tha pacaidean agus sgriobtaichean an seo cuideachd MIT ⁇ faic README.md.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

