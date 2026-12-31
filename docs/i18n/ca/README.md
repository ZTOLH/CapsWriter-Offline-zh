[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Espaci alternatiu)

Parcel·la de codi font del client més guions d'inici automàtic/supervisor de Windows per a HaujetZhao/CapsWriter-Offline v2.6. Substitueix hold-CapsLock-to-talk amb una alternància Ctrl+Space, i corrige fallades de reinicialització, finestres de consola, indicis desapareguts i processos no recuperats.

## Característiques

- Ctrl+Espaci-prem per intercanviar amb la combinació de modificador i tecla real; mantenir la tecla no es cancel·la, i l'Espaci senzill no es veu afectat
- Indicadors d'àudio d'inici / parada sintetitzats generats en codi (no es necessiten actius); no s'insereix silenci només de puntuació
- El motor per defecte es canvia a SenseVoice (més ràpid i més precís en la CPU, puntuació incorporada); els models i el protocol no són tocats
- El supervisor comprova cada 4 s: l'arbre del procés de salut, BrokenPipe, port 6016, estat de connexió, i reinicia la part fallida
- Els nens s'inicien amb CREATE_NO_WINDOW (sense finestres de consola negra); inici VBS amagat i arrancament automàtic d'inici opcional

## Un començament ràpid

Recomanat: descarregar el [paquet complet amb model, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extreure fora de la unitat del sistema i executar `启动语音输入.bat`.
Premeu **Ctrl+Space** en qualsevol camp d'entrada per començar a gravar, i després premeu de nou per inserir el text.
Parche manual: extraure oficial v2.6 client.zip / server.zip i el model SenseVoice, executar `git apply patch.diff` a la arrel (o copiar `overlay/`), després copiar ZPT2Z a l'arrel d'instal·lació.
Camí del model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisits

Windows amb client/servidor oficial v2.6 més el model SenseVoice-Small-ONNX (~414 MB, descarregat de versions upstream, no inclosos aquí).

## Notes

- Els models i executables no estan en aquest repositori ⁇ només els parcs de font i scripts (algunes dotzenes de KB).
- Les actualitzacions a la part superior sobrescriuen els canvis de superposició i requereixen re-patching; Ctrl+Espai està reservat, remap el en atacs `config_client.py` (per exemple F9, Alt+Q).

## Licència i crèdits

Upstream HaujetZhao/CapsWriter-Offline és MIT; els parcs i scripts aquí també són MIT ⁇ veure README.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

