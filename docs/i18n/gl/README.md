[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Espazo alternar)

Parche de orixe do cliente máis scripts de supervisor/inicio automático de Windows para HaujetZhao/CapsWriter-Offline v2.6. Substitúe o bloqueo de maiúsculas para falar cunha tecla Ctrl+Espazo e soluciona os fallos de reinicio, as fiestras da consola, as pistas que faltan e os procesos non recuperados.

## Características

- Ctrl+Espazo premer para alternar con modificador real+tecla coincidente; Manter a tecla non se cancela e o espazo simple non se ve afectado
- Indicacións de audio de inicio/parada sintetizadas xeradas no código (non se necesitan recursos); non se insire o silencio só de puntuación
- O motor predeterminado cambiou a SenseVoice (máis rápido e preciso na CPU, puntuación incorporada); modelos e protocolo intactos
- O supervisor comproba cada 4 s: estado da árbore do proceso, BrokenPipe, porto 6016, estado de conexión e reinicia a parte fallida
- Os nenos lanzáronse con CREATE_NO_WINDOW (sen ventás de consola negras); inicio VBS oculto e inicio automático de arranque opcional

## Comezo rápido

Recomendado: descarga o [paquete completo co modelo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extrae fóra da unidade do sistema e executa `启动语音输入.bat`.
Preme **Ctrl+Espazo** en calquera campo de entrada para comezar a gravar e, a continuación, preme de novo para inserir o texto.
Parche manual: extrae client.zip / server.zip oficial v2.6 e o ​​modelo SenseVoice, executa `git apply patch.diff` na raíz (ou copia `overlay/`) e despois copia `scripts/` na raíz de instalación.
Camiño do modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisitos

Windows con cliente/servidor oficial v2.6 máis modelo SenseVoice-Small-ONNX (~414 MB, descargado das versións anteriores, non incluído aquí).

## Notas

- Os modelos e os executables non están neste repositorio: só parches e scripts de orixe (unhas poucas ducias de KB).
- As actualizacións ascendentes sobrescriben os cambios de superposición e requiren un novo parche; Ctrl+Espazo está reservado, reasignalo nos atallos de `config_client.py` (por exemplo, F9, Alt+Q).

## Licencias e créditos

Upstream HaujetZhao/CapsWriter-Offline é MIT; parches e scripts aquí tamén son MIT; consulte README.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

