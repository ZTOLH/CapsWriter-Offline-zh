[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Kitajska razširjena izdaja (Kliknite na klikaj + prostor)

Klientova izvorna oprema plus skripte Windowsov nadzornik/avtozahod za HaujetZhao/CapsWriter-Offline v2.6. Zamenja preostanek zapora na pogovor z preklopom Ctrl+Space in popravi napake pri ponovni zagon, okna konzole, manjkajoče signale in neobnovljene procese.

## Značilnosti

- Ctrl+Space pritisnite na priključek z ustrezanjem modifikatorja+ključa; držanje ključa ne prekine, prost prostor pa ni prizadet
- Sintetizirani zvočni signal za začetek/stop, ki se ustvari v kodu (ni potrebnih sredstev); ne vstavi tiho samo z odstavo
- Predpostavljeni motor je prešel na SenseVoice (hitrejši in natančnejši na CPU, vgrajena interpunkcija); modeli in protokol so ostali nepovezani
- Supervisor preverja vsako 4 sekunde: stanje drevesa, BrokenPipe, port 6016, stanje povezave in ponovno zagon neuspešnega dela
- Otroci so začeli z CREATE_NO_WINDOW (brez črnih oken konzole); skriveno zagon VBS in možnost samodejnega zagona zagona

## Hitro začetek

Priporočeno: prenesite [popoln paket z modelom, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), izvlečite iz sistema in zagnite `启动语音输入.bat`.
V vsakem vhodnem polju pritisnite **Ctrl+Space**, da začnete snemanje. Nato pritisnite znova za vstavljanje besedila.
Vmesni popravek: izvlečite uradno v2.6 client.zip / server.zip in model SenseVoice, izpeljite `git apply patch.diff` v korenu (ali kopirate `overlay/`), nato kopirate zTP2Z na namestitev korena.
Model pot: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zahteve

Windows z uradnim stranko/serverjem v2.6 plus modelom SenseVoice-Small-ONNX (~414 MB, preneseno iz predhodnih različic, tukaj ni vključeno).

## Opombe

- Model in izvedljive naprave niso v tem repo ⁇ samo izvorne popravke in skripte (kiljast KB).
- Upstream posodobitve prekrivajo spremembe prevlada in zahtevajo ponovno popravilo; Ctrl+Space je rezerviran, preoblikovati ga v bližnjicah `config_client.py` (npr. F9, Alt+Q).

## Licenca in krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; popravki in skripti tukaj so tudi MIT ⁇ glej README.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

