[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter- Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch di u sorgenti clientu e scripts di supervisione/avviamentu automaticu Windows pi HaujetZhao/CapsWriter-Offline v2.6. Rimpiazza hold-CapsLock-to-talk cu un comutaturi Ctrl+Spàziu, è risolvi i fallimenti di riavviu, finestri dâ cunsola, indicazioni mancanti e prucessi nun ricuperati.

## Carattiristichi

- Ctrl+Spàzziu pi comutari cu modificaturi veru e tasti ca si arricordanu; tinniri lu tastu nun annulla, e Spaziu ordinariu nun è affruntatu
- Sintetizzati i signali audio di start/stop ginirati in codice (nisun risorsa necessaria); u silenziu sulu pi punintura nun è misi
- U motori predefinitu passa à SenseVoice (più veloce e più precisu in CPU, punizzazioni incorporata); i mudelli è u protocollu restanu intatti
- U supervisori verifica ogni 4 s: l'integrità di l'arburi di processu, BrokenPipe, porta 6016, statu dâ cunnessione e riavvia a parti fallita
- I figlioli sò lanciati cù CREATE_NO_WINDOW (nisun finestri neri di console); avviu VBS nascosta è autoavviu opziunale

## Avviu rapidu

Raccomandatu: scaricà u [pacchettu cumpletu cù mudellu, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), estrapolà fora di l'unità di sistema è eseguisce `启动语音输入.bat`.
Premete **Ctrl+SpàzziuZTPBz nta nu campu di scrittura pi accuminciari a rigistrazzioni, poi preme ancora pi misi lu testu.
Patch manuale: estrazione ufficiali v2.6 client.zip / server.zip è u mudellu SenseVoice, eseguite `git apply patch.diff` in a radice (o copiate Z TP1Z), poi copiate U `scripts/` à a radici di installazione.
Percorsu di u mudellu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Riquisiti

Windows cù u cliente/servitore ufficiali v2.6 e lu mudellu SenseVoice-Small-ONNX (~414 MB, scarichiatu da rilazzioni ascendenti, nun inclusu quì).

## Note

- I mudelli è l'eseguibili ùn sò micca in stu repository - solu patch di sorgenti e script (un pocu decine KB).
- L'aghjurnamenti a cchiù avanti suprascrivenu i canciamenti di sovrapposizione è richiedanu una nova cupiatura; Ctrl+Spàziu hè riservatu, remappalu in scurciatoie `config_client.py` (per esempiu F9, Alt+Q).

## Licenza e crediti

U pruggettu di l'upstream HaujetZhao/CapsWriter-Offline è MIT; i patch e li script chi ci sunnu quì sò puru MIT — vedi README.md.

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

