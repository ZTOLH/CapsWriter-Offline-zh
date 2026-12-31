[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch source Client plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Li şûna hold-CapsLock-to-talk bi Ctrl+Space toggle, û têkçûnên jinûve destpêkirin, pencereyên konsolê, nîşanên winda û pêvajoyên nehatine vegerandin.

## Taybetî

- Ctrl + Space-Press-to-toggle with real modifier+key matching; girtina key nayê betal kirin, û space plain bê bandor e
- Destpêk / rawestandinên dengî yên ku di kodê de hatine çêkirin (ne hewce ne ku pêdivî ye); bêdengiyê tenê-bi tenê nayê danîn
- Motora pêşniyarkirî veguherî SenseVoice (bi leztir û rastir li ser CPU, bi navxweyî ya xwerû); modelan û protokolê bê bandor
- Supervisor kontrol her 4 s: process tree health, BrokenPipe, port 6016, rewşa girêdana, û ji nû ve dest bi beşa têkçûyî
- Zarokên bi CREATE_NO_WINDOW (bi pencereyên konsolê reş ne); destpêkirina VBS veşartî û destpêkirina otomatîk a boot optional

## Destpêkirina Zû

Pêşniyar: download the [full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), derxînin ji derveyî drive sîstema û run `启动语音输入.bat`.
Press **Ctrl+Space** di her warê input ji bo destpêkirina tomarkirinê, paşê dîsa bişkoka to insert text.
Patch manual: derxînin fermî v2.6 client.zip / server.zip û modela SenseVoice, `git apply patch.diff` di root de birêve bibin (an kopiyaya `overlay/`), paşê `scripts/` li root saz bikin.
Rêya modelê: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Pêdiviyên

Windows bi fermî v2.6 muwekîl / server plus modela SenseVoice-Small-ONNX (~ 414 MB, ji weşanên upstream daxistin, li vir ne).

## Notên

- Model û executables ne di vê repo ⁇ tenê source patches û script (yek çend dehan KB) in.
- Upstream upgrades overwrite guhertinên overlay û pêwîstî bi re-patching; Ctrl + Space hatiye terxan kirin, ew li shortcuts `config_client.py` remap (wek F9, Alt + Q).

## License & Credits

Upstream HaujetZhao / CapsWriter-Offline MIT e; patch û nivîsên li vir jî MIT in ⁇ bibînin README.md.

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

