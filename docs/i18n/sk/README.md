[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Čínska rozšírená verzia (kliknite na tlačidlo + priestor)

Klientova zdrojová náprava plus skripty pre Windows supervízor/autostart pre HaujetZhao/CapsWriter-Offline v2.6. nahrádza tlačidlo hold-CapsLock-to-talk prekladkou Ctrl+Space a rieši problémy s restartom, okná konzole, chýbajúce signály a nevytvorené procesy.

## Vytváranie

- Ctrl+Space tlač-to-toggle s reálnym modifikátorom+závažným zhodovaním; držanie klávesy sa nezruší a prosté priestory nie sú ovplyvnené
- Syntetické zvukové signály na začatie/zatvorenie generované v kóde (bez potreby aktív); nie je vložené len mlčanie s odstavením
- Predvolený motor prešiel na SenseVoice (rýchlejšie a presnejšie na CPU, zabudovaná interpunkcia), modely a protokol sa nedotkli
- Kontrolér kontroluje každé 4 sekundy: zdravie procesu stromu, BrokenPipe, port 6016, stav pripojenia a restartujú zlyhanú časť
- Deti spustené s CREATE_NO_WINDOW (bez čiernych konzolových oknov); skrytý VBS spúšťacie a voliteľný boot automatický spúšťať

## Rýchly začiatok

Odporúča sa: stiahnuť [plný balík s modelom, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), vytiahnuť z systému a spustiť `启动语音输入.bat`.
Ak chcete začať nahrávať, stlačte **Ctrl+Space** v každom vstupnom poli a potom znova stlačte text.
Ručná náprava: extrahovať oficiálny v2.6 client.zip / server.zip a model SenseVoice, spustiť `git apply patch.diff` v koreň (alebo kopírovať `overlay/`), potom kopírovať zTP2Z na inštaláciu koreň.
Modelová cesta: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Požiadavky

Windows s oficiálnym klientom/serverom v2.6 plus modelom SenseVoice-Small-ONNX (~414 MB, stiahnutý z upstreamových verzií, nie je tu zahrnutý).

## Poznámky

- V tomto repo nie sú modely a výkonné zariadenia ⁇ iba zdrojové náplasti a skripty (niekoľko desiatok KB).
- Upstreamové aktualizácie prekrývajú zmeny prevedenia a vyžadujú opätovné náplastenie; Ctrl+Space je vyhradený, prehrádzajte ho v skratkách `config_client.py` (napr. F9, Alt+Q).

## Licencia a kreditné prostriedky

Upstream HaujetZhao/CapsWriter-Offline je MIT; náplasty a skripty sú tu tiež MIT ⁇ pozri README.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

