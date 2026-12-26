[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Paak fuula-roota kliiinta plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Jijjiirraa hold-CapsLock-to-talk Ctrl+Space toggle, fi jabaa bu'aa-bu'iinsaa, konsoolii daandiilee, cues hin qabnee fi hojiin hin deebine.

## Fakkii

- Ctrl+Ispaasii-ba'uu-caalu-kan akka waldhabduu fakkii fi kiilotiin;kiilotti qabachuun hin baasne,fi Ispaasiin garagaraa hin miidhu
- Fuula/dhabdee awdiinii itti fufuu fi daawwachuu kan kodii keessatti uumamu (ga'ee hin barbaachisu); sammuu-punctuation qofa akka hin siqne
- Enjii diiplaamaa jijjiire SenseVoice (rakkoo fi sirrii ta'ee CPU, punctuation inni keessa jiru); modeeloota fi protokola hin bu'u
- Supervisor fi'ee sadii tokkoon: haala xiqqaa hojii, BrokenPipe, portii 6016, qormaata konnekteeshinii, fi boodaa akka itti fufuu
- Haatiwwan lakkifame CREATE_NO_WINDOW (konsolli daawwii hin qabne); VBS'n eegale fi buutii jalqabaa

## Bituu Fuulaa

Fakkeenyaaf: daawwadhu [bundle guutuun modala, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ba'u gara alaa ka dirigiiwwan sistiimii fi `启动语音输入.bat` fudha.
Fuula **Ctrl+SpaceZTPBz akka fuulaa tokkotti galchuudhaaf, booda fuula itti fayyadama.
Fakkeenyaaf: v2.6 client.zip / server.zip fi SenseVoice moolaa, `git apply patch.diff` akka root (yommuu hin kopeerin `overlay/`) itti fufnee, booda `scripts/` akka install roottti kopeernu.
Jijjiirama Modelii: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Filannoo

Windows waliin v2.6 kliiinta/serwaraa plus SenseVoice-Small-ONNX (~414 MB, kan bu'uura irraan gadi fageenyaa, kana keessatti hin argamu).

## Xiqqaa

- Mo'ellaa fi hojiirra ooltoonni kunniin hin jiru - paatawwan fi skriiptaalee soorii qofa (dozens KB).
- Fuula-fi'eewwanii fi-barreeffama-kakuu-gaggeeffataa-tu-galmee-qabeessa-dha; Ctrl+Space ni dabalamaa, remap'e `config_client.py` shortcuts (eg F9, Alt+Q).

## Liiziinii fi Bu'aawwan

Haalli qabeessa HaujetZhao/CapsWriter-Offline kan MIT; paacha'ii fi skriptoonni kunniinis kan MIT - README.md arge.

---

Akkasumas, akka fuula duraatti, [README dhaan](../../../README.md)

