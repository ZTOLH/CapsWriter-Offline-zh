[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Ekigendererwa ky'omugenzi ekikwatagana n'ebitabo bya Windows Supervisor/AutoStart by'oku HaujetZhao/CapsWriter-Offline v2.6.

## Ebintu

- Ctrl+Space press-to-toggle with real modifier+key matching; okukwata ekisumuluzo tekuggyawo, era Plain Space terikwatiddwa
- Enkola ey'okuteekawo ekirungo ku nnyimba ez'okuvuga (n'okukozesa ebitundu eby'okuyiga)
- Enkola ey'okuteeka mu nkola ya SenseVoice (eyanguyiriza era eyogera bulungi ku CPU, enkola y'okukwata ebitundu); emizingo n'enkola tebikwatiddwa
- Omulabirizi akebera buli s 4: obulamu bw'omuti gw'okukebera, BrokenPipe, port 6016, state of connection, n'okuddamu okutandikawo ekitundu ekikendeerezza
- Abaana batandise nga bakozesa CREATE_NO_WINDOW (tewali bidirisha bya konsolo ez'omuzikiza); VBS okuzimbibwa n'okuzimbibwa okw'enjawulo

## Okutandika Amangu

Ekisaanyizo: Download [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ggyayo ebweru w'ensimbi y'enteekateeka era otambulire `启动语音输入.bat`.
Bw'oba oyagala okutandika okuwandiika, tunyweza **Ctrl+Space** mu nnimiro yonna ey'okuyingira, oluvannyuma tunywera nate okuteeka ekyawandiikibwa.
Ekikopo: ggyayo v2.6 client.zip / server.zip ne SenseVoice model, genda `git apply patch.diff` mu root (oba kopye `overlay/`), oluvannyuma kopye ZTF2Z ku install root.
Enkola y'olugendo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ebisaanyizo

Windows nga erina v2.6 client/server ey'obuyinza n'empisa ya SenseVoice-Small-ONNX (~414 MB, eggyiddwa okuva mu mpapula ezisooka, tezigirimu wano).

## Ebimu ku byo

- Emizingo n'ebiyinza okukolebwa tebiri mu repo eno ⁇ kyokka ebifo eby'okuteekawo n'ebyawandiikibwa (ebigera ku kkumi na kkumi by'ekib.
- Enkola ey'okuleetawo enkulaakulana ezisooka ziyinza okuggyawo enkyukakyuka mu kussaamu n'ezisaanyizo; Ctrl+Space yeekuumibwa, ogisuubira okugifuula ku `config_client.py` shortcuts (e.g. F9, Alt+Q).

## License & Credits

Upstream HaujetZhao/CapsWriter-Offline ye MIT; patches ne script wano nazo ze MIT ⁇ laba README.md.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

