[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · **Română** · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (comutator Ctrl+Space)

Patch al sursei clientului plus scripturi de supraveghere/autostart pentru Windows la HaujetZhao/CapsWriter-Offline v2.6. Înlocuiește ținerea apăsată a CapsLock cu un comutator Ctrl+Space și rezolvă eșecurile de repornire, ferestrele de consolă, semnalele lipsă și procesele nerecuperate.

## Funcții principale

- Comutare Ctrl+Space cu potrivire reală modifier+tastă; ținerea apăsată nu anulează, iar spațiul simplu nu este afectat
- Semnale sonore sintetizate de pornire/oprire generate în cod (fără resurse); nu se inserează tăcere cu doar semne de punctuație
- Motorul implicit schimbat la SenseVoice (mai rapid și mai precis pe CPU, punctuație încorporată); modelele și protocolul rămân neschimbate
- Supraveghetorul verifică la fiecare 4 s: sănătatea arborelui de procese, BrokenPipe, portul 6016, starea conexiunii și repornește componenta defectă
- Procesele copii lansate cu CREATE_NO_WINDOW (fără ferestre negre de consolă); autostart VBS ascuns și opțional la pornirea sistemului

## Pornire rapidă

Recomandat: descarcă [pachetul complet cu model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), dezarhivează în afara unității de sistem și rulează `启动语音输入.bat`.
Apasă **Ctrl+Space** în orice câmp de introducere pentru a începe înregistrarea, apoi din nou pentru a insera textul.
Patch manual: dezarhivează client.zip / server.zip v2.6 oficiale și modelul SenseVoice, rulează `git apply patch.diff` în rădăcină (sau copiază `overlay/`), apoi copiază `scripts/` în rădăcina instalării.
Calea modelului: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Cerințe de sistem

Windows cu client/server oficial v2.6 și modelul SenseVoice-Small-ONNX (~414 MB, descărcat din lansările upstream, neinclus aici).

## Note

- Modelele și executabilele nu se află în acest depozit — doar patch-uri de sursă și scripturi (câteva zeci de KB).
- Actualizările upstream suprascriu modificările din overlay și necesită re-patch; Ctrl+Space este rezervat, remapează-l în `config_client.py` (de ex. F9, Alt+Q).

## Licență și credite

Upstream HaujetZhao/CapsWriter-Offline este MIT; patch-urile și scripturile de aici sunt de asemenea MIT — vezi README.md.

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](README.md)

