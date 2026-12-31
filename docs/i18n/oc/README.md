[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edicion melhorada en chinés (Ctrl+Espaci)

Patch de font del client mai los scripts de supervision/autostart de Windows per HaujetZhao/CapsWriter-Offline v2.6. Reemplaça hold-CapsLock-to-talk amb un Ctrl+Space, e corregís los reiniciaments falhats, las fenèstras de consola, las indicacions mancantas e los procèsses non recuperats.

## Caracteristicas

- Ctrl+Espaci per cambiar amb la correspondéncia vertadièra de modificator+clavièr; gardar la clau anulla pas, e l'espaci plan es pas tocat
- Las indicacions sonòras de començament/parada sintetizadas generadas en còde (pas cap d'actius necessaris); lo silenci es pas inserit
- Lo motor per defaut cambiat a SenseVoice (mai rapid e mai precís sul CPU, ponctuation integrada); modèls e protocòl pas tocat
- Lo supervisor contraròtla cada 4 s: l'estat de l'arbre del procès, BrokenPipe, pòrt 6016, estat de connexion, e torna començar la partida qu'es pas bona
- Los enfants lançats amb CREATE_NO_WINDOW (pas de fenèstras negras de la consòla); amagat VBS e opcional auto-començament d'inici

## Començament rapid

Recomandat: descargar lo [paquet complet amb modèl, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraire fòra del sistèma e executar `启动语音输入.bat`.
Primièr, picatz **Ctrl+Space** dins un camp d'entrada per començar l'enregistrament, puèi tornètz lo pressionar per inserir lo tèxte.
Patch manuau: extraire v2.6 oficial client.zip / server.zip e lo modèl SenseVoice, executar `git apply patch.diff` dins la raiç (o copiar `overlay/`), puèi copiar ZPT2Z a l'installacion de la raiça.
Modèl de camin: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requèstas

Windows amb v2.6 client/servidor oficial mai SenseVoice-Small-ONNX (~414 MB, descargat de las versions precedentas, pas inclusas aicí).

## Notas

- Los modèls e executables son pas dins aqueste repo ⁇ solament de patchs e scripts (qualques desenas de KB).
- Las actualizacions en amont remplaçan las modificacions de superposicion e demandan un nòu patch; Ctrl+Espaci es reservat, lo remap dins los accèsses `config_client.py` (per exemple F9, Alt+Q).

## Licéncia e credits

Upstream HaujetZhao/CapsWriter-Offline es MIT; los parches e scripts aquí son tanben MIT ⁇ veire README.md.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

