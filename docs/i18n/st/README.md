[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client mohloding patch mmoho le Windows mookameli / autostart mengolo bakeng sa HaujetZhao / CapsWriter-Offline v2.6. nka sebaka sa tšoara-CapsLock-to-puo ka Ctrl + Space toggle, 'me e lokisa qala botjha ho hloleha, console lifensetere, sieo cues le unrecovered dithulaganyo.

## Likarolo

- Ctrl+Space-to-toggle ka modifier+key matching; ho tšoara senotlolo ha ho hlakole, 'me Plain Space ha e amehe
- Ho qaleha / ho emisa matšoao a molumo a hlahisitsoeng ka khoutu (ha ho na thepa e hlokahalang); khutso ea matšoao a puo feela ha e kenngoe
- Enjene ea kamehla e fetotsoe ho SenseVoice (e potlakileng le e nepahetseng haholoanyane ho CPU, matšoao a puo a hahelletsoeng); mehlala le protocol ha li angoe
- Mookameli o hlahloba mong le e 4 s: tshebetso sefate bophelo bo botle, BrokenPipe, koung 6016, mabapi boemo, 'me restarts ea hlōlehileng ho phetha karolo
- Bana ba qalang ka CREATE_NO_WINDOW (ha ho na lifensetere tse ntšo tsa console); VBS e patiloeng ea ho qala le boikhethelo bo ikemetseng

## Qala ka Potlako

E khothalletsoa: jarolla [sephutheloana se felletseng le mohlala, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ntša kantle ho drive ea sistimi ebe u tsamaisa `启动语音输入.bat`.
Tlanya **Ctrl+Space** sebakeng leha e le sefe sa ho kenya ho qala ho rekota, ebe u tobetsa hape ho kenya mongolo.
Ho lokisa ka letsoho: ntša semmuso v2.6 client.zip / server.zip le SenseVoice ea mohlala, tsamaisa `git apply patch.diff` motso (kapa kopitsa `overlay/`), ebe u kopitsa ZPT2Z ho motso oa ho kenya.
Tsela ea mohlala: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Litlhoko

Windows e nang le v2.6 ea semmuso ea bareki / seva hammoho le SenseVoice-Small-ONNX mohlala (~ 414 MB, e jarollotsoeng ho tsoa liphatlalatsong tse holimo, ha e kenyelelitsoe mona).

## Litokomane

- Mefuta le li-executables ha li teng ka har'a repo ena ⁇ ke li - patch tsa mohloli feela le li - script (tse seng kae tse mashome a KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Laesense & Likoloto

Upstream HaujetZhao/CapsWriter-Offline ke MIT; li-patch le mangolo mona le 'ona ke MIT ⁇ bona README.md.

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

