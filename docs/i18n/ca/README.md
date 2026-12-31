[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Edició millorada en xinès fora de línia (canvi Ctrl+Espai)

Pedaç d'origen del client més scripts de supervisor/inici automàtic de Windows per a HaujetZhao/CapsWriter-Offline v2.6. Substitueix el bloqueig de majúscules per parlar amb un commutador Ctrl+Espai i corregeix errors de reinici, finestres de consola, senyals que falten i processos no recuperats.

## Característiques

- Ctrl+Espai premeu per canviar amb modificador real + coincidència de tecles; mantenir premuda la tecla no es cancel·la i l'espai normal no es veu afectat
- Indicis d'àudio d'inici/atura sintetitzats generats en codi (no calen recursos); No s'insereix el silenci només de puntuació
- El motor predeterminat s'ha canviat a SenseVoice (més ràpid i precís a la CPU, puntuació incorporada); models i protocol intacs
- El supervisor comprova cada 4 s: l'estat de l'arbre del procés, BrokenPipe, port 6016, estat de connexió i reinicia la part fallida
- Els nens s'han llançat amb CREATE_NO_WINDOW (no hi ha finestres de consola negres); arrencada oculta de VBS i arrencada automàtica d'arrencada opcional

## Un començament ràpid

Recomanat: descarregueu el [paquet complet amb model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extreu-lo fora de la unitat del sistema i executeu `启动语音输入.bat`.
Premeu **Ctrl+Espai** a qualsevol camp d'entrada per començar a gravar i, a continuació, torneu a prémer per inserir el text.
Pedaç manual: extreu el client.zip / server.zip oficial v2.6 i el model SenseVoice, executeu `git apply patch.diff` a l'arrel (o copieu `overlay/`) i després copieu `scripts/` a l'arrel d'instal·lació.
Camí del model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisits

Windows amb client/servidor oficial v2.6 més el model SenseVoice-Small-ONNX (~ 414 MB, descarregat des de versions amunt, no inclòs aquí).

## Notes

- Els models i els executables no es troben en aquest dipòsit, només els pedaços i els scripts d'origen (unes quantes desenes de KB).
- Les actualitzacions aigües amunt sobreescriuen els canvis de superposició i requereixen un nou pegat; Ctrl+Espai està reservat, torna a assignar-lo a les dreceres `config_client.py` (per exemple, F9, Alt+Q).

## Licència i crèdits

HaujetZhao/CapsWriter-Offline és MIT; Els pedaços i els scripts aquí també són MIT; vegeu README.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

