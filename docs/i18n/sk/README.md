[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Čínska rozšírená verzia (Ctrl+Prozmiestnenie)

Klient source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. nahrádza hold-CapsLock-to-talk pomocou prepínača Ctrl+Space a opravuje poruchy reštartovania, konzolové okná, chýbajúce podnety a neobnovené procesy.

## Vytváranie

- Ctrl+Space tlačidlo pre prepínanie s skutočným modifikátorom+klúčov; držanie kľúča sa nezruší a obyčajný priestor nie je ovplyvnený
- Syntetizované zvukové signály štart/stop generované v kóde (nie sú potrebné žiadne aktíva); tichosť s len interpunkciou nie je vložená
- Predvolený motor prešiel na SenseVoice (rýchlejšie a presnejšie na CPU, vstavaná interpunkcia); modely a protokol nedotknuté
- Supervizor kontroluje každé 4 s: proces strom zdravia, BrokenPipe, port 6016, stav pripojenia, a restartuje zlyhané časti
- Deti spustené s CREATE_NO_WINDOW (bez čiernych konzolových okien); skryté spustenie VBS a voliteľné automatické spúšťanie

## Rýchly začiatok

Odporúčané: stiahnuť [celý balík s modelom, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip, extrahovať z systémového disku a spustiť `启动语音输入.bat`.
Na začatie nahrávania stlačte tlačidlo **Ctrl+Space** v ľubovoľnom vstupnom poli a potom znova stlačte, aby ste vložili text.
Manuálna oprava: extrahovať oficiálny v2.6 client.zip / server.zip a model SenseVoice, spustiť `git apply patch.diff` v koreňovom kóde (alebo skopírovať `overlay/`), potom kopírovanie `scripts/` do koreňa inštalácie.
Cesta modelu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Požiadavky

Windows s oficiálnym klientom / serverom v2.6 plus SenseVoice-Small-ONNX model (~ 414 MB, stiahnuté z upstreamových vydaní, nie sú tu zahrnuté).

## Poznámky

- Modely a spustiteľné súbory nie sú v tomto repo ⁇ iba zdrojové záplaty a skripty (niekoľko desiatok KB).
- Upstreamové aktualizácie prepíšu zmeny prekrytia a vyžadujú opätovné doplnenie; Ctrl+Space je vyhradený, presmerujte ho v skratkách `config_client.py` (napr. F9, Alt+Q).

## Licencia a kreditné prostriedky

Upstream HaujetZhao/CapsWriter-Offline je MIT; záplaty a skripty sú tiež MIT ⁇ pozri README.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

