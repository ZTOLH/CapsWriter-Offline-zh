[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space to switch)

Te taunga puna kiritaki me nga tuhinga whakahaere / whakaoho aunoa o te Matapihi mo HaujetZhao/CapsWriter-Offline v2.6. Ka whakakapi i te pupuri-CapsLock-to-talk ma te Ctrl + Space, ka whakatika i nga hapa tiimata, matapihi papai, tohu ngaro me nga mahinga kaore i ora.

## Ngā āhuatanga

- Ctrl+Space press-to-toggle me te whakarerekētanga tūturu + te ōrite i te matua; e kore e whakakorea te pupuri i te kī, a kaore e pa ki te waahi noa
- Ko nga tohu tangi tiimata / mutu i hangaia i roto i te waehere (kaore he rawa e hiahiatia ana); kaore e whakauruhia te puku-tuhi noa iho
- Ko te miihini taunoa kua huri ki SenseVoice (te tere ake me te tika ake i runga i te CPU, te tohu whakauru); kaore he tauira me te raupapa
- Ka tirohia e te kaitirotiro i ia 4 s: te hauora o te rakau tukanga, BrokenPipe, tauranga 6016, te āhua o te hononga, me te tīmata anō i te wāhanga kua kore
- Ka whakarewahia e nga tamariki me te CREATE_NO_WINDOW (kaore he matapihi matapihi pango); VBS huna whakaoho me te kōwhiringa tīmata aunoa

## Te Tīmata Tere

Whakamātauria: tikiake i te [whakarewa katoa ki tauira, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), tango atu i waho o te puku pūnaha me te whakahaere `启动语音输入.bat`.
TÄ"pÄ"pÃ"pÄ'i **Ctrl+Space** i roto i tetahi āpure tāuru ki te tīmata tuhi, ka pēhi anō ki te whakauru i te kuputuhi.
Te patch ā-ringa: tango i te v2.6 client.zip / server.zip me te tauira SenseVoice, whakahaere `git apply patch.diff` i roto i te pakiaka (kopia ranei a `overlay/`), ka kopia `scripts/` ki te pakiaka tāuta.
Te ara tauira: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ngā whakaritenga

Windows ki te v2.6 tūmau / tūmau mana me te tauira SenseVoice-Small-ONNX (~ 414 MB, tikiake i runga ake putanga, kahore e whakaurua i konei).

## Ngā mōhiohio

- tauira me te taea whakahaere e kore i roto i tenei repo ⁇ anake puna patches me scripts (te torutoru o KB).
- Ka whakakahahia nga whakahou i mua ki runga ake i nga huringa o te taapiringa me te hiahia kia whakahoutia; kua tiakina a Ctrl+Wāhanga, ka whakariterite ano i roto i nga huarahi poto `config_client.py` (hei tauira F9, Alt+Q).

## Raihana & Ngā Kaupapa

Upstream HaujetZhao/CapsWriter-Offline ko MIT; patches me ngā tuhinga i konei ko hoki MIT ⁇ tirohia README.md.

---

Mō ētahi atu taipitopito, pikitia me te tuhinga katoa, tirohia te [TE Pānui Kīngari Whakapaipai](../../../README.md)

