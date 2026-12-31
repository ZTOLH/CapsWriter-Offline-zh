[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Okutuusa kati, waliwo ebikozesebwa bingi ebyakozesebwa mu kutegeka ebiwandiiko bya Windows nga bino:

## Ebintu

- Ctrl+Space press-to toggle with real modifier+key matching; okukwata ekkonko tekimala, era Plain Space terina kye kikola
- Ebisuubizo by'okuwuliza eby'okutandika/okukomya ebifulumizibwa mu code (tebyetaagisa; akasiriikiriro akakozesebwa ku bubonero bwokka tekateekebwawo
- Enkola eya bulijjo yakyusibwa n'eyitibwa SenseVoice (eyangu era entuufu ku CPU, ey'obutundutundu obuli munda); emidaala n'empisa tebikoseddwa
- Supervisor akebera buli 4 s: process tree health, BrokenPipe, port 6016, connection state, era n'atandikawo ekitundu ekitabudde
- Abaana batongozebwa ne CREATE_NO_WINDOW (tewali madirisa ga console ag'ekizungu); entandikwa ya VBS ekwekeddwa era n'entandikwa y'okuzannya ey'obutongole

## Okutandika Amangu

Kyandibadde kirungi: download the [full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract outside the system drive and run `启动语音输入.bat`.
Okyusa **Ctrl+Space** mu fayiro yonna ey'okuyingira okutandika okuwandiika, olwo oyise nate osseyo ekiwandiiko.
Okuddaabiriza mu ngalo: ggyamu v2.6 client.zip / server.zip n'ekika kya SenseVoice, ddukanya `git apply patch.diff` mu kikolo (oba koppa `overlay/`), oluvannyuma okoppe `scripts/` mu kikomo ky'okuteekawo.
Ekkubo ly'ekika: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ebisaanyizo

Windows ne v2.6 eya official client/server plus SenseVoice-Small-ONNX model (~414 MB, ekyagibwa mu bifulumya ebisooka, tekyatwalibwa wano).

## Ebimu ku byo

- Models and executables are not in this repo ⁇ only source patches and scripts (a few dozen KB). ⁇ ⁇ ♀️ ⁇ ♂️ ⁇ ♀︎
- Okuddaabiriza okw'oku ntikko kuwandiika enkyukakyuka z'okussaako era kwetaagisa okuzza obuggya; Ctrl+Space kibeera kyekusifu, kiddemu mu ngeri ya `config_client.py` (ng'ekyokulabirako F9, Alt+Q).

## License & Credits

Upstream HaujetZhao/CapsWriter-Offline ye MIT; patches ne ssennyiga wano nazo za MIT ⁇ laba README.md.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

