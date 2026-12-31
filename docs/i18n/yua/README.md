[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Parche fuente cliente yéetel scripts supervisor/autoinicio Windows utia'al HaujetZhao/CapsWriter-Offline v2.6 Reemplaza hold-CapsLock-to-talk tumen jump'éel Ctrl+Espacio, y soluciona fallos ti' reinicio, ventanas consola, señales ku faltan yéetel procesos no recuperados.

## Características

- Ctrl+Espacio utia'al u cambiar le configuración yéetel modificador real + coincidencia teclas; mantener pulsada le tecla ma' cancela, y Espacio simple no se ve afectado
- Le señales audio u inicio/detener sintetizadas generadas ti' código (no hay recursos necesarios); no se inserta el silencio solo de puntuación
- Le motor predeterminado cambia a SenseVoice (más rápido yéetel más preciso en CPU, puntuación incorporada); modelos y protocolo intactos
- Supervisor comprueba cada 4 s: salud árbol proceso, BrokenPipe, puerto 6016, estado conexión, yéetel reinicia la parte fallada
- Le hijos lanzados yéetel CREATE_NO_WINDOW (no windows black console); inicio oculto VBS yéetel arranque automático opcional

## Inicio rápido

Recomendado: descargar le [paquete completo yéetel modelo, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraer fuera de la unidad del sistema y ejecutar `启动语音输入.bat`.
Presione **Ctrl+SpaceZTPBz ti' jump'éel campo entrada utia'al u comenzar a grabar, ka presione de nuevo para insertar el texto.
Parche manual: extraer v2.6 oficial client.zip / server.zip yéetel le modelo SenseVoice, ejecutar `git apply patch.diff` ti' la raíz (o copiar `overlay/`), a continuación, copie `scripts/` u la raiz instalación.
Ruta u modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows yéetel cliente/servidor v2.6 oficial, bey xan le modelo SenseVoice-Small-ONNX (~414 MB, descargado ti' versiones anteriores, no'okik u incluido).

## Notas

- Modelos yéetel ejecutables no'okok ti' le repo — solo parches fuente y scripts (unos pocos docenas KB).
- Le actualizaciones u ka'anal nivel sobreescriben le cambios superpuestos yéetel requieren re-parcheo; Ctrl+Espacio ku reserva, mapeerilo'ob ti' atajos `config_client.py` (por ejemplo F9, Alt+Q).

## Licencia & Créditos

Le fuente ti' le código fuente HaujetZhao/CapsWriter-Offline jach MIT; parches yéetel scripts tu kaajil yaan u MIT — véase README.md.

---

Para u ma'alo'ob detalles, capturas pantalla yéetel documentación completa, consulte le [Chino simplificado completo README](../../../README.md)

