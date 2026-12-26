[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch fuente cliente plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Oñemoambue hold-CapsLock-to-talk peteĩ Ctrl+Space toguerahauka, ha omyatyrõ ñembyahýi, consola okẽ, señal okañy ha proceso ndojehupytýiva.

## Mba'eporã

- Ctrl+Space-pe ñembyaty ha'e modiflador añeteguáva+tako ojoajúva; toñemomýi tako ndopytái, ha espacio ndaje ojehu
- Oñemohendava'erã ñepyrũ/ñemoha'ãnga ñe'ẽpu'ãre, ojehupytýva código-pe (ndaipóri recurso oikotevẽva); noñembojoajúi pytu'u puntuación añónte
- Motór de defecto oñemoambue SenseVoice-pe (CPU pya'e ha hekopetevéva, puntuación integrada); modelo ha protocolo ndojehecháiva
- Supervisor oheka cada 4 s: árbol de proceso salud, BrokenPipe, puerto 6016, conexión estado, ha reinicia la parte fallida
- Mitã oñepyrûva CREATE_NO_WINDOW (ndaipóri ventana consola negra); VBS ñemomýi oñembotove ha opcional bot auto-boot

## Oñepyrũ pya'e

Oñemoñe'ê: emoinge [pañuelo completo modelo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), emoherakuã sistema disque ha ejecuta `启动语音输入.bat`.
Epyta **Ctrl+Space** oimeraẽ campo de entrada-pe eñepyrũ hag̃ua grabación, upéi emopy'ãjey eipuru hag̃ua texto.
Ñemohenda: emog̃uahẽ v2.6 client.zip / server.zip ha modelo SenseVoice, ejecuta `git apply patch.diff` raíz-pe (térã copia `overlay/`), upéi copia `scripts/` raíz instalar-pe.
Módelo ruta: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows ndive v2.6 client/server oficial plus SenseVoice-Small-ONNX modelo (~414 MB, ojehupytýva upstream versión guive, ndojeikei ko'ápe).

## Ñemohenda:

- Modelo ha ejecutables ndaha'éi ko repo ⁇ fuente parches ha script-kuéra añónte (michĩ mbyja'i KB).
- Upstream ñemyatyrõ ombojere'ỹ hag̃ua umi ñemoambue overlay-pe ha oikotevẽta re-patching; Ctrl+Space ojejerereko, remapizáke `config_client.py` rapykuéri (por ejemplo, F9, Alt+Q).

## Licencia & Créditos rehegua

Upstream HaujetZhao/CapsWriter-Offline ha'e MIT; parches ha script ko'ápe oĩ avei MIT ⁇ ehecha README.md.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

