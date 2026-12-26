[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Verbeterde Uitgawe (Klik + Ruimte skakel)

Kliënt bron patch plus Windows-beheerder / outomatiese begin skrifte vir HaujetZhao/CapsWriter-Offline v2.6. Vervang hou CapsLock-to-talk met 'n Ctrl + Space skakelaar, en los weer te begin mislukkings, konsole vensters, ontbrekende aanwysings en ongebruikte prosesse.

## Kenmerke

- Ctrl+Spaas druk-tot-togging met werklike veranderlike + sleutel ooreenstem; hou die sleutel nie kanselleer, en gewone ruimte is onverwante
- Geproduseerde begin-/stop-klank aanwysings in kode (geen hulpbronne nodig nie); stilte met enkelpunksie word nie ingevoeg nie
- Voorafvervaardigde motor oorgeskakel na SenseVoice (vinniger en meer akkuraat op CPU, ingeboude punctuasie); modelle en protokol ongeskonde
- Supervisor check elke 4 s: proses boom gesondheid, BrokenPipe, poort 6016, verbinding staat en herlaai die mislukte deel
- Kinders begin met CREATE_NO_WINDOW (geen swart konsole vensters); verborge VBS opstart en optiese boot outomatiese opstart

## Vinnige begin

Aanbeveel: laai die [volledige pakket met model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) af, haal buite die stelsel aandrywing en loop `启动语音输入.bat`.
Druk **Ctrl+Space** in enige invoerveld om opname te begin, en druk dan weer om die teks in te voeg.
Handmatige patch: haal amptelike v2.6 client.zip / server.zip en die SenseVoice model, hardloop `git apply patch.diff` in die wortel (of kopieer `overlay/`), dan kopieer jy `scripts/` na die installasie wortel.
Model pad: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Vereistes

Windows met amptelike v2.6 kliënt / bediener plus SenseVoice-Small-ONNX model (~ 414 MB, afgelaai van upstream vrystellings, nie hier ingesluit).

## Notas

- Modelle en uitvoerbare is nie in hierdie repo ⁇ net bron patches en skrifte (' n paar dosyn KB).
- Upstream upgrades oorskryf veranderinge in oorlaai en vereis her-patching; Ctrl+Space is gereserveer, herkaart dit in `config_client.py` kortpaaie (bv F9, Alt+Q).

## Lisensie en krediete

Upstream HaujetZhao/CapsWriter-Offline is MIT; patches en skrifte hier is ook MIT ⁇ sien README.md.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

