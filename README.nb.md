[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · **Norsk bokmål** · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space-bryter)

Klientkildekodepatch pluss Windows-overvåkings-/autostartskript for HaujetZhao/CapsWriter-Offline v2.6. Erstatter å holde CapsLock for å snakke med en Ctrl+Space-bryter og retter omstartsfeil, konsollvinduer, manglende signaler og ikke-gjenopprettede prosesser.

## Hovedfunksjoner

- Ctrl+Space-bryting med ekte modifikator+tast-matching; å holde tasten avbryter ikke og vanlig mellomrom påvirkes ikke
- Syntetiserte start-/stopplydsignaler generert i koden (ingen ressurser); stillhet med bare tegnsetting settes ikke inn
- Standardmotor endret til SenseVoice (raskere og mer nøyaktig på CPU, innebygd tegnsetting); modeller og protokoll uendret
- Overvåkeren sjekker hvert 4. sekund: prosessreetts helse, BrokenPipe, port 6016, tilstand på tilkoblingen og starter den defekte delen på nytt
- Barne prosesser startes med CREATE_NO_WINDOW (ingen svarte konsollvinduer); skjult VBS-autostart og valgfri oppstart med systemet

## Hurtigstart

Anbefalt: last ned [full pakke med modell, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), pakk ut utenfor systemstasjonen og kjør `启动语音输入.bat`.
Trykk **Ctrl+Space** i et hvilket som helst inntastingsfelt for å starte opptaket, og igjen for å sette inn teksten.
Manuell patch: pakk ut offisiell v2.6 client.zip / server.zip og SenseVoice-modellen, kjør `git apply patch.diff` i roten (eller kopier `overlay/`), og kopier deretter `scripts/` til installasjonsroten.
Modellsti: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Systemkrav

Windows med offisiell v2.6 klient/server og SenseVoice-Small-ONNX-modellen (~414 MB, lastet ned fra oppstrøms utgivelser, ikke inkludert).

## Merknader

- Modeller og kjørbare filer finnes ikke i dette repoet — bare kildekodepatcher og skript (noen titalls KB).
- Oppstrømsoppdateringer overskriver overlay-endringer og krever ny patching; Ctrl+Space er reservert, tildel på nytt i `config_client.py` (f.eks. F9, Alt+Q).

## Lisens og kredittering

Oppstrøms HaujetZhao/CapsWriter-Offline er MIT; patcher og skript her er også MIT — se README.md.

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](README.md)

