[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space preklop)

Izvorni popravek odjemalca in skripti nadzornika/samodejnega zagona sistema Windows za HaujetZhao/CapsWriter-Offline v2.6. Zamenja hold-CapsLock-to-talk s preklopom Ctrl+Space in popravi napake pri ponovnem zagonu, okna konzole, manjkajoče znake in neobnovljene procese.

## Značilnosti

- Ctrl+preslednica pritisnite za preklop z resničnim modifikatorjem+tipko za ujemanje; držanje tipke ne prekliče in navaden prostor ni prizadet
- Sintetizirani zvočni znaki za začetek/ustavitev, ustvarjeni v kodi (sredstva niso potrebna); le tišina ločil ni vstavljena
- Privzeti mehanizem preklopljen na SenseVoice (hitrejši in natančnejši na CPE, vgrajena ločila); modeli in protokol nedotaknjeni
- Nadzornik preveri vsake 4 s: stanje drevesa procesov, BrokenPipe, vrata 6016, stanje povezave in znova zažene neuspeli del
- Otroci, zagnani s CREATE_NO_WINDOW (brez črnih oken konzole); skriti zagon VBS in izbirni samodejni zagon

## Hitro začetek

Priporočeno: prenesite [celoten paket z modelom, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrahirajte zunaj sistemskega pogona in zaženite `启动语音输入.bat`.
Pritisnite **Ctrl+Space** v poljubnem polju za vnos, da začnete snemati, nato znova pritisnite, da vstavite besedilo.
Ročni popravek: ekstrahirajte uradni v2.6 client.zip / server.zip in model SenseVoice, zaženite `git apply patch.diff` v korenu (ali kopirajte `overlay/`), nato kopirajte `scripts/` v namestitveni koren.
Pot modela: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Zahteve

Windows z uradnim odjemalcem/strežnikom v2.6 in modelom SenseVoice-Small-ONNX (~414 MB, preneseno iz prejšnjih izdaj, ni vključeno tukaj).

## Opombe

- Modeli in izvršljive datoteke niso v tem skladišču — le izvorni popravki in skripti (nekaj deset KB).
- Gornje nadgradnje prepišejo spremembe prekrivanja in zahtevajo ponovno popravilo; Ctrl+preslednica je rezervirana, preslikajte jo v bližnjice `config_client.py` (npr. F9, Alt+Q).

## Licenca in krediti

Upstream HaujetZhao/CapsWriter-Offline je MIT; popravki in skripti tudi tukaj so MIT — glejte README.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

