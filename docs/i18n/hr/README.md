[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-izvanmrežno kinesko poboljšano izdanje (Ctrl+razmaknica)

Izvorna zakrpa klijenta plus Windows nadglednik/autostart skripte za HaujetZhao/CapsWriter-Offline v2.6. Zamjenjuje hold-CapsLock-to-talk preklopnikom Ctrl+Space i popravlja greške pri ponovnom pokretanju, prozore konzole, znakove koji nedostaju i neoporavljene procese.

## Označenja

- Ctrl+razmaknica pritisnite za prebacivanje sa pravim modifikatorom+tipkom podudaranja; držanje tipke ne poništava, a obični prostor je nepromijenjen
- Sintetizirani zvučni znakovi pokretanja/zaustavljanja generirani u kodu (nije potrebna imovina); nije umetnuta samo interpunkcijska tišina
- Zadani motor prebačen na SenseVoice (brži i točniji na CPU-u, ugrađena interpunkcija); modeli i protokol nedirnuti
- Nadzornik provjerava svake 4 s: stanje stabla procesa, BrokenPipe, port 6016, stanje veze i ponovno pokreće pokvareni dio
- Djeca pokrenuta s CREATE_NO_WINDOW (bez crnih prozora konzole); skriveno VBS pokretanje i izborno automatsko pokretanje

## Brz početak

Preporučeno: preuzmite [puni paket s modelom, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), izdvojite izvan pogona sustava i pokrenite `启动语音输入.bat`.
Pritisnite **Ctrl+Space** u bilo kojem polju za unos za početak snimanja, a zatim ponovno pritisnite za umetanje teksta.
Ručna zakrpa: izdvojite službeni v2.6 client.zip / server.zip i model SenseVoice, pokrenite `git apply patch.diff` u korijenu (ili kopirajte `overlay/`), zatim kopirajte `scripts/` u korijen instalacije.
Put modela: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zahtjevi

Windows sa službenim v2.6 klijentom/poslužiteljem plus model SenseVoice-Small-ONNX (~414 MB, preuzeto iz izdanja uzvodno, nije ovdje uključeno).

## Unimka

- Modeli i izvršne datoteke nisu u ovom spremištu — samo izvorne zakrpe i skripte (nekoliko desetaka KB).
- Upstream nadogradnje prebrišu promjene preklapanja i zahtijevaju ponovno krpanje; Ctrl+Razmak je rezerviran, ponovno ga mapirajte u `config_client.py` prečacima (npr. F9, Alt+Q).

## Licencje i krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; zakrpe i skripte ovdje su također MIT — pogledajte README.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

