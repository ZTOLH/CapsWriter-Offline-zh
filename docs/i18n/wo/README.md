[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Jëfandikukat bu xët wi di ab soppi ak ay bindukaay yuy toppatoo/tàmbali Windows ngir HaujetZhao/CapsWriter-Offline v2.6. Dafa wuutu saytu-CapsLock-to-talk ci Ctrl+Space, te jubluwaat ay gàcce yuy tàmbalee, ay biiru console, ay way-tukki yuy ñàkk ak ay jëfekaay yu ñu mënul a jële.

## Xët yi ci wàll gi

- Ctrl+Space-to-toggle ak real modifier+key matching; tëj bi du tas, te Plain Space amul benn solo
- Ay xëtu baat yu ñu sos ci ndoxi (noonee soxla); du am ay wax yu ñu def ci lu dul ay màndarga
- Motoroo bu ñu def ba noppi soppi na ci SenseVoice (lu gën a gaaw te gën a wóor ci CPU, ak ponkuteer bu ñu dugal); ay modil ak ab protocol duñu ko laal
- Njiitu-jàmm gi di seet 4i xët ci 4i sek: njàppum garab gi, BrokenPipe, port 6016, wàllug jokkoo, ak tàmbaleewaat bi mucc
- Xale yi ñu tàmbalee ak CREATE_NO_WINDOW (bu amul fenn yu weex); tëj VBS bu ñuy tàmbalee te di ko tànn ci tàmbalee

## Jëfandikukat bu mucc

Jëfandikoo: dajale[mbind mu mat ak modil, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), génne ko ci biti drive bi te tàmbalee `启动语音输入.bat`.
Tànnal **Ctrl+Space** ci benn àll bu ñuy dugal ngir tàmbalee bind, ba noppi tegwaat ko ngir dugal téere bi.
Patch biñ defaree loxo: genneel v2.6 client.zip / serwër.zip ak xeetu SenseVoice, nga def `git apply patch.diff` ci root bi (wala nga kopie `overlay/`), ba noppi nga kopie `scripts/` ci root bi ngay samp.
Wàllub yoon: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Yëfandikukat yi

Windows ak v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, ñu ko dajale ci xëtu yu mujj yi, duñu ko boole fii).

## Xët yi ci wàll gi

- Modèle yi ak executable yi nekkul ci repo bii - ay patch ak script yu am solo (fukki-fukki KB yu néew).
- Jëfandikoo yi ñu gën a màgg di ko soppi ci ay soppi yuy topp te soxlaat re-patching; Ctrl+Space dañu koy tëral, jubal ko ci ab coppite `config_client.py` (ni mel ni F9, Alt+Q).

## Lisans ak cox-cox

HaujetZhao/CapsWriter-Offline mooy MIT; patch yi ak skript yi fi nekk itam MIT lañu - xoolal README.md.

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

