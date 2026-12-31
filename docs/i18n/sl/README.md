[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Kitajska izboljšana različica (Ctrl+Pravilno mesto)

Klient source patch plus Windows supervisor/autostart skripte za HaujetZhao/CapsWriter-Offline v2.6. Nadomešča hold-CapsLock-to-talk s preklopom Ctrl+Space in popravi neuspehe ponovne zagona, okna konzole, manjkajoče namige in neobnovljene procese.

## Značilnosti

- Ctrl + Prostor pritisnite, da preklopite z resničnim usklajevanjem spremenljivke + ključa; zadrževanje ključa ne prekliče in navaden prostor ni prizadet
- Sintetični zvočni signal za začetek/ustav, ustvarjen v kodi (nepotrebna sredstva); tišina samo z interpunkcijo ni vstavljena
- Privzeta naprava je prešla na SenseVoice (hitrejši in natančnejši v CPU, vgrajena interpunkcija); modeli in protokol so nedotaknjeni
- Nadzornik preveri vsakih 4 s: procesno drevo zdravja, BrokenPipe, port 6016, stanje povezave in ponovno zagon okvarjenega dela
- Otroci, ki se zaženejo z CREATE_NO_WINDOW (brez črnih konzolnih oken); skrito zagon VBS in izbirno samodejno zagon

## Hitro začetek

Priporočeno: prenesti [polni paket z modelom, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip, izločiti iz sistemskega pogona in zagnati `启动语音输入.bat`.
Za začetek snemanja v katerem koli vhodnem polju pritisnite **Ctrl+Space**, nato pa znova za vstavitev besedila.
Ročna popravka: izvlečite uradni v2.6 client.zip / server.zip in model SenseVoice, zaženite `git apply patch.diff` v korenu (ali kopirajte `overlay/`), nato pa kopirajte zTP2Z v korenico namestitve.
Modelna pot: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zahteve

Windows z uradnim v2.6 stranko/strežnikom plus SenseVoice-Small-ONNX model (~414 MB, prenesen iz upstream izdaj, tukaj ni vključen).

## Opombe

- Modeli in izvedljivi programi niso v tem repo ⁇ samo izvorne popravke in skripte (nekoliko ducat KB).
- Upstream nadgradnje prepišejo spremembe prekrivanja in zahtevajo ponovno popravilo; Ctrl+Space je rezerviran, prerazporedite ga v bližnjicah `config_client.py` (npr. F9, Alt+Q).

## Licenca in krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; popravki in skripte so tukaj tudi MIT ⁇ glej README.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

