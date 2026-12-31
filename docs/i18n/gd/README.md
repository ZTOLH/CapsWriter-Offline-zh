[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Deasachadh Sìneach leasaichte CapsWriter-Offline (Ctrl + Space toggle)

Pasgan stòr teachdaiche a bharrachd air stiùirichean Windows / sgriobtaichean autostart airson HaujetZhao / CapsWriter-Offline v2.6. A’ dol an àite hold-CapsLock-to-talk le toggle Ctrl + Space, agus a’ càradh fàilligeadh ath-thòiseachadh, uinneagan tòcan, sanasan a tha a dhìth agus pròiseasan nach deach fhaighinn air ais.

## Feartan

- Ctrl + Space press-to-toggle le fìor mion-atharrachaidh + maidseadh iuchrach; cha bhith a’ cumail na h-iuchrach a’ cuir dheth, agus chan eil buaidh aig Space Space
- Cluasan claisneachd tòiseachaidh / stad co-cheangailte air an cruthachadh sa chòd (chan eil feum air maoin); chan eil sàmhchair puingeachaidh a-mhàin air a chuir a-steach
- Thionndaidh an einnsean bunaiteach gu SenseVoice (nas luaithe agus nas cruinne air CPU, puingeachadh togte); modailean agus protocol gun suathadh
- Bidh an neach-stiùiridh a’ sgrùdadh a h-uile 4 s: slàinte craoibhe pròiseas, BrokenPipe, port 6016, staid ceangail, agus ag ath-thòiseachadh a ’phàirt a dh’ fhàillig
- Clann air bhog le CREATE_NO_WINDOW (gun uinneagan tòcan dubh); tòiseachadh falaichte VBS agus autostart bròg roghainneil

## Tòisich luath

Air a mholadh: luchdaich sìos am [làn phasgan le modail, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), thoir a-mach taobh a-muigh draibhear an t-siostaim agus ruith `启动语音输入.bat`.
Brùth **Ctrl + Space** ann an raon cuir a-steach sam bith gus tòiseachadh air clàradh, agus an uairsin brùth a-rithist gus an teacsa a chuir a-steach.
Pàtran làimhe: thoir a-mach oifigeil v2.6 client.zip / server.zip agus am modal SenseVoice, ruith `git apply patch.diff` anns an fhreumh (no dèan lethbhreac de `overlay/`), an uairsin dèan lethbhreac de `scripts/` chun freumh stàlaidh.
Slighe modail: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Riatanasan

Windows le neach-dèiligidh / frithealaiche v2.6 oifigeil a bharrachd air modal SenseVoice-Small-ONNX (~ 414 MB, air a luchdachadh sìos bho sgaoilidhean shuas an abhainn, nach eil air a ghabhail a-steach an seo).

## Notaichean

- Chan eil modalan agus so-ghnìomhan san repo seo - dìreach pìosan stòr agus sgriobtaichean (beagan dhusan KB).
- Bidh ùrachadh shuas an abhainn a’ sgrìobhadh thairis air atharrachaidhean ath-chòmhdach agus feumach air ath-chòmhdach; Tha Ctrl + Space glèidhte, ath-mhapa e ann an geàrr-liostaichean `config_client.py` (me F9, Alt + Q).

## Cead & Crìdean

Suas an abhainn HaujetZhao/CapsWriter-Offline tha MIT; tha pìosan agus sgriobtaichean an seo cuideachd MIT - faic README.md.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

