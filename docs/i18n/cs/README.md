[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (přepínač Ctrl+Space)

Záplata zdrojového kódu klienta a skripty dohledu/autostartu pro Windows pro HaujetZhao/CapsWriter-Offline v2.6. Nahrazuje držení CapsLock přepínačem Ctrl+Space a opravuje chyby restartu, konzolová okna, chybějící signály a neobnovené procesy.

## Hlavní funkce

- Přepínání Ctrl+Space se skutečným rozpoznáním modifikátor+klávesa; podržení neruší akci a obyčejný mezerník zůstává nedotčen
- Syntetizované zvukové signály startu/stopu generované v kódu (bez assetů); nevkládá ticho obsahující jen interpunkci
- Výchozí engine změněn na SenseVoice (rychlejší a přesnější na CPU, vestavěná interpunkce); modely a protokol beze změn
- Dohled kontroluje každé 4 s: stav stromu procesů, BrokenPipe, port 6016, stav připojení a restartuje vadnou část
- Podřízené procesy spouštěny s CREATE_NO_WINDOW (žádná černá konzolová okna); skrytý VBS autostart a volitelné spuštění se systémem

## Rychlý start

Doporučeno: stáhněte [kompletní balíček s modelem, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), rozbalte mimo systémovou jednotku a spusťte `启动语音输入.bat`.
V libovolném vstupním poli stiskněte **Ctrl+Space** pro zahájení nahrávání a znovu pro vložení textu.
Ruční záplata: rozbalte oficiální client.zip / server.zip v2.6 a model SenseVoice, v kořeni spusťte `git apply patch.diff` (nebo zkopírujte `overlay/`), poté zkopírujte `scripts/` do kořene instalace.
Cesta k modelu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Systémové požadavky

Windows s oficiálním klientem/serverem v2.6 a modelem SenseVoice-Small-ONNX (~414 MB, staženým z upstream vydání, není zde obsažen).

## Poznámky

- Modely a spustitelné soubory nejsou v tomto repozitáři — pouze zdrojové záplaty a skripty (několik desítek KB).
- Aktualizace upstream přepisují změny v overlay a vyžadují opětovné záplatování; Ctrl+Space je vyhrazeno, přemapujte jej v `config_client.py` (např. F9, Alt+Q).

## Licence a poděkování

Upstream HaujetZhao/CapsWriter-Offline je MIT; záplaty a skripty zde jsou rovněž MIT — viz README.md.

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](../../../README.md)

