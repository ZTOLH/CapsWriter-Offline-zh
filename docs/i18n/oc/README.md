[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edicion chinesa melhorada (Ctrl+Espaci susvolopament)

Lo client patch font plus Windows supervisor/autostart scripts per HaujetZhao/CapsWriter-Offline v2.6. Remplaça lo stop-CapsLock-to-talk amb un Ctrl+Space toggle, e corrige los fallis de reiniciament, las finèstas de consolas, las signas manquentas e los projèctes pas recuperats.

## Caracteristicas

- Ctrl+Espaci premir-a-acoplar amb modificator real+matching de clau; tenent la clau anula pas, e espaci plan es pas afectat
- Las indicacions audio de començament/arrèst sintetizadas generadas en còdi (pas cap d'actives necessaris); se n'insèrta pas de silenci que per punctualizacion
- Motor defaut cambiat a SenseVoice (mai rapid e mai precís sus la CPU, punctuation integrada); modèls e protocòl intactes
- Lo supervisor verifica cada 4 s: l'estat de l'arbre de procession, BrokenPipe, port 6016, estat de connexion, e reinicièt la partida fallida
- Infants lançats amb CREATE_NO_WINDOW (pas de fenèstras de consola negra); iniciacion oculta VBS e arrancament automatic opcional de l'iniciativa

## Començament rapid

Recomandat: descargar lo [paquet complet amb modèl, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraire fòra de la disqueta del sistèma e executar `启动语音输入.bat`.
Prèsi **Ctrl+Space** dins un camp d'entrada per començar l'enregistrament, puèi prètz de nòu per inserir lo tèxte.
Patch manual: extraire v2.6 client.zip / server.zip oficial e lo modèl SenseVoice, executar `git apply patch.diff` dins la raça (o copiar `overlay/`), puèi copiar ZTF2Z a l'installacion de raça.
Modèl de camin: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requèstas

Windows amb lo client/serveur oficial v2.6 plus lo modèl SenseVoice-Small-ONNX (~414 MB, descargat de las versions en avanç, pas inclusit aicí).

## Notas

- Los modèls e executables son pas dins aquel repo ⁇ solament de patches de font e de scripts (degunas dozenas de KB).
- Las actualizacions a l'avança sovescritz de cambiaments de sovraposicion e requeren un re-patch; Ctrl+Space es reservat, remapizatz-lo dins los racinals `config_client.py` (per exemple F9, Alt+Q).

## Licéncia e credits

Al delà de HaujetZhao/CapsWriter-Offline es MIT; los patches e scripts aquí son tanben MIT ⁇ veire README.md.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

