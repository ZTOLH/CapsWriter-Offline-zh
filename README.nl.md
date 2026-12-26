[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · **Nederlands** · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](README.md)

