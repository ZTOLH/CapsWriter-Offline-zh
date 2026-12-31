[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space skipta)

Biðlarauppspretta plástur auk Windows umsjónarmanns/sjálfvirkrar ræsingarforskrifta fyrir HaujetZhao/CapsWriter-Offline v2.6. Kemur í stað hold-CapsLock-to-talk með Ctrl+Space rofi og lagar endurræsingarvillur, stjórnborðsglugga, vísbendingar sem vantar og ferli sem ekki hefur verið endurheimt.

## Líkleikar

- Ctrl+Blásmellur ýttu á til að skipta með raunverulegri samsvörun + lykla; það hættir ekki við að halda takkanum inni og venjulegt pláss er óbreytt
- Tilbúnar upphafs-/stöðvunarhljóðvísar sem eru búnar til í kóða (engar eignir nauðsynlegar); Þögn eingöngu með greinarmerki er ekki sett inn
- Sjálfgefin vél skipt yfir í SenseVoice (hraðari og nákvæmari á CPU, innbyggð greinarmerki); módel og siðareglur ósnortnar
- Leiðbeinandi athugar á 4 sek. fresti: heilsu vinnslutrésins, BrokenPipe, höfn 6016, tengingarstöðu og endurræsir hlutann sem mistókst
- Börn ræst með CREATE_NO_WINDOW (engir svartir stjórnborðsgluggar); falin VBS gangsetning og valfrjáls sjálfvirk ræsing

## Hraða byrjun

Mælt er með: halaðu niður [fullu búntinu með gerð, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), dragðu út fyrir utan kerfisdrifið og keyrðu `启动语音输入.bat`.
Ýttu á **Ctrl+Space** í hvaða innsláttarreit sem er til að hefja upptöku, ýttu síðan aftur til að setja textann inn.
Handvirkur plástur: dragðu út opinbera v2.6 client.zip / server.zip og SenseVoice líkanið, keyrðu `git apply patch.diff` í rótinni (eða afritaðu `overlay/`), afritaðu síðan `scripts/` í uppsetningarrótina.
Slóð líkans: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Þörf

Windows með opinberum v2.6 biðlara/þjóni auk SenseVoice-Small-ONNX líkan (~414 MB, hlaðið niður frá andstreymis útgáfum, ekki innifalið hér).

## Viðskiptablaði

- Líkön og keyrslur eru ekki í þessari endurvinnslu - aðeins upprunaplástrar og forskriftir (nokkrar tugir KB).
- Andstreymis uppfærslur skrifa yfir breytingar á yfirborði og krefjast endurbóta; Ctrl+Space er frátekið, endurstilla það í `config_client.py` flýtileiðum (t.d. F9, Alt+Q).

## Leyfingar og lán

Upstream HaujetZhao/CapsWriter-Offline er MIT; plástrar og forskriftir hér eru líka MIT — sjá README.md.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

