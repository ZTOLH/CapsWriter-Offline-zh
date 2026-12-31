[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Espazo alternativo)

Parche de código fonte do cliente máis guións de supervisión/inicio automático de Windows para HaujetZhao/CapsWriter-Offline v2.6. Substitúe o hold-CapsLock-to-talk cun botón Ctrl+Space, e soluciona fallos de reinicio, ventás da consola, pistas perdidas e procesos non recuperados.

## Características

- Preme Ctrl+Espazo para cambiar con combinación de teclas modificadoras reais; mantendo a tecla non se cancela, e o espazo sinxelo non se ve afectado
- Indicadores de audio de inicio/parada sintetizados xerados en código (non se precisan activos); non se insire silencio só para puntuación
- O motor predeterminado cambiou a SenseVoice (máis rápido e máis preciso na CPU, puntuación incorporada); modelos e protocolo intactos
- Supervisor verifica cada 4 s: proceso de árbore de saúde, BrokenPipe, porta 6016, estado de conexión, e reinicia a parte fallou
- Crianzas iniciadas con CREATE_NO_WINDOW (sen fiestras de consola negras); inicio VBS oculto e arranque automático opcional

## Comezo rápido

Recoméndase: descargar o [paquete completo co modelo, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraer fóra da unidade de sistema e executar `启动语音输入.bat`.
Preme **Ctrl+Space** en calquera campo de entrada para comezar a gravar, e despois preme de novo para inserir o texto.
Parche manual: extraer a versión oficial v2.6 client.zip / server.zip e o modelo SenseVoice, executar `git apply patch.diff` na raíz (ou copiar `overlay/`), despois copiar ZPT2Z á raíz de instalación.
Camiño do modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows con versión oficial v2.6 de cliente/servidor máis o modelo SenseVoice-Small-ONNX (~414 MB, descargado das versións anteriores, non incluído aquí).

## Notas

- Os modelos e executables non están neste repositorio ⁇ só os parches e scripts de orixe (algunhas ducias de KB).
- As actualizacións de subministración sobrescriben os cambios de superposición e requiren un novo parcheamento; Ctrl+Espazo está reservado, remapealo en atacos `config_client.py` (por exemplo F9, Alt+Q).

## Licencias e créditos

Upstream HaujetZhao/CapsWriter-Offline é MIT; os parches e scripts aquí tamén son MIT ⁇ véxase README.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

