[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Eagrán Feabhsaithe Síneach CapsWriter-As Líne (Scoránaigh spáis Ctrl+)

Paiste foinse an chliaint móide scripteanna maoirseoir/uath-thosaithe Windows do HaujetZhao/CapsWriter-Offline v2.6. Cuirtear scorán Ctrl+ Space in ionad hold-CapsLock-to-talk, agus réitíonn sé teipeanna atosú, fuinneoga consól, leideanna in easnamh agus próisis neamhghnóthaithe.

## Features

- Ctrl+Space brúigh-go-scoránaigh le fíor-mhodhnóir+meaitseáil eochair; Ní chuireann a bhfuil an eochair ar ceal, agus tá Spás plain aon tionchar
- Leideanna fuaime tosaithe/stad sintéisithe a ghintear sa chód (níl aon sócmhainní ag teastáil); ní chuirtear isteach tost poncaíochta amháin
- Aistrigh an t-inneall réamhshocraithe go SenseVoice (níos tapúla agus níos cruinne ar an LAP, poncaíocht ionsuite); samhlacha agus prótacal gan teagmháil
- Seiceálann an maoirseoir gach 4 s: sláinte crann a phróiseáil, BrokenPipe, port 6016, staid nasc, agus atosaíonn sé an chuid ar theip air
- Seoladh leanaí le CREATE_NO_WINDOW (gan fuinneoga consól dubh); tosaithe VBS i bhfolach agus tús uathoibríoch roghnach

## Tosaíocht Ceart

Molta: íoslódáil an [cuachta iomlán le múnla, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), sliocht lasmuigh de thiomáint an chórais agus rith `启动语音输入.bat`.
Brúigh **Ctrl+Space** in aon réimse ionchuir chun taifeadadh a thosú, ansin brúigh arís chun an téacs a chur isteach.
Paiste láimhe: sliocht oifigiúil v2.6 client.zip / server.zip agus an tsamhail SenseVoice, reáchtáil `git apply patch.diff` sa fhréamh (nó cóip `overlay/`), ansin cóip `scripts/` chuig an fhréamh a shuiteáil.
Cosán múnla: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requirements

Windows le cliant/freastalaí oifigiúil v2.6 móide samhail SenseVoice-Small-ONNX (~ 414 MB, íoslódáilte ó eisiúintí réamhtheachtacha, nach bhfuil san áireamh anseo).

## Nótaí

- Níl múnlaí agus earraí inrite sa repo seo — níl ach paistí foinse agus scripteanna (cúpla dosaen KB).
- Forscríobhann uasghráduithe in aghaidh an tsrutha athruithe forleagan agus teastaíonn athphaisteáil; Tá Ctrl+Space in áirithe, athmapáil é in aicearraí `config_client.py` (m.sh. F9, Alt+Q).

## Ceadúnas & Creidtí

Is MIT é HaujetZhao/CapsWriter-Offline in aghaidh an tsrutha; tá paistí agus scripteanna anseo MIT freisin — féach README.md.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

