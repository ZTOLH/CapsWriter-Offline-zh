[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch fonte kliente plus script supervisor/autostart Windows ba HaujetZhao/CapsWriter-Offline v2.6. Substitui hold-CapsLock-to-talk ho Ctrl+Space toggle, no rezolve falla reinisializasaun, konsola janela, falta de cues no prosesu la recuperadu.

## Karakterístika

- Ctrl+Espasu-presisa atu muda ho troka real modifikador+tetu; mantein tetuk la cancela, no Espasu simples la afeta
- Sinteza ona inísiu/estasaun audio cues jerasaun iha kódigu (la presiza ativu); pontuasaun-de'it silênsiu la inserta
- Motor predefinidu muda ba SenseVoice (liu-tan no liu-tan iha CPU, pontuasaun integradu); modelu no protocolo la to'ok
- Supervisora verifica kada 4 s: saúde árvore prosesu, BrokenPipe, portu 6016, estado konexaun no reinisia parte ne'ebé la konsege
- Filhu lansa ho CREATE_NO_WINDOW (la iha konsola nia janela ne'ebé boot); inicializasaun VBS oin-oin no autoinisializasaun boot opsionál

## Inísiu Rápidu

Recomendado: baixa o [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extrai fora da unidade sistema no executa `启动语音输入.bat`.
Preke **Ctrl+SpaceZTPBz iha fatin ida-idak atu hahú gravasaun, no depois preke fali hodi insere testu.
Patch manual: extrai v2.6 kliente.zip / server.zip no modelu SenseVoice, hala'o `git apply patch.diff` iha root (ka kopia ) `overlay/`, depois kopia `scripts/` ztp2z ba instalasaun root.
Modelo caminho: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requirements

Windows ho v2.6 kliente/servidór plus modelu SenseVoice-Small-ONNX (~414 MB, download husi versaun upstream, la'ós iha ne'e).

## Nota

- Modelos no executáveis la iha ne'e — de'it fonte patch no script (ida-idak ho kilómetru balun).
- Atualizasaun ba leten sei sobre-escrita alterasaun overlay no presiza re-patching; Ctrl+Espaiadu reservadu, remap iha atalho `config_client.py` (e.g. F9, Alt+Q).

## Lisensiamentu & Kreditu

Upstream HaujetZhao/CapsWriter-Offline mak MIT; patch no script iha ne'e mós MIT — haree README.md.

---

Para hetan de'it detalhes, screenshots no documentasaun kompletu, hare [Full Simplified Chinese README](../../../README.md)

