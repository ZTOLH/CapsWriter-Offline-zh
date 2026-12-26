[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · **Svenska** · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](README.md)

