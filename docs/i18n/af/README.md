[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Verbeterde Uitgawe (Ctrl+Spasie-wissel)

Kliëntbronpleister plus Windows-toesighouer/outobegin-skrifte vir HaujetZhao/CapsWriter-Offline v2.6. Vervang hou-CapsLock-om-te-praat met 'n Ctrl+Spasie-skakelaar, en maak herbeginfoute, konsolevensters, ontbrekende leidrade en onherstelde prosesse reg.

## Kenmerke

- Ctrl+Spasie druk-om te wissel met regte wysiger+sleutelpassing; hou die sleutel nie kanselleer nie, en plain Space word onaangeraak
- Gesintetiseerde begin/stop oudio-leidrade wat in kode gegenereer word (geen bates nodig nie); slegs leestekens stilte word nie ingevoeg nie
- Verstek-enjin oorgeskakel na SenseVoice (vinniger en meer akkuraat op SVE, ingeboude leestekens); modelle en protokol onaangeraak
- Toesighouer kontroleer elke 4 s: proses boom gesondheid, BrokenPipe, poort 6016, verbinding toestand, en herbegin die mislukte deel
- Kinders van stapel gestuur met CREATE_NO_WINDOW (geen swart konsole vensters); verborge VBS-opstart en opsionele selflaai-outobegin

## Vinnige begin

Aanbeveel: laai die [volledige bondel met model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) af, onttrek buite die stelselaandrywing en laat `启动语音输入.bat` hardloop.
Druk **Ctrl+Space** in enige invoerveld om opneem te begin, en druk dan weer om die teks in te voeg.
Handmatige pleister: onttrek amptelike v2.6 client.zip / server.zip en die SenseVoice-model, hardloop `git apply patch.diff` in die wortel (of kopieer `overlay/`), kopieer dan `scripts/` na die installasie-wortel.
Modelpad: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Vereistes

Windows met amptelike v2.6 kliënt/bediener plus SenseVoice-Small-ONNX-model (~414 MB, afgelaai vanaf stroomop-vrystellings, nie hier ingesluit nie).

## Notas

- Modelle en uitvoerbare programme is nie in hierdie repo nie - slegs bronpleisters en skrifte ('n paar dosyn KB).
- Stroomop-opgraderings oorskryf oorlegveranderings en vereis herpleistering; Ctrl+Spasie is gereserveer, herkaart dit in `config_client.py`-kortpaaie (bv. F9, Alt+Q).

## Lisensie en krediete

Stroomop HaujetZhao/CapsWriter-Offline is MIT; pleisters en skrifte hier is ook MIT — sien README.md.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

