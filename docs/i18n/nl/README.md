[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space-schakelaar)

Clientbronpatch plus Windows-supervisor-/autostartscripts voor HaujetZhao/CapsWriter-Offline v2.6. Vervangt ingedrukt houden van CapsLock door een Ctrl+Space-schakelaar en verhelpt herstartfouten, consolevensters, ontbrekende signalen en niet-herstelde processen.

## Belangrijkste functies

- Ctrl+Space in-/uitschakelen met echte modifier+toetsdetectie; ingedrukt houden annuleert niet en gewone spatie blijft ongewijzigd
- Gesynthetiseerde start-/stopgeluidssignalen in code gegenereerd (geen assets nodig); geen stilte met alleen leestekens wordt ingevoegd
- Standaardengine gewijzigd naar SenseVoice (sneller en nauwkeuriger op CPU, ingebouwde leestekens); modellen en protocol ongewijzigd
- Supervisor controleert elke 4 s: procesboomgezondheid, BrokenPipe, poort 6016, verbindingsstatus en herstart het defective onderdeel
- Kindprocessen gestart met CREATE_NO_WINDOW (geen zwarte consolevensters); verborgen VBS-opstart en optionele opstart bij systeemstart

## Snel aan de slag

Aanbevolen: download de [volledige bundel met model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), pak uit buiten de systeemdrive en start `启动语音输入.bat`.
Druk in elk invoerveld op **Ctrl+Space** om op te nemen en nogmaals om de tekst in te voegen.
Handmatige patch: pak de officiële v2.6 client.zip / server.zip en het SenseVoice-model uit, voer `git apply patch.diff` uit in de root (of kopieer `overlay/`), en kopieer daarna `scripts/` naar de installatieroot.
Modelpad: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Systeemvereisten

Windows met officiële v2.6 client/server en het SenseVoice-Small-ONNX-model (~414 MB, gedownload van upstream releases, niet inbegrepen).

## Opmerkingen

- Modellen en uitvoerbare bestanden staan niet in deze repo — alleen bronpatches en scripts (enkele tientallen KB).
- Upstream-upgrades overschrijven overlay-wijzigingen en vereisen opnieuw patchen; Ctrl+Space is gereserveerd, wijs opnieuw toe in `config_client.py`-sneltoetsen (bijv. F9, Alt+Q).

## Licentie & bronvermelding

Upstream HaujetZhao/CapsWriter-Offline is MIT; patches en scripts hier zijn eveneens MIT — zie README.md.

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](../../../README.md)

