[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chino, edición mejorada (Ctrl+Espacio toggle)

Patch cliente fuente ukat Windows supervisor/autostart scripts HaujetZhao/CapsWriter-Offline v2.6. Ollantay keep-CapsLock-to-talk Ctrl+Espacio toggle, ukata, reiniciar fallos, consola ventanas, faltan cues ukat procesos inactivados.

## Características

- Ctrl+Espacio ukatx t'aqhesiña-t'aqasita, uka tecla ukata taqi ch'amachatäta; takpach teclata sarjjañwa janiw anullikiti, ni Espacio simplerjam
- Audio cues sintéticos de inicio/parada generados en código (no se necesitan recursos); no se inserta silencio solo puntuación
- Motor predeterminado SenseVoice-r ch'amachäwix utjawayi (chuyllu, mä CPU-n jan walt'äwiw utji, puntuación incorporada); modelos ukat protocolo janiw mistkiti
- Supervisor jikxatawa 4 s-sa: arbol de proceso salud, BrokenPipe, port 6016, conexión estado, ukatx reinicia la parte fallida
- Yatiyañataki CREATE_NO_WINDOW (jan kunawsa negro console windows); VBS inicio oculta, ukat autoinicio opcional

## Inicio Rápido

Asesoramiento: t'aqa [bundle completo con modelo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extirpa ukampix sistema drive-nx ukat ch'amacha `启动语音输入.bat`.
Q'ochak **Ctrl+EspacioQ'ochaqa campo de entrada-nx mä grabadoranx, ukat q'ochapta mayt'asiwimp.
Patch manual: extirpación oficial v2.6 client.zip / server.zip ukat SenseVoice modelo, ejecutar `git apply patch.diff` en el root (o copiar `overlay/`), ukampirus copia `scripts/` para la instalación del root.
Path del modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requerimientos

Windows v2.6 oficial cliente/servidor ukat SenseVoice-Small-ONNX modelo (~414 MB, descargue desde versiones anteriores, no incluido aquí).

## Nota

- Modelos ukat executables janiwa utjiti uka repo-n — fuente patch'anakwa, script'ak (naka docenas KB).
- Aka uruxa, mantasiñ utapanx mä parche luratarakiwa; Ctrl+Espacio jach'a uñt'atawa, uka parche-parche `config_client.py` atajas (e.g. F9, Alt+Q)-njama aptatawayi.

## Licencia & Créditos

Uñt'äwix HaujetZhao/CapsWriter-Offline ukax MIT; parches ukat scripts ukanakaw ukhamawa — qhana README.md.

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

