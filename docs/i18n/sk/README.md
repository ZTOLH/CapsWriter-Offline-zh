[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space prepínač)

Oprava zdroja klienta plus supervízor/autostart skripty Windows pre HaujetZhao/CapsWriter-Offline v2.6. Nahrádza hold-CapsLock-to-talk prepínačom Ctrl+Space a opravuje zlyhania reštartu, okná konzoly, chýbajúce narážky a neobnovené procesy.

## Vytváranie

- Ctrl+medzerník stlačením prepnete so skutočným priraďovaním modifikátora+kláves; podržaním klávesu sa nezruší a obyčajný priestor nie je ovplyvnený
- Syntetizované štart/stop zvukové podnety generované v kóde (nie sú potrebné žiadne aktíva); nie je vložené ticho iba s interpunkciou
- Predvolený engine prepnutý na SenseVoice (rýchlejšie a presnejšie na CPU, vstavaná interpunkcia); modely a protokol nedotknuté
- Supervízor kontroluje každé 4 s: stav stromu procesov, BrokenPipe, port 6016, stav pripojenia a reštartuje neúspešnú časť
- Deti spustené pomocou CREATE_NO_WINDOW (žiadne čierne okná konzoly); skryté spustenie VBS a voliteľné automatické spustenie systému

## Rýchly začiatok

Odporúčané: stiahnite si [úplný balík s modelom, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extrahujte mimo systémového disku a spustite `启动语音输入.bat`.
Nahrávanie spustíte stlačením **Ctrl+medzerník** v ľubovoľnom vstupnom poli a opätovným stlačením vložíte text.
Manuálna oprava: extrahujte oficiálnu verziu 2.6 client.zip / server.zip a model SenseVoice, spustite `git apply patch.diff` v koreňovom adresári (alebo skopírujte `overlay/`), potom skopírujte `scripts/` do koreňového adresára inštalácie.
Dráha modelu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Požiadavky

Windows s oficiálnym klientom/serverom v2.6 a modelom SenseVoice-Small-ONNX (~414 MB, stiahnuté z upstream vydaní, tu nie je zahrnuté).

## Poznámky

- Modely a spustiteľné súbory nie sú v tomto repo – iba zdrojové záplaty a skripty (niekoľko desiatok KB).
- Upstream upgrady prepíšu zmeny prekrytia a vyžadujú opätovnú opravu; Ctrl+medzerník je rezervovaný, premapujte ho v skratkách `config_client.py` (napr. F9, Alt+Q).

## Licencia a kreditné prostriedky

Upstream HaujetZhao/CapsWriter-Offline je MIT; záplaty a skripty sú tu tiež MIT – pozri README.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

