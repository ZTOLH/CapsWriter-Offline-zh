[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Kinesko poboljšano izdanje (Ctrl+Space prekidač)

Zakrpa izvora klijenta plus Windows supervizor/autostart skripte za HaujetZhao/CapsWriter-Offline v2.6. Zamjenjuje hold-CapsLock-to-talk prekidačem Ctrl+Space i popravlja greške pri ponovnom pokretanju, prozore konzole, znakove koji nedostaju i neoporavljene procese.

## Karakteristike

- Ctrl+Space pritisnite za uključivanje/isključivanje sa stvarnim podudaranjem modifikatora + tipke; držanje tipke ne poništava, a obični prostor je nepromijenjen
- Sintetizirani start/stop audio signali generirani u kodu (nisu potrebna sredstva); šutnja samo za interpunkciju nije umetnuta
- Zadani motor prebačen na SenseVoice (brži i precizniji na CPU-u, ugrađena interpunkcija); modeli i protokol netaknuti
- Supervizor provjerava svake 4 s: zdravlje stabla procesa, BrokenPipe, port 6016, stanje veze i ponovo pokreće neuspjeli dio
- Djeca pokrenuta sa CREATE_NO_WINDOW (bez crnih prozora konzole); skriveno pokretanje VBS-a i opciono automatsko pokretanje

## Brz početak

Preporučeno: preuzmite [cijeli paket sa modelom, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), raspakirajte izvan sistemskog pogona i pokrenite `启动语音输入.bat`.
Pritisnite **Ctrl+Space** u bilo kojem polju za unos da započnete snimanje, a zatim pritisnite ponovo da umetnete tekst.
Ručna zakrpa: izvadite službeni v2.6 client.zip / server.zip i SenseVoice model, pokrenite `git apply patch.diff` u root (ili kopirajte `overlay/`), zatim kopirajte `scripts/` u korijenski korijen instalacije.
Putanja modela: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zahtjevi

Windows sa zvaničnim v2.6 klijent/server plus SenseVoice-Small-ONNX model (~414 MB, preuzeto iz gornjih izdanja, nije uključeno ovdje).

## Uznake

- Modeli i izvršni fajlovi nisu u ovom repo-u – samo izvorne zakrpe i skripte (nekoliko desetina KB).
- Upstream nadogradnje zamenjuju promjene preklapanja i zahtijevaju ponovno zakrpe; Ctrl+Space je rezerviran, ponovo ga mapirajte u `config_client.py` prečicama (npr. F9, Alt+Q).

## Licencje i krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; zakrpe i skripte ovdje su također MIT — pogledajte README.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

