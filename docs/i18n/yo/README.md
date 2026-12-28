[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+ Space toggle) Àwọn ojúewé wọ̀nyí jápọ̀ mọ́ "Àdàkọ:Láti ṣe àtúnṣe"

Àtúnṣe ojúewé ìpilẹ̀ṣẹ̀ alágbàtọ́ pẹ̀lú àwọn àdàkọ Windows supervisor/autostart fún HaujetZhao/CapsWriter-Offline v2.6. Ó rọ́pò hold-CapsLock-to-talk pẹ̀lú Ctrl+Space, ó sì tún àwọn àṣìṣe ṣíṣíwájú padà ṣe, àwọn fèrèsé console, àwọn àmì tí kò sí àti àwọn ìgbésẹ̀ tí a kò rí gbà.

## Àwọn Àmì

- Ctrl+Space tẹ-to-toggle pẹlú àtúnṣe gidi+kókó tí ó bára mu; dídi kókó náà kò fagile, àti Plain Space kò ní ipa kankan
- Synthesized bẹrẹ / da audio itọkasi ti ipilẹṣẹ ni koodu (ko si ohun ini nilo); punctuation-nikan silent ti wa ni ko fi sii
- Ẹrọ aiyipada ti yipada si SenseVoice (iyara ati deede diẹ sii lori CPU, itọka ọrọ ti a ṣe sinu); awọn awoṣe ati ilana ti ko ni ipa
- Supervisor ṣayẹwo gbogbo 4 s: ilana igi ilera, BrokenPipe, ibudo 6016, asopọ ipinle, ki o si tun bẹrẹ awọn bajẹ apakan
- Àwọn ọmọdé tí wọ́n ti ṣí pẹ̀lú CREATE_NO_WINDOW (kò sí àwọn fèrèsé aláwọ̀ dúdú); ìfilọ́lẹ̀ VBS tí a fi pamọ́ àti ìfilọ̀ ọkọ̀ ayọ́kẹ́lẹ́ tí ó jẹ́ ààyò

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

A ṣe iṣeduro: gba [ìdìpọ kikun pẹlu awoṣe, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) silẹ, yọ jade lati inu drive eto ati ṣiṣe `启动语音输入.bat`.
Tẹ **Ctrl+Space** ni eyikeyi aaye titẹ lati bẹrẹ gbigbasilẹ, lẹhinna tẹ lẹẹkansi lati fi ọrọ sii.
Àtúnṣe ọwọ: yọ aṣàwákiri v2.6 client.zip / server.zip ati awoṣe SenseVoice, ṣiṣe `git apply patch.diff` ni gbongbo (tabi daakọ `overlay/`), lẹhinna daabobo `scripts/` si gbongbo fifi sori ẹrọ.
Ojú-ọ̀nà àwòṣe: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Àwọn Ohun Tí A Nílò

Windows pẹlu osise v2.6 onibara / olupin plus SenseVoice-Small-ONNX awoṣe (~ 414 MB, gba lati ayelujara lati awọn igbasilẹ ti o wa ni oke, ko ṣe pẹlu nibi).

## Àwọn àlàyé

- Awọn awoṣe ati awọn ti nṣiṣẹ ko wa ninu repo yii ⁇ nikan awọn abulẹ orisun ati awọn iwe afọwọkọ (diẹ ninu awọn mejila KB).
- Awọn igbesoke ti o wa ni oke ṣe atunṣe awọn ayipada overlay ati beere fun atunṣe; Ctrl + Space ti wa ni ipamọ, tun-ṣafihan rẹ ni awọn ọna abuja `config_client.py` (fun apẹẹrẹ F9, Alt + Q).

## Ètò àti Àǹfààní

Upstream HaujetZhao/CapsWriter-Offline jẹ MIT; awọn abulẹ ati awọn iwe afọwọkọ nibi tun jẹ MIT ⁇ wo README.md.

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)

