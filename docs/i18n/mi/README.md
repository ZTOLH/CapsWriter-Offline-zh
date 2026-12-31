[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Whakareihia te Putanga (Ctrl+Tuhinga ka huri)

Ka whakakapia e ia te tohu-CapsLock-to-talk me te Ctrl+Space, ka whakatika i nga hapa whakaoho ano, matapihi papatohu, nga tohu ngaro me nga mahinga kaore i whakahokia mai.

## Ngā āhuatanga

- Ctrl + Space press-to-toggle with real modifier+key matching; e kore e whakakore i te mau o te kī, a kahore he pānga ki te wāhi noa
- Ka tīmata / mutu tohu ororongo synthesized whakaputaina i roto i te waehere (kaore he rawa e hiahiatia ana); e kore te tāpiri i te puku-mutu anake
- Ko te miihini taunoa ka huri ki SenseVoice (tere ake, tika ake i runga i te CPU, tohu-aukati); kaore ano kia pa nga tauira me te kawa
- Aroturuki tirotiro ia 4 s: tukanga rākau hauora, BrokenPipe, tauranga 6016, tūnga hononga, ka tīmata anō te wahi i taka
- Kua whakarewahia nga tamariki ki CREATE_NO_WINDOW (kaore he matapihi konupora pango); te tiimata VBS huna me te tiimata o te whakaoho aunoa

## Te Tīmata Tere

Ka tūtohutia: tikiake i te [kōeke katoa ki te tauira, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), tango i waho o te puku pūnaha me te rere `启动语音输入.bat`.
Pāwhiritia **Ctrl+Space** i roto i tetahi mara tāuru ki te tīmata tuhi, ka pēhi anō ki te kōkuhu i te kuputuhi.
Patch ā-ringa: tangohia te v2.6 client.zip / server.zip me te tauira SenseVoice, rere `git apply patch.diff` i roto i te pakiaka (ranei kape `overlay/`), ka kape `scripts/` ki te pakiaka whakauru.
Ara tauira: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ngā whakaritenga

Matapihi me te kaihoko / kaituku v2.6 mana me te tauira SenseVoice-Small-ONNX (~ 414 MB, i tangohia mai i nga putanga o runga, kaore i whakauruhia ki konei).

## Ngā mōhiohio

- Kāore ngā tauira me ngā kōnae whakahaere i roto i tēnei repo ⁇ anake nga patches pūtake me ngā tuhinga (he torutoru tekau KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Kei te rāhui Ctrl+Space, remap it in `config_client.py` shortcuts (eg F9, Alt+Q).

## Raihana & Ngā Kaupapa

Upstream HaujetZhao/CapsWriter-Offline ko MIT; he MIT ano nga papa me nga tuhinga i konei ⁇ tirohia README.md.

---

Mō ētahi atu taipitopito, pikitia me te tuhinga katoa, tirohia te [TE Pānui Kīngari Whakapaipai](../../../README.md)

