[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Edicion melhorada chinesa fòra linha (Ctrl+Espaci toggle)

Correccion de font client mai scripts de supervisor/autoaviada de Windows per HaujetZhao/CapsWriter-Offline v2.6. Remplaça hold-CapsLock-to-talk per un bascule Ctrl+Espaci, e corregís los fracasses de reaviada, las fenèstras de consola, los indicis mancants e los processus pas recuperats.

## Caracteristicas

- Ctrl+Espaci pression-per-toggle amb correspondéncia de modificator real+claus; manténer la tòca anulla pas, e l'espaci simple es pas afectat
- Indicis àudio de començament/arrèst sintetizats generats en còde (pas d'actiu necessari); lo silenci solament de ponctuacion es pas inserit
- Motor per defaut passat a SenseVoice (mai rapid e mai precís sus CPU, ponctuacion incorporada); modèls e protocòl intocats
- Lo supervisor verifica cada 4 s: santat de l'arbre de processus, BrokenPipe, pòrt 6016, estat de connexion, e reavia la partida fracassada
- Enfants lançats amb CREATE_NO_WINDOW (pas de fenèstras de consòla negras); arrenjament VBS amagat e autoaviada d'arrenjament opcional

## Començament rapid

Recomandat: telecargatz lo [paquet complet amb modèl, 553 Mo](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraire en defòra de l'unitat del sistèma e executar `启动语音输入.bat`.
Picatz **Ctrl+Espaci** dins quin camp d'entrada que siá per començar l'enregistrament, puèi quichatz tornarmai per inserir lo tèxte.
Parche manual: extraire l'oficial v2.6 client.zip / server.zip e lo modèl SenseVoice, executar `git apply patch.diff` dins la raiç (o copiar `overlay/`), puèi copiar `scripts/` dins la raiç d'installacion.
Camin del modèl: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requèstas

Windows amb client/servidor v2.6 oficial mai lo modèl SenseVoice-Small-ONNX (~414 Mo, telecargat de las versions en amont, pas inclus aicí).

## Notas

- Los modèls e los executables son pas dins aqueste repositòri — sonque de correccions e d'escripts font (qualques desenats de KB).
- Las mesas a jorn en amont subrescrivon los cambiaments de superposicion e demandan de tornar corregir; Ctrl+Espaci es reservat, lo tornatz cartografiar dins d'acorchis `config_client.py` (p. ex. F9, Alt+Q).

## Licéncia e credits

Upstream HaujetZhao/CapsWriter-Offline es MIT; los correccions e los scripts son tanben MIT — veire README.md.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

