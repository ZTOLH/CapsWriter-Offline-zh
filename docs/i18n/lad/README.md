[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edision China (Ctrl+Espasio para Grabar)

Parche de kodigo fuente + scripts de daemon/auto-inisio para Windows sobre HaujetZhao/CapsWriter-Offline v2.6. Kambia «mantener CapsLock» por «un klik de Ctrl+Espasio empieza, otro termina» i resolve fallos tras reinisio, ventana negra, sin sonido i prosesos korruptos.

## Karakteristikas

- Ctrl+Espasio alterna grabasion kon coincidensia real de modifier+tecla; mantener no kanceli; sin Ctrl el espasio funciona normal
- Sonidos de inisio/fin jenerados por kodigo, sin archivos de audio; sin sonido no agrega puntuasion
- Motor por defecto SenseVoice (mas rapido i presiso en CPU, kon puntuasion); sin kambiar modelos ni protokolos
- Daemon verifika cada 4 s el arbol de prosesos, BrokenPipe, puerto 6016 i konecsiones, i reinisia lo ke faya
- Subprosesos kon CREATE_NO_WINDOW, sin konsola negra; inisio okulto kon vbs + auto-inisio opsional

## Empieso Rapido

Descargar el [paquete kompleto kon modelos (553 MB)](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), deskomprimir fuera del disco del sistema i açer doble klik en `启动语音输入.bat`.
En qualquer kampus de texto presionar **Ctrl+Espasio** para hablar i otra vez para insertar.
Parcheo manual: descargar client.zip / server.zip v2.6 i modelo SenseVoice, poner `patch.diff` en la raiz i ezekutar `git apply patch.diff` (o kopiar `overlay/`), despues kopiar `scripts/` a la raiz.
Ruta del modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Rekizitos

Windows; kliente i servidor ofisial v2.6 + modelo SenseVoice-Small-ONNX (~414 MB, del release upstream, no en este repo).

## Notas

- Modelos i exe no estan aqui, solo parches i scripts (algunas decenas de KB).
- Actualizar el kliente upstream sobreescribe overlay; vuelve a parchear; si Ctrl+Espasio esta okupado kambialo en shortcuts de config_client.py (F9, Alt+Q...).

## Lisensia i Rekonosimiento

Upstream HaujetZhao/CapsWriter-Offline es MIT; parches i scripts tambien MIT, ver README.md.

---

Para mas detalyos, imajes i dokumentasion kompleta, mirar el [README Kompleto en Chino Simplifikado](../../../README.md)

