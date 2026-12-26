[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edició china reforçada (Ctrl+Espai de canvi)

Patch de font del client més guions de Windows supervisor/autostart per a HaujetZhao/CapsWriter-Offline v2.6. Substitueix el control de capsLock-to-talk amb un interruptor Ctrl+Space, i corre els errors de reiniciació, les finestres de consola, les senyals mancants i els processos no recuperats.

## Característiques

- Ctrl+Espai prement-a-toguel amb correcció de modificador real + clau; mantenir la llave no cancel·la, i l'espai simple no està afectat
- Sines d'audiu de començament/arrest sintetitzats generats en codi (no requereix recursos); no s'insereix silenci únicament per a puntuació
- El motor predeterminat es va canviar a SenseVoice (más ràpid i més precis en la CPU, puntuació incorporada); models i protocol intactes
- El supervisor comprova cada 4 s: l'arbre de procés, BrokenPipe, port 6016, l'estat de connexió i reinicia la part fallida
- Els nens van ser llançats amb CREATE_NO_WINDOW (sense finestres de consola negra); VBS en arranque amagat i arranque automàtic opcional d'iniciació

## Un començament ràpid

Recomandat: descarregar el [paquet complet amb model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extraure fora de la unitat del sistema i executar `启动语音输入.bat`.
Presi **Ctrl+Space** en qualsevol camp d'entrada per començar a gravar, després premeu de nou per inserir el text.
Patch manual: extraure l'extrame oficial v2.6 client.zip / server.zip i el model SenseVoice, executar `git apply patch.diff` en la raíz (o copiar `overlay/`), després copyar `scripts/` a la raíz d'instal·lació.
La ruta del model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisits

Windows amb client/servidor oficial v2.6 més model SenseVoice-Small-ONNX (~414 MB, descarregat des de les versions ascendents, no inclosos aquí).

## Notes

- Els models i els executables no estan en aquest repo ⁇ només patches de font i guions (algunes dotzenes de KB).
- Les actualitzacions ascendents sobreescripten canvis de superposició i requereixen re-patching; Ctrl+Space és reservat, remap en rabotes `config_client.py` (per exemple F9, Alt+Q).

## Licència i crèdits

Upstream HaujetZhao/CapsWriter-Offline és MIT; patches i guions aquí també són MIT ⁇ veure README.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

