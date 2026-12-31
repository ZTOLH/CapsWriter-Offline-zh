[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chino Editorial (Ctrl+Espacio)

Jisk'a askichawi ukatx Windows supervisor/autostart scripts HaujetZhao/CapsWriter-Offline v2.6. Hold-CapsLock-to-talk ukan Ctrl+Space ukamp turkakipañatak askichata, ukatx jan walt'awinakas, consola ventanas, pist'awinakax chhaqtata ukat jan jikjatat procesos ukanakax askicht'atawa.

## Características

- Ctrl+Espacio ukamp ch'amanchaña, chiqpach askichaña + tecla wakichata; k'ipxatatasti janiw chhaqtaykiti, ukatx espacio ukax jan walt'ayatawa
- Qalltaña/t'aqaña sintesio k'uchirt'awinaka, código ukana utjayata (jan kuna yänaka wakisiri); janiw puntuación-ukjamakikix ch'amakt'ayatakiti
- Engine predeterminado SenseVoice ukaru turkataña (mayatxa jank'aki, ukatx juk'amp chiqap CPU ukankaña, puntuación integrada); modelos ukat protocolo ukax jan walt'ayatawa
- Supervisor ukax sapa 4s ukhaw uñakipi: proceso quqax jan walt'ayatawa, BrokenPipe, puerto 6016, conexión estado ukatx partitax jan walt 'ayataxa mayamp qalltawayi
- Wawanakax CREATE_NO_WINDOW (jan ch'iyar ventana ventananakamp jist'aratata); imantata VBS qalltaña ukatx auto-t'aqaña chhijllata

## Inicio Rápido

Ak uñt'ayama: [pachani paquete modelo, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip apaqaña, sistema drivit apsuña ukatx `启动语音输入.bat` apnaqaña.
Mayni mantawi chiqana **Ctrl+Space** ukampi qillqaña qalltañataki, ukatxa mayampi qillqañataki.
Pachatpach askichaña: v2.6 oficial client.zip / server.zip ukat SenseVoice modelo apsusiña, `git apply patch.diff` ukx ayrunakaruw apsuña (jan ukax `overlay/` copia), ukatx `scripts/` ukar ayrunakaru apaqaña.
Uka thakhix `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requerimientos

Windows oficial v2.6 cliente/servidor ukjamaraki SenseVoice-Small-ONNX modelo (~414 MB, descargado de versiones anteriores, janiw akanx utjkiti).

## Nota

- Aka wakichäwinx janiw modelo ukatx ejecutable ukanakanikiti ⁇ chiqpach askichawinaka ukatx scripts (kamas pä tunka KB) ukakiw utji.
- Upstream (qhipar sariri) askichawinakax overlay (sobrepuesto) mayjt'awinakaruw apkatani, ukatx mayamp askichayañawa wakisi; Ctrl+Space ukax reservadowa, `config_client.py` jisk'a thakhi taypinw wasitat uñstayaña (F9, Alt+Q).

## Licencia & Créditos

Upstream HaujetZhao/CapsWriter-Offline ukax MIT; patches ukat scripts ukanakax MIT ukjamarakikiwa ⁇ README.md uñxatt'ama.

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

