[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Kineski poboljšano izdanje (Ctrl + Space prekidač)

Klijent izvorna zakrpa plus Windows nadzornik/autostart skripte za HaujetZhao/CapsWriter-Offline v2.6. Zamjenjuje hold-CapsLock-to-talk s prekidačem Ctrl+Space, i popravlja neuspjehe ponovnog pokretanja, prozore konzole, nedostajuće znakove i neobnovljene procese.

## Označenja

- Ctrl+Space pritisnite da prebacite s istinskim usklađenjem modifikatora+ključa; zadržavanje ključa se ne poništava, a običan prostor nije pogođen
- Synthesized start/stop audio cues generated in code (no assets needed); punctuation-only silence is not inserted
- Podrazumevani motor prebačen na SenseVoice (brži i točniji na CPU-u, ugrađena interpunkcija); modeli i protokol netaknuti
- Supervizor provjerava svakih 4 s: procesno stablo zdravlje, BrokenPipe, port 6016, stanje povezivanja, i ponovno pokrenuti neispravni dio
- Djeca pokrenuta sa CREATE_NO_WINDOW (bez crnih konzola prozora); skriveni VBS pokretanje i opcionalni boot autostart

## Brz početak

Preporuka: preuzmite [Cjelokupni paket s modelom, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip, izvadi izvan sustavnog pogona i pokrenite `启动语音输入.bat`.
Pritisnite **Ctrl+Space** u bilo kojem ulaznom polju kako biste započeli snimanje, a zatim ponovno pritisnite da biste ubacili tekst.
Ručna ispravka: izvadite službenu verziju 2.6. client.zip / server.zip i model SenseVoice, pokrenite `git apply patch.diff` u korijenu (ili kopirajte `overlay/`), a zatim kopirajte zTP2Z u korijen instalacije.
Putanja modela: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`

## Zahtjevi

Windows s službenim v2.6 klijentom / poslužiteljem plus SenseVoice-Small-ONNX model (~ 414 MB, preuzeto iz upstream izdanja, nije uključeno ovdje).

## Unimka

- Modeli i izvršivi nisu u ovom repo ⁇ samo izvorne zakrpe i skripte (nekoliko desetina KB).
- Upstream nadogradnje prekrivaju promjene preklapanja i zahtijevaju ponovno uklanjanje; Ctrl+Space je rezerviran, remapirajte ga u `config_client.py` prečacima (npr. F9, Alt+Q).

## Licencje i krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; zakrpe i skripte ovdje su također MIT ⁇ vidi README.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

