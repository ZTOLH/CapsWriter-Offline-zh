[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline kineski poboljšan izdanje (Ctrl+Space prekidač)

Klijentova izvorna ispravka plus Windows nadzornik/autostart skripte za HaujetZhao/CapsWriter-Offline v2.6. zamjenjuje hold-CapsLock-to-talk prekidačem Ctrl+Space, i popravlja neuspehe restarta, prozore konzole, nedostajuće signale i neoporavnane procese.

## Karakteristike

- Ctrl+Space pritisak-da se priključi sa stvarnim modifikator+ključ uskladenje; držanje ključa ne otkazuje, a prost prostor nije pogođen
- Sintezizirani zvukovi signalovi za početak i zaustavljanje koji se stvaraju u kodu (ne trebaju sredstva); ne primjenjuje se samo šutnja sa stavakom
- Default motor prešao na SenseVoice (brže i preciznije na CPU-u, ugrađena interpunkcija); modeli i protokol nisu dotaknuti
- Supervisor proverava svakih 4 sekunde: zdravlje procesa, BrokenPipe, port 6016, stanje veze i restart neuspešnog dela
- Djeca pokrenuta sa CREATE_NO_WINDOW (bez crnih prozora konzole); skriveno VBS pokretanje i opcionalno otvaranje automatski

## Brz početak

Preporučeno: preuzmite [pun paket sa modelom, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), izvlačite van sistemskog pogona i pokrenite `启动语音输入.bat`.
Tisknite **Ctrl+Space** u bilo kojem ulaznom polju da biste počeli snimanje, a zatim ponovo pritisnite da biste ubacili tekst.
Ručna ispravka: izvlači zvanični v2.6 client.zip / server.zip i model SenseVoice, pokrenite `git apply patch.diff` u korijenu (ili kopirajte `overlay/`), zatim kopirate `scripts/` na instalirani korijen.
Model put: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zahtjevi

Windows sa zvaničnim klijentom/serverom v2.6 plus modelem SenseVoice-Small-ONNX (~414 MB, preuzeto iz prethodnih verzija, nije uključeno ovdje).

## Uznake

- Modeli i izvršljivi nisu u ovom repo ⁇ samo izvorni patchovi i skripti (neprilike desetine KB).
- Upstream nadogradnje preklapaju promjene prekrivanja i zahtijevaju ponovnu popravku; Ctrl+Space je rezervisan, premapirajte ga u `config_client.py` skraćenica (npr. F9, Alt+Q).

## Licencje i krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; patches i skripti su ovdje također MIT ⁇ pogledajte README.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

