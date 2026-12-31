[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Verbeterde Uitgawe (Ctrl+ruimte skakel)

Kliënt bron patch plus Windows toesighouer/autostart skrifte vir HaujetZhao/CapsWriter-Offline v2.6. Vervang hold-CapsLock-to-talk met 'n Ctrl+Space skakelaar, en regmaak herlaai mislukkings, konsole vensters, ontbrekende leidrade en onherstelbare prosesse.

## Kenmerke

- Ctrl + Space druk-om-te wissel met werklike modifier + sleutel ooreenstem; hou die sleutel nie kanselleer, en gewone ruimte is onaangeraak
- Gesintetiseerde begin / stop klank leidrade gegenereer in kode (geen bates nodig); leestekens alleen stilte is nie ingevoeg
- Standaard enjin oorgeskakel na SenseVoice (vinniger en meer akkuraat op CPU, ingeboude leestekens); modelle en protokol onaangeraak
- Toesighouer kontroleer elke 4 s: proses boom gesondheid, BrokenPipe, poort 6016, verbinding staat, en herlaai die mislukte deel
- Kinders begin met CREATE_NO_WINDOW (geen swart konsole vensters); verborge VBS opstart en opsionele boot outostart

## Vinnige begin

Aanbeveel: laai die [volledige pakket met model, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip af, haal dit uit die stelselstasie en voer `启动语音输入.bat` uit.
Druk **Ctrl+Space** in enige invoerveld om die opname te begin, druk dan weer om die teks in te voeg.
Handmatige pleister: onttrek amptelike v2.6 client.zip / server.zip en die SenseVoice model, hardloop `git apply patch.diff` in die wortel (of kopieer `overlay/`), dan kopieer jy `scripts/` na die installeerwortel.
Modelleerpad: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Vereistes

Windows met amptelike v2.6 kliënt/bediener plus SenseVoice-Small-ONNX model (~414 MB, afgelaai van upstream vrystellings, nie hier ingesluit).

## Notas

- Modelle en uitvoerbare lêers is nie in hierdie repo ⁇ slegs bron kolle en skrifte (n paar dosyn KB).
- Upstream opgraderings oorskryf oorlaai veranderinge en vereis re-patching; Ctrl + Space is gereserveer, herbeplan dit in `config_client.py` kortpaaie (bv F9, Alt + Q).

## Lisensie en krediete

Upstream HaujetZhao/CapsWriter-Offline is MIT; pleisters en skrifte hier is ook MIT ⁇ sien README.md.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

