[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space-växlare)

Klientkällkodspatch plus Windows-övervaknings-/autostartskript för HaujetZhao/CapsWriter-Offline v2.6. Ersätter håll-CapsLock-för-tala med en Ctrl+Space-växlare och åtgärdar omstartsfel, konsolfönster, saknade signaler och ej återställda processer.

## Huvudfunktioner

- Ctrl+Space-växling med riktig modifierare+tangent-matchning; att hålla ned avbryter inte och vanligt mellanslag påverkas inte
- Syntetiserade start-/stoppljudsignaler genererade i koden (inga resurser behövs); ingen tystnad med enbart skiljetecken infogas
- Standardmotor ändrad till SenseVoice (snabbare och mer korrekt på CPU, inbyggd interpunktion); modeller och protokoll oförändrade
- Övervakaren kontrollerar var 4:e sekund: processträdets hälsa, BrokenPipe, port 6016, anslutningsläge och startar om den defekta delen
- Barnprocesser startas med CREATE_NO_WINDOW (inga svarta konsolfönster); dold VBS-autostart och valfri start med systemet

## Snabbstart

Rekommenderas: ladda ned [komplett paket med modell, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), packa upp utanför systemenheten och kör `启动语音输入.bat`.
Tryck **Ctrl+Space** i valfritt inmatningsfält för att börja spela in, och igen för att infoga texten.
Manuell patch: packa upp officiell v2.6 client.zip / server.zip och SenseVoice-modellen, kör `git apply patch.diff` i roten (eller kopiera `overlay/`), kopiera sedan `scripts/` till installationsroten.
Modellsökväg: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Systemkrav

Windows med officiell v2.6 klient/server samt SenseVoice-Small-ONNX-modellen (~414 MB, hämtas från uppströms utgåvor, ingår inte här).

## Anteckningar

- Modeller och körbara filer finns inte i detta repo — endast källkodspatchar och skript (några tiotal KB).
- Uppströmsuppdateringar skriver över ändringar i overlay och kräver ny patchning; Ctrl+Space är reserverat, mappa om i `config_client.py` (t.ex. F9, Alt+Q).

## Licens och erkännanden

Uppströms HaujetZhao/CapsWriter-Offline är MIT; patchar och skript här är även MIT — se README.md.

---

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](../../../README.md)

