[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch foinse cliant chomh maith le scripteanna maoirseachta / tosaithe uathoibríoch Windows do HaujetZhao/CapsWriter-Offline v2.6. Cuirtear hold-CapsLock-to-talk in ionad le togal Ctrl+Space, agus déantar earráidí athghníomhachta, fuinneoga consól, leideanna atá ar iarraidh agus próisis nár aisghabháil a shocrú.

## Features

- Ctrl + Spás brú chun togáil le fíor-athraitheoir + eochair a mheaitseáil; ní cheadaíonn an eochair a choinneáil, agus níl tionchar ag Spás simplí
- Tús / stop fuaime sintéiseach a ghintear i gcód (ní gá aon sócmhainní); ní chuirtear sásamh poncáideach isteach
- Inneall réamhshocraithe a aistriú go SenseVoice (níos tapa agus níos cruinne ar CPU, ponctuaíocht tógtha); múnlaí agus prótacal gan teagmháil
- Seiceálann maoirseoir gach 4 s: stádas crann próisis, BrokenPipe, calafort 6016, staid nasc, agus atosaíonn sé an chuid a theip
- Clann a seoladh le CREATE_NO_WINDOW (gan fuinneoga consól dubh); tús VBS i bhfolach agus tús uathoibríoch tosaithe rogha

## Tosaíocht Ceart

Moltar: íoslódáil an [buntáiste iomlán le samhail, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), a bhaint as tiomáint an chórais agus `启动语音输入.bat` a reáchtáil.
Cliceáil **Ctrl+Space** in aon réimse ionchuir chun tosú ag taifeadadh, agus ansin brúigh arís chun an téacs a chur isteach.
Patch láimhe: v2.6 oifigiúil a bhaint client.zip / server.zip agus an mhúnla SenseVoice, `git apply patch.diff` a reáchtáil sa fhréamh (nó cóipeáil `overlay/`), ansin cóipeáil ar `scripts/` go dtí an fhréamh suiteála.
Bealach samhlaíochta: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requirements

Windows le v2.6 oifigiúil cliant / freastalaí chomh maith le samhail SenseVoice-Small-ONNX (~ 414 MB, íoslódáilte ó scaoileadh uasshrutha, nach bhfuil san áireamh anseo).

## Nótaí

- Níl samhlacha agus inchuirthithe sa stór seo ⁇ pacáistí foinse agus scripteanna amháin (caidríocht cúpla doicín KB).
- Déantar uasghrádú thuasshrutha a athscríobh ar athruithe os cionn agus éilíonn siad ath-patcháil; tá Ctrl+Spás á gcur in áirithe, athmhapáil é i gcortacháin `config_client.py` (m.sh. F9, Alt+Q).

## Ceadúnas & Creidtí

Tá HaujetZhao/CapsWriter-Offline MIT; tá patches agus scripteanna anseo freisin ag MIT ⁇ féach README.md.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

