[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Tk.

Kundin kjarnapattið auk Windows yfirstjórnaraðila/auta byrjunar skriftar fyrir HaujetZhao / CapsWriter-Offline v2.6. Skiptir hold-CapsLock-to-tal við Ctrl + Space toggle og bætir upp afbyrjunarvik, konsoli glugga, saknar vísbendingar og ekki endurheimtuð ferli.

## Líkleikar

- Ctrl+Space press-to-toggle með raunverulegum breyting + lykil samsvarandi; halda lyklinum ekki aflýsir, og hrein Space er óafsárað
- Snúin upp/stop hljóðmerki sem eru gerðar í kóða (ekki þarf að hafa eignir); ekki er sett inn þögnin með aðeins greinargreiningu
- Foruðandi vél breytt í SenseVoice (hraðar og nákvæmari á CPU, innbyggður stafræðafráskrá); módel og forrit óþætt
- Eftirlitsmaður skoðar hvert fjögur sek. Hæfi viðgerðarbúa, BrokenPipe, hafnið 6016, sambandsstandi og starfar aftur á svekktu hluta
- Börn voru settir á gang með CREATE_NO_WINDOW (engar svörtar hliðstæður); leyndi VBS upphaf og valfrjáls aftöku sjálfkrafa

## Hraða byrjun

Tilráðlegt: hlaðið niður [fullur bundill með módeli, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), tekjið út fyrir kerfisstýrið og keyrið `启动语音输入.bat`.
Þrýstið á **Ctrl+Space** í hvaða innskráningarviði sem er til að byrja að taka upptöku og ýtið svo aftur til að setja textan.
Handbundið patch: taka út opinbera v2.6 client.zip / server.zip og SenseVoice líkan, keyra `git apply patch.diff` í rótinni (eða afrita `overlay/`), svo afrita Ztp2Z til uppsetningar rótinna.
Ljósleið: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Þörf

Windows með opinbera v2.6 viðskiptavin/servara auk SenseVoice-Small-ONNX líkur (~414 MB, hlaðið niður úr uppstreymisútgáfum, ekki innifalið hér).

## Viðskiptablaði

- Módel og framkvæmdafærslur eru ekki í þessari repo ⁇ aðeins kjarnspötum og skriptum (fáar tugir KB).
- Upstream uppfærslur yfirskrifa breytingar á yfirlagningu og krefjast endurpatching; Ctrl+Space er geymt, umskrá það í `config_client.py` snarleiðum (t.d. F9, Alt+Q).

## Leyfingar og lán

Upstream HaujetZhao/CapsWriter-Offline er MIT; patches og skriftir hér eru einnig MIT ⁇ sjá README.md.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

