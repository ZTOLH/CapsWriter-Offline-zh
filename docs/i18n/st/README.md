[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. E nka sebaka sa hold-CapsLock-to-talk ka Ctrl+Space toggle, 'me e lokisa ho hloleha ha ho qala bocha, lifensetere tsa console, matšoao a sieo le lits'ebetso tse sa fumanoeng.

## Likarolo

- Ctrl+Space press-to-toggle le modifier ea sebele+key matching; ho tšoara senotlolo ha ho hlakole, 'me sebaka se tloaelehileng ha se amehe
- Lits'oants'o tse hlahisoang ka khoutu tsa ho qala le ho emisa (ha ho na lisebelisoa tse hlokahalang); ha ho kenngoe lentsoe la khutso feela
- Enjene e sa feleng e fetohetse ho SenseVoice (e potlakileng le e nepahetseng ka CPU, e nang le li-punctuation); mefuta le protocol ha li na tšusumetso
- Tlhokomelo e hlahloba ka mor'a metsotsoana e meng le e meng e mene: boemo ba sefate sa ts'ebetso, BrokenPipe, boema-kepe 6016, boemo ba khokahano, 'me e qala karolo e hlolehang bocha
- Bana ba qalile ka CREATE_NO_WINDOW (ha ho na lifensetere tse ntšo tsa console); VBS e patiloeng ea ho qala le boot e sa lefelloeng ea ho qala ka bo eona

## Qala ka Potlako

E khothalletsoa: jarolla [pakete e feletseng le mohlala, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ntša ka ntle ho drive ea tsamaiso 'me u tsamaise `启动语音输入.bat`.
Tobetsa **Ctrl+Space** sebakeng leha e le sefe sa ho kena ho qala ho rekota, ebe u tobetsa hape ho kenya mongolo.
Patch ea letsoho: ntša v2.6 ea semmuso client.zip / server.zip le mohlala oa SenseVoice, matha `git apply patch.diff` motso (kapa kopitsa `overlay/`), ebe u kopitsa ZTF2Z ho kenya motso.
Tsela ea mohlala: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Litlhoko

Windows e nang le v2.6 ea semmuso client / server plus SenseVoice-Small-ONNX model (~ 414 MB, e jarollotsoeng ho tsoa liphatlalatsong tse ka holimo, ha e kenyelelitsoe mona).

## Litokomane

- Mefuta le li-executables ha li na repo ena ⁇ feela liphutheloana tsa mohloli le li-scripts (likhoeli tse 'maloa tsa KB).
- Upstream upgrades overwrite liphetoho overlay le hloka ho re-patching; Ctrl+Space e bolokiloe, reappear e ka `config_client.py` shortcuts (mohlala, F9, Alt+Q).

## Laesense & Likoloto

Upstream HaujetZhao/CapsWriter-Offline ke MIT; li-patch le li-script mona le tsona ke MIT ⁇ bona README.md.

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

