[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline China ñe'ẽporãhaipyre oñemombaretevéva (Ctrl+Espacio toggle)

Ñembopyahu moñepyrũha cliente ha Windows supervisor/autostart script HaujetZhao/CapsWriter-Offline v2.6 peg̃uarã. Oñemoambue hold-CapsLock-to-talk peteĩ toggle Ctrl+Space ndive, ha omyatyrõ ñepyrũjey jejavy, console ventana, señal okañýva ha proceso noñemyatyrõiva.

## Mba'eporã

- Ctrl+Espacio-pe ñembopyahu ha'e peteĩ ñeha'ã moambueha añetéva + tecla ojoajúva; pe tecla ñembopyru ndojokói, ha Espacio simple noñemoambuéi
- Oñemoheñóiva código-pe, audio ñepyrû/mba'e'ÿ (ndaha'éiva tekotevêva); noñembojoajúi silencia de puntuación añónte
- Motenondeha ojeiporavóva oñemoambue SenseVoice-pe (ipya'e ha hekoitépe CPU, puntuación oñemohendava); modelo ha protocolo noñemboykéi
- Supervisor ojesareko 4 s: proceso árbol salud, BrokenPipe, puerto 6016, conexión estado ha omoñepyrũjey pe parte defectuosa
- Mitãnguéra oñepyrûva CREATE_NO_WINDOW (ndaipóri okê consola hũ); ñemohenda VBS ñepyrũ ha jeike automático ojeporavóva

## Oñepyrũ pya'e

Oñemoñe'ê: emboguejy [mba'e'apopy henyhêva modelo, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), embojuehe sistema-gui ha ejecutá `启动语音输入.bat`.
Ejapo **Ctrl+Space** opaite campo ñemboguatápe emoñepyrũ hag̃ua jehaipy, upéi ejapojey eikévo ñe'ẽ.
Ñembopyahu manual: omosẽ oficial v2.6 client.zip / server.zip ha modelo SenseVoice, omboguata `git apply patch.diff` raíz-pe (térã copia `overlay/`), upéi copia `scripts/` raíz instalación-pe.
Tape modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows ndive cliente/servidor v2.6 oficial ha SenseVoice-Small-ONNX modelo (~414 MB, oñemboguejy umi versión tenondegua guive, noñemboheraguapýi ko'ápe).

## Ñemohenda:

- Modelo ha ejecutable noĩri ko repo-pe — parche ha script fuente rehegua añoite (mbovymi docena KB).
- Umi mejora yvate gotyo omohendáva ohasapáma umi cambio de superposición ha oikotevẽ ojejokojey; Ctrl+Espacio oñemoĩ reserva, oñemohenda jey `config_client.py`-pe (techapyrã F9, Alt+Q).

## Licencia & Créditos rehegua

Yvate gotyo HaugetZhao/CapsWriter-Offline ha'e MIT; umi parche ha script ko’ápe ha’e avei MIT — ehecha README.md.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

