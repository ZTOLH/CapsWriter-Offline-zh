[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Awọn ìyípadà àyè)

Olùpèsè ìsọfúnni olówó àti Windows supervisor/autostart scripts fún HaujetZhao/CapsWriter-Offline v2.6. O rọpo idaduro-CapsLock-to-talk pẹlu Ctrl+Space toggle, o si ṣatunṣe awọn aṣiṣe tun bẹrẹ, windows console, awọn itọkasi ti ko ni lati wa ati awọn ilana ti a ko gba pada.

## Àwọn Àmì

- Ctrl+Aye tẹ-si-toggle pẹlu gidi modifier+ bọtini ibamu; titẹ bọtini ko si fagile, ati ti o rọrun Aaye ko ni ipa
- Àwọn ìsọfúnni tó ń mú kí wọ́n bẹ̀rẹ̀ sí í kọ́/ṣe ìparí, tí a ti dá sílẹ̀ nínú kọ̀ọ̀tì (kò nílò àwọn ohun èlò); kì í ṣe pé ó máa ń fi àlàfo lásán sínú ọ̀rọ̀ náà
- Ẹrọ asiko ti yipada si SenseVoice (iyara ati deede diẹ sii lori CPU, ipinya-ipin); awọn awoṣe ati ilana ko ni ipa
- Olùdarí ń ṣàyẹ̀wò gbogbo ìṣẹ́jú mẹ́rin: ìlera igi ìṣẹ̀lẹ̀, BrokenPipe, port 6016, ipò asopọ, ó sì tún apá tí kò bá ṣiṣẹ́ ṣe
- Awọn ọmọde ti a ṣe ifilọlẹ pẹlu CREATE_NO_WINDOW (ko si awọn window iboju dudu); VBS ṣiṣiṣẹwọle ti o farapamọ ati aṣayan boot autostart

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

A ṣe iṣeduro: gba [ìpínlẹ̀ kikun pẹlu awoṣe, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), yọ kuro ninu ẹrọ iṣakoso ati ṣiṣe `启动语音输入.bat`.
tẹ **Ctrl+Space** nínú pápá ìfilọ èyíkéyìí láti bẹ̀rẹ̀ sí í kọ́, lẹ́yìn náà tẹ̀ lé e mọ́ láti fi ọrọ sínú.
Aṣayan ọwọ: yọ aṣoju v2.6 client.zip / server.zip ati awoṣe SenseVoice, ṣiṣe `git apply patch.diff` ni gbongbo (tabi daakọ `overlay/`), lẹhinna daakọ ZTF2Z si gbongbo fifi sori ẹrọ.
Àpẹẹrẹ ọ̀nà: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Àwọn Ohun Tí A Nílò

Windows pẹlu aṣoju v2.6 alabara / olupin plus SenseVoice-Small-ONNX awoṣe (~ 414 MB, ti a ṣe igbasilẹ lati awọn ẹya iṣaaju, ko wa ninu nibi).

## Àwọn àlàyé

- Awọn awoṣe ati awọn ohun elo ti o ṣe agbekalẹ ko wa ninu repo yii ⁇ nikan awọn patches orisun ati awọn iwe afọwọkọ (a diẹ ninu awọn mejila KB).
- Àwọn ìmúṣẹ̀ tuntun ti àtúnṣe ń túbọ̀ ṣàkọsílẹ̀ àwọn ìyípadà tó wáyé nínú ẹ̀rọ yípo, ó sì ní láti tún ṣe àtúnṣe sí; a ṣètò Ctrl+Ayè, kó o tún ṣe àdàkọ rẹ̀ sínú ọ̀nà àbáyọ `config_client.py` (bí àpẹẹrẹ F9, Alt+Q).

## Ètò àti Àǹfààní

Upstream HaujetZhao/CapsWriter-Offline jẹ MIT; awọn patches ati awọn iwe afọwọkọ nibi tun jẹ MIT ⁇ wo README.md.

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)

