[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Kineski poboljšani izdanje (Ctrl+Space prekidač)

Klijent source patch plus Windows supervisor/autostart skripte za HaujetZhao/CapsWriter-Offline v2.6. Zamjenjuje hold-CapsLock-to-talk sa Ctrl+Space prekidačem, i popravlja neuspjehe ponovnog pokretanja, prozore konzole, nedostajuće znakove i neponovljene procese.

## Karakteristike

- Ctrl+Space pritisnite da prebacite sa pravim modifikatorom+ključem; zadržavanje ključa se ne otkazuje, a običan prostor nije pogođen
- Sintezirani audio signalovi za pokretanje/ustajanje generirani u kodu (nepotrebni resursi); tišina sa samo interpunkcijom nije ubačena
- Podrazumevani motor prebačen na SenseVoice (brži i precizniji na CPU-u, ugrađena interpunkcija); modeli i protokol su netaknuti
- Supervizor proverava svakih 4 s: procesno stablo zdravlja, BrokenPipe, port 6016, stanje veze, i ponovo pokrenuti neuspjeli dio
- Deca pokrenuta sa CREATE_NO_WINDOW (bez crnih konzolskih prozora); skriveni VBS start i opcionalni autostart za pokretanje

## Brz početak

Preporučeno: preuzmite [Celokupno pakovanje sa modelom, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), izvadi van sistemskog diska i pokrenite `启动语音输入.bat`.
Pritisnite **Ctrl+Space** u bilo kojem ulaznom polju da biste započeli snimanje, a zatim ponovo pritisnite da biste ubacili tekst.
Ručna ispravka: izvadi zvanični v2.6 client.zip / server.zip i SenseVoice model, pokrenite `git apply patch.diff` u korenu (ili kopirajte `overlay/`), a zatim kopirajte zTP2Z u korijen instalacije.
Put prema modelu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zahtjevi

Windows sa zvaničnim v2.6 klijentom/serverom plus SenseVoice-Small-ONNX model (~414 MB, preuzeto iz upstream izdanja, nije uključeno ovdje).

## Uznake

- Modeli i izvršni datoteke nisu u ovom repo ⁇ samo izvorne zakrpe i skripte (nekoliko desetina KB).
- Upstream nadogradnje prekrivaju promjene preklapanja i zahtijevaju ponovno uklanjanje; Ctrl+Space je rezervisan, remapirajte ga u `config_client.py` prečica (npr. F9, Alt+Q).

## Licencje i krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; zakrpe i skripte ovdje su takođe MIT ⁇ pogledajte README.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

