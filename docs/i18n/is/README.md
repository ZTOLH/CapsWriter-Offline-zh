[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline kínverska bætt útgáfa (Ctrl+Space toggle)

Viðskiptavinur uppspretta viðbót auk Windows umsjónarmaður / sjálfvirk upphafsrit fyrir HaujetZhao / CapsWriter-Offline v2.6. Skiptir út hold-CapsLock-to-talk með Ctrl + Space toggle, og leysir endurræsa bilun, console glugga, vantar vísbendingar og unrecovered ferli.

## Líkleikar

- Ctrl + Space press-to-toggle með alvöru breytir + lykill samsvörun; halda lykilinn ekki aflýsa, og plain Space er óbreytt
- Samsettar upphaf/stöðvun hljómmerki sem mynduð eru í kóða (engar eignir nauðsynlegar); hljóð sem aðeins er skilgreind með táknum er ekki sett inn
- Sjálfgefin vél er skipt yfir í SenseVoice (hraðara og nákvæmari á CPU, innbyggður táknarmerki); líkanir og samningur ósnortnir
- Eftirlitsmaður athugar hvert 4 s: ferli tré heilsu, BrokenPipe, höfn 6016, tengingu ástand, og endurskoðar mistök hluti
- Börn hleypt af stað með CREATE_NO_WINDOW (engir svartir gluggar á leikjatölvunni); falinn VBS upphaf og valfrjáls opnun

## Hraða byrjun

Mælt er með því að hlaða niður [fullur pakki með fyrirmynd, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), draga úr utan kerfisflöt og keyra `启动语音输入.bat`.
Þrýstið **Ctrl+Space** í hvaða inntakshliði sem er til að hefja upptöku og ýtið svo aftur til að setja inn textann.
Handvirk viðbót: útdráttur opinbert v2.6 client.zip / server.zip og SenseVoice líkan, keyra `git apply patch.diff` í rótinni (eða afrita `overlay/`), síðan afritaðu `scripts/` í root uppsetningu.
Leið líkansins: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Þörf

Windows með opinberum v2.6 viðskiptavinur / netþjónn auk SenseVoice-Small-ONNX líkan (~ 414 MB, hlaðið niður frá uppstreymis útgáfum, ekki innifalinn hér).

## Viðskiptablaði

- Models og executables eru ekki í þessu repo ⁇ aðeins uppspretta patches og handrit (fáir tugi KB).
- Upstream uppfærslur yfirskrifa breytingar á yfirlagningu og krefjast endurskoðunar; Ctrl + Space er bókað, endurskrá það í `config_client.py` snarleiðum (t.d. F9, Alt + Q).

## Leyfingar og lán

Upstream HaujetZhao/CapsWriter-Offline er MIT; plástur og handrit hér eru einnig MIT ⁇ sjá README.md.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

