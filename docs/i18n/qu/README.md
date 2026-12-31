[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline China Qhichwa Rimanakuy (Ctrl+Space)

HaujetZhao/CapsWriter-Offline v2.6paq, Windows supervisor/autostart scripts nisqawan, CLIENT source patch. Ruraqpa contralinta hap'iy-CapsLock-to-talk nisqamanta Ctrl+Space nisqapi, kaytaq allinchanqa mana allinta qallarinankupaq, consola ventanas, faltasqa señalkuna, mana kutichisqa procesokuna ima.

## Imaynatan

- Ctrl+Space push-to-toggle with real modifier+key matching; key mana kanselachu, plain Spacepis mana chinkakunchu
- Synthesized start/stop audio cues generated in code (no assets needed); punctuation-only silence is not inserted.
- Sensor voiceman chayachin (mayta usqhay, aswan chanin CPUpi, puntuación wakichisqa); modelowan protocolo mana tupaykunchu
- Supervisor qhawachin sapa 4 s: proceso sach'a allin, BrokenPipe, puerto 6016, conexión estado, y reinicia la parte fallida
- Wawa-churinqa CREATE_NO_WINDOW (mana ch'iyar consola ventanaswan); pakasqa VBS qallariy, mana wakllichisqa auto- qallariy

## Imaynatataq qallariy

Rikuchkay: [pakilla pakilla, modelo 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip)), lluqsin sistema discmantawan `启动语音输入.bat` run.
Kaypi **Ctrl+Space** nisqa pulgunta churay, kaymanta qillqasqa textokunata churanapaq.
Manual patch: extract official v2.6 client.zip / server.zip and the SenseVoice model, run `git apply patch.diff` in the root (or copy `overlay/`), then copy `scripts/` to the install root. Kaymantaqa, kay pachataqa, chaymanmi apaykachakunchik, chaymantapas, kay pachamanmi chayanchik.
Modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Imaynanchus

Windows nisqawan oficial v2.6 client/server plus SenseVoice-Small-ONNX modelo (~414 MB, upstream llanqakunamanta urayk'usqa, mana kaypichu).

## Qelqasqa

- Modelo, ejecutable nisqa imaqa mana kay repo nisqapichu kachkan ⁇ chanin patchkuna, scriptkunallataq (aswan chunka kilobytes).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Licenciakuna & Creditos

Upstream HaujetZhao/CapsWriter-Offline nisqaqa MIT nisqam; kaypi kaq patchkuna, scriptkunapas MIT nisqam ⁇ qhaway README.md.

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

