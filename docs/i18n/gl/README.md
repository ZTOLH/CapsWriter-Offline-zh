[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edición China Mejorada (Ctrl+Espacio de cambio)

Patch de fonte do cliente máis guións de inicio automático/supervisor de Windows para HaujetZhao/CapsWriter-Offline v2.6. Substitúe o control de espera de CapsLock-to-talk cunha interrupción Ctrl+Space e corre fallos de reinicio, ventanas da consola, señales perdidas e procesos non recuperados.

## Características

- Ctrl+Space press-to-toggle con modifier real+key match; mantendo a tecla non se cancela, e o espazo sinxelo non é afectado
- Indicacións de audio sintéticas de inicio/preso xeradas en código (non se necesitan activos); non se inseren silencios con puntuación só
- Motor predeterminado cambiado a SenseVoice (más rápido e preciso na CPU, puntuación incorporada); modelos e protocolo intactos
- O supervisor verifica cada 4 segundos: estado do árbol de proceso, BrokenPipe, porto 6016, estado da conexión e reinicia a parte fallida
- Niños lanzados con CREATE_NO_WINDOW (sin ventanas de consola negra); VBS oculto inicialización e arranque automático opcional

## Comezo rápido

Recoméndase descargar o [paquete completo con modelo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraer fóra da unidade do sistema e executar `启动语音输入.bat`.
Presiona **Ctrl+Space** en calquera campo de entrada para comezar a gravar, e despois premese novamente para inserir o texto.
Patch manual: extrae o cliente oficial v2.6.zip / server.zip e o modelo SenseVoice, execute `git apply patch.diff` na raíz (ou copie `overlay/`), despois copia `scripts/` á raíz de instalación.
Modelo de ruta: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows con cliente/servidor oficial v2.6 máis modelo SenseVoice-Small-ONNX (~414 MB, descargado de versións anteriores, non incluído aquí).

## Notas

- Modelos e executables non están neste repo ⁇ só patches de fonte e scripts (algunhas docenas KB).
- As actualizacións anteriores sobrescriben cambios de superposición e requiren un re-parcheamento; Ctrl+Space está reservado, remapáelo en atalhos `config_client.py` (por exemplo, F9, Alt+Q).

## Licencias e créditos

HaujetZhao/CapsWriter-Offline é MIT; os parches e scripts aquí tamén son MIT ⁇ ver README.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

