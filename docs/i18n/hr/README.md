[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline kineski poboljšan izdanje (Ctrl+Space prekidač)

Klijent izvorni patch plus Windows nadzornik / autostart skripte za HaujetZhao/CapsWriter-Offline v2.6. zamjenjuje hold-CapsLock-to-talk prekidačem Ctrl+Space, i popravlja neuspjehe restarta, konzole prozore, nedostajuće signale i neoporavnane procese.

## Označenja

- Ctrl+Space pritisak-u-to-toggle s stvarnim modifikator+ključ uskladenje; držanje ključa ne otkazuje, a prost prostor nije utjecao
- Sintezizirani zvukovi signalovi za početak i zaustavljanje koji se stvaraju u kodu (ne trebaju se sredstva); ne primjenjuje se samo šutnja s prečnicama
- Podrazumevan motor prešao na SenseVoice (brže i preciznije na CPU-u, ugrađena interpunkcija); modeli i protokol nisu dotaknuti
- Inspektor provjerava svakih 4 sekunde: zdravlje procesa, BrokenPipe, port 6016, stanje veze i ponovno pokreće neuspješan dio
- Djeca pokrenuta s CREATE_NO_WINDOW (nema crnih konzolih prozora); skriveno VBS pokretanje i opcionalno otvaranje automatski pokret

## Brz početak

Preporučeno: preuzmite [pun paket s modelom, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), izvlačite izvan sustava i pokrenite `启动语音输入.bat`.
U bilo kojem ulaznom polju pritisnite **Ctrl+Space** kako biste započeli snimanje, a zatim ponovno pritisnite da biste uveli tekst.
Ručna ispravka: izvlači službeni v2.6 client.zip / server.zip i model SenseVoice, pokrenite `git apply patch.diff` u korijenu (ili kopirajte `overlay/`), zatim kopirat ćete `scripts/` na instalirani korijen.
Model put: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zahtjevi

Windows s službenim klijentom/serverom v2.6 plus modelom SenseVoice-Small-ONNX (~414 MB, preuzeto iz prethodne verzije, nije uključeno ovdje).

## Unimka

- U ovom repo-u ne postoje modeli i izvršljive ⁇ samo izvorne patche i skripte (nekoliko desetina KB).
- Upstream nadogradnje preklapaju promjene prekrivanja i zahtijevaju ponovno popravljanje; Ctrl+Space je rezerviran, preupravljajte ga u `config_client.py` skraćenica (npr. F9, Alt+Q).

## Licencje i krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; patches i skripti ovdje su također MIT ⁇ gledajte README.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

