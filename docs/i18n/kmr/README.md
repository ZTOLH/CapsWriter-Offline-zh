[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Çînî Versiyonê berfirehtir (Ctrl+Space toggle)

Parçeyê çavkaniya mişterî û şîroveyên Windows supervisor / autostart ji bo HaujetZhao/CapsWriter-Offline v2.6.

## Taybetî

- Ctrl+Space-to-toggle bi modifier real + key lihevhatina; girtina key betal nake, û Space plain ne tê bandor kirin
- Sîncez start / stop audio signalên di kodê de çêkirin (bi hêza pêwîst e; bêdengî bi tenê punctuation têne avakirin
- Motor default veguhastina ji bo SenseVoice (bi leztir û bi zûtir li ser CPU, di nav-pêkçûnê de); modêl û protokol bêdeng
- Supervisor her 4 s kontrol dike: rewşa darê pêvajoyê, BrokenPipe, port 6016, girêdana state, û restarts beşê têkçûn
- Zarokên bi CREATE_NO_WINDOW (bi pencereyên konsolê reş); destnîşankirina veşartî ya VBS û destnîşankirina otomatîk a boot

## Destpêkirina Zû

Tê pêşniyarkirin: [paketa temam bi model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), derxistina ji drive sîstema û `启动语音输入.bat` run.
**Ctrl + Space** li her qadê input ji bo dest bi tomar, paşê dîsa zextê lê bigirin.
Patch manual: extract v2.6 fermî client.zip / server.zip û modela SenseVoice, run `git apply patch.diff` di root (an copy `overlay/`), paşê kopiya `scripts/` ji root saz bike.
Rêya model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Pêdiviyên

Windows bi v2.6 client / server fermî û model SenseVoice-Small-ONNX (~ 414 MB, ji bernameyên jorîn daxistin, li vir nehatine kirin).

## Notên

- Models û executables ne di vê repo ⁇ tenê source patches û script ( çend bi dehan KB) in.
- Upstream nûjenên overwrite guhertinên overlay û pêwîstî bi re-patching; Ctrl + Space hatiye rêzkirin, ew di shortcuts `config_client.py` (wek nimûne F9, Alt + Q) de remap.

## License & Credits

Upstream HaujetZhao/CapsWriter-Offline MIT e; patches û script li vir jî MIT in ⁇ README.md bibînin.

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

