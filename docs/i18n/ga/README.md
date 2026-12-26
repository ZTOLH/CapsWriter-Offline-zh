[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Édition Feabhsaithe na Síne (Ctrl+Space toggle)

Patch foinse chliaint chomh maith le scripts Windows supervisor / autostart do HaujetZhao/CapsWriter-Offline v2.6. Athraíonn sé hold-CapsLock-to-talk le toggle Ctrl+Space, agus déanann sé mí-thosaigh athnuaite, fuinneoga an chonsóil, comharthaí a chaill agus próisis nach bhfuair siad.

## Features

- Ctrl+Space press-to-toggle le fíor-mhodhóir+chléas ag teacht; ní dhéanann an ghné a choinneáil ann, agus níl spás simplí á gcur i bhfeidhm
- Cinntíocht fuaime athnuaite/cinntíithe a ghineáltar i gcód (ní gá aon shócmhainní); ní chuireann síleann ach le pointeáil isteach
- Inneal réamhshocraithe a athrú go SenseVoice (a bheith níos tapa agus níos cruinne ar an CPU, punctuation tógáilte); modhanna agus prótacal gan teagmháil
- Déanann an t-ionadóir seiceáil gach 4 s: sláinte craobh próiseála, BrokenPipe, port 6016, stádas nasc, agus aththosaigh an chuid mícheart
- Leanaí a cuireadh ar bun le CREATE_NO_WINDOW (gan fhuinneoga dúch console); tosaíocht VBS falaithe agus auto-start boot roghnach

## Tosaíocht Ceart

Moltar: [Búnta iomlán le tsamhail, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), an dráma córas a tharraingt amach agus `启动语音输入.bat` a chur i bhfeidhm.
Tóg **Ctrl+Space** i ngach réimse iontrála chun tús a chur le taifeadadh, ansin brúigh arís chun an téacs a chur isteach.
Patch lámhachtach: tarraingt v2.6 oifigiúil client.zip / server.zip agus an múnla SenseVoice, rith `git apply patch.diff` sa bhun (nó cóipeáil `overlay/`), ansin cóipeáil zTP2Z go dtí an bhun suiteála.
Modhál: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requirements

Windows le v2.6 oifigiúil cliant / seirbhís a chur leis an tsamhail SenseVoice-Small-ONNX (~ 414 MB, íoslódáilte ó scaoileadh suassealach, ní chuimsítear anseo).

## Nótaí

- Ní bhíonn samhlacha agus feidhmchláir sa repo ⁇ seo ach patches agus scripts foinse (a roinnt déagáin KB).
- Tá athchóirithe suas go dtí an sruth a scríobh thar athruithe ar overlay agus gá iad a ath-patching; Ctrl+Space atá sé ar fáil, ath-mapa é i shortháiseanna `config_client.py` (e.g. F9, Alt+Q).

## Ceadúnas & Creidtí

Upstream HaujetZhao/CapsWriter-Offline is MIT; patches agus scripts anseo freisin MIT ⁇ féach README.md.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

