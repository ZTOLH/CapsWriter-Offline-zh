[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch di fonte di u cliente più script di supervisore di Windows / autostart per HaujetZhao / CapsWriter-Offline v2.6. Sustituisce hold-CapsLock-to-talk cun Ctrl+Space toggle, è corregge i fallimenti di riavvia, Windows di console, cues mancanti è prucessi micca recuperati.

## Carattiristichi

- Ctrl+Space press-to-toggle cù modificatore reale + corrispondenza di chjave; tenendu a chjave ùn annulla, è u spaziu pianu ùn hè micca affettatu
- Cues audio sintetizzati di start/stop generati in codice (nessun attivu necessariu); u silenziu di puntuazione solu ùn hè micca inseritu
- U mutore predeterminatu hà cambiatu à SenseVoice (più veloce è più precisu nantu à CPU, puntuazione integrata); mudelli è protocolu intatti
- U supervisore verifica ogni 4 s: a salute di l'arburu di prucessu, BrokenPipe, u portu 6016, u statu di cunnessione, è riavvia a parte falluta
- I zitelli lanciati cù CREATE_NO_WINDOW (senza Windows console nera); avviu VBS nascostu è autostart opzionale

## Avviu rapidu

Cunsigliu: scaricate u [bundle cumpletu cù mudellu, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), estrae fora di l'unità di u sistema è eseguite `启动语音输入.bat`.
Press **Ctrl+Space** in ogni campu di input per inizià a registrazione, dopu appughjà novu per inserisce u testu.
Patch manuale: estrae u cliente ufficiale v2.6 client.zip / server.zip è u mudellu SenseVoice, eseguite `git apply patch.diff` in a radica (o copiate `overlay/`), poi copiate `scripts/` à a radica di installazione.
Percorsu mudellu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Riquisiti

Windows cù u cliente / server ufficiale v2.6 più u mudellu SenseVoice-Small-ONNX (~ 414 MB, scaricatu da versioni upstream, micca inclusu quì).

## Note

- I mudelli è eseguibili ùn sò micca in questu repo - solu patch di fonte è scripts (pochi decine di KB).
- L'aghjurnamenti upstream sovrascrivenu i cambiamenti di sovrapposizione è necessitanu ri-patching; Ctrl+Space hè riservatu, rimappà in i shortcuts `config_client.py` (per esempiu, F9, Alt+Q).

## Licenza e crediti

Upstream HaujetZhao/CapsWriter-Offline hè MIT; patches è script quì sò ancu MIT - vede README.md.

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

