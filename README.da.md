[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · **Dansk** · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space-kontakt)

Klientkildekodepatch plus Windows-overvågnings-/autostartskript til HaujetZhao/CapsWriter-Offline v2.6. Erstatter hold-CapsLock-for-at-tale med en Ctrl+Space-kontakt og retter genstartsfejl, konsolvinduer, manglende signaler og ikke-genoprettede processer.

## Hovedfunktioner

- Ctrl+Space-skift med ægte modifier+tast-matchning; at holde tasten annullerer ikke, og almindelig mellemrum påvirkes ikke
- Syntetiserede start-/stoplydsignaler genereret i koden (ingen ressourcer nødvendige); ingen stilhed med kun tegnsætning indsættes
- Standardmotor ændret til SenseVoice (hurtigere og mere præcis på CPU, indbygget tegnsætning); modeller og protokol uændrede
- Overvåger kontrollerer hvert 4. sekund: procestræets sundhed, BrokenPipe, port 6016, forbindelsestilstand og genstarter den fejlbehæftede del
- Barnprocesser startes med CREATE_NO_WINDOW (ingen sorte konsolvinduer); skjult VBS-autostart og valgfri opstart med systemet

## Hurtig start

Anbefalet: download [fuld pakke med model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), pak ud uden for systemdrevet og kør `启动语音输入.bat`.
Tryk **Ctrl+Space** i et hvilket som helst indtastningsfelt for at starte optagelsen, og igen for at indsætte teksten.
Manuel patch: pak officiel v2.6 client.zip / server.zip og SenseVoice-modellen ud, kør `git apply patch.diff` i roden (eller kopiér `overlay/`), og kopiér derefter `scripts/` til installationsroden.
Modelsti: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Systemkrav

Windows med officiel v2.6 klient/server samt SenseVoice-Small-ONNX-modellen (~414 MB, hentes fra upstream-udgivelser, ikke inkluderet).

## Noter

- Modeller og eksekverbare filer er ikke i dette repo — kun kildekodepatches og scripts (få titaller KB).
- Opstrømsopdateringer overskriver overlay-ændringer og kræver ny patchning; Ctrl+Space er reserveret, omtildel i `config_client.py` (f.eks. F9, Alt+Q).

## Licens og kreditering

Opstrøms HaujetZhao/CapsWriter-Offline er MIT; patches og scripts her er ligeledes MIT — se README.md.

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](README.md)

