[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chincha qillqasqa (Ctrl+Space)

Client source patch + Windows supervisor / auto start scripts for HaujetZhao/CapsWriter-Offline v2.6.

## Imaynatan

- Ctrl+Space push-to-toggle, real modifier+key matching; key hap'iyninqa mana ch'anchaykunchu, chaymi Plain Space nisqaqa mana allin
- K'anchaypi kaqmanta uyarispa, qhichwa simipi kaqmanta qhaway
- Imaynatam chay motorqa SenseVoice nisqawan puñuyku (CPUpi aswan sinchi, allinpuni, punctuation-pichuschasqa), modelo hinaspa protocolpas mana rikch'akunchu
- Qhapaq qhawariyqa sapa 4 sekundaq: procesal sach'a, BrokenPipe, puerto 6016, conexión estado, hinaspa mana allin kaqmanta qallariy
- Wawakuna CREATE_NO_WINDOW (mana ch'iyar p'anqapis) nisqawan llankayta qallarirqanku; VBS qallariyninpi mana rikusqa, chaymantapis allpantin start-ninmi

## Imaynatataq qallariy

Rikun: [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip-ta descargar, sistema disquesta ukhupi apamuy, `启动语音输入.bat`-ta ruwakun.
Imaynatataq qelqananpaqqa **Ctrl+Space** nisqawan qhaway, chaymantataq textonta churananpaq kutimuy.
Manual patch: v2.6 oficial client.zip / server.zip, SenseVoice modelota ch'ichichiy, `git apply patch.diff` rootpi llankay (o `overlay/` copiay), chaymantataq `scripts/` instalay rootman copiay.
Rurana antacha Yapasqa: z:T0Z

## Imaynanchus

Windows, 2.6-ta serviq/client nisqawan, SenseVoice-Small-ONNX modelowan (~414 MB, upstream versionmanta descargasqa, kaypi mana katasqa).

## Qelqasqa

- Kay repo nisqapiqa manam modelo-kuna, executables-kunapas kachkanchu ⁇ mana chanin patches-kunallapi hinaspa script-kunallapin (kastilla killa KB).
- Upstream upgradesqa, maypichus cambiasqanta qhelqaspa kutichin; Ctrl+Space nisqa k'anchakun, `config_client.py` shortcuts (e.g., F9, Alt+Q) nisqanpi kutichin.

## Licenciakuna & Creditos

Upstream HaujetZhao/CapsWriter-Offline nisqaqa MIT; kay patches-kunapas, script-kunapas MIT-kunan. README.md qhaway.

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

