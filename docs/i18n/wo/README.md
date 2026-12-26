[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Xët wu jëm ci client yi, ànd ak Windows superviseur/autostart script yi ci HaujetZhao/CapsWriter-Offline v2.6.

## Xët yi ci wàll gi

- Ctrl+Spaces press-to-toggle ak modifier réel + key matching; teg ci kilifa bi du di làq, te bare Space amul a dëppoo
- Xët yi ci wàll gi:
- Motoroo gu nekk ci wàll gi ñu koy jëfandikoo ci SenseVoice (séex ak gën a dëgër ci CPU, di jëllu ci xët yi); modèles ak protokolon bi amul
- Jëfandikukat bi seet na 4 s: jëmm-géej gi, BrokenPipe, port 6016, taxawal, te di jële parti bu ñàkk
- Doom yi ñu tàmbalee ak CREATE_NO_WINDOW (duñu am xët yuy jug); VBS bu ñuy tëj te ab mbind bi ñu koy dénk

## Jëfandikukat bu mucc

Wàll: jël [bànnaayu mbëj ak modél, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), jël ci njaboot njàngam bi te jëfe `启动语音输入.bat`.
Sopp **Ctrl+Space** ci benn àll bu ñu bind ngir tàmbalee jël, ba noppi soppwaat ngir dugal téks bi.
Xët yi ci wàll gi: jël v2.6 client.zip / server.zip ak modèle SenseVoice, jëfe `git apply patch.diff` ci root (wala coppite `overlay/`), ba noppi coppite ZTF2Z ci root install.
Wàllub yoon: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Yëfandikukat yi

Windows ak client / serveur v2.6 yu am solo, ànd ak modèle SenseVoice-Small-ONNX (~ 414 MB, ñu wàcc ci version yi, du ko boole ci wii wàll).

## Xët yi ci wàll gi

- Modèle yi ak ay jëfandikoo yu ñu koy def du ci repo bii ⁇ rekk la fiir yi ak script yi (ñii bare KB).
- Jëfandikukat yi ci kanam di jël làkkuy wàll yu ñu soppi te war a fexe; Ctrl+Spaces dafa séentu, di ko fexe ci xët yi `config_client.py` (misal F9, Alt+Q).

## Lisans ak cox-cox

Ci kaw HaujetZhao/CapsWriter-Offline mooy MIT; patches ak script yi ci wii wàll itam MIT ⁇ gis README.md.

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

