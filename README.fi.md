[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · **Suomi** · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space-kytkin)

Asiakasohjelman lähdekoodikorjaus sekä Windowsin valvonta-/automaattikäynnistysskriptit versiolle HaujetZhao/CapsWriter-Offline v2.6. Korvaa CapsLockin painamisen puheen kanssa Ctrl+Space-kytkimellä ja korjaa uudelleenkäynnistysvirheet, konsoli-ikkunat, puuttuvat merkkiäänet ja palautumattomat prosessit.

## Pääominaisuudet

- Ctrl+Space-kytkin oikealla modifikaattori+näppäin-tunnistuksella; painamisen pitäminen ei peruuta ja tavallinen välilyönti toimii normaalisti
- Koodissa synteesillä tuotetut aloitus-/lopetusäänimerkit (ei resursseja); pelkän välimerkistön hiljaisuutta ei lisätä
- Oletusmoottori vaihdettu SenseVoiceen (nopeampi ja tarkempi CPU:lla, sisäänrakennettu välimerkitys); mallit ja protokolla muuttumattomia
- Valvoja tarkistaa 4 s välein: prosessipuun kunnon, BrokenPipe-virheen, portin 6016, yhteyden tilan ja käynnistää viallisen osan uudelleen
- Aliprosessit käynnistetään CREATE_NO_WINDOW-lipulla (ei mustia konsoli-ikkunoita); piilotettu VBS-käynnistys ja valinnainen käynnistys järjestelmän mukana

## Pikakäynnistys

Suositus: lataa [täysi paketti mallilla, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), pura järjestelmäaseman ulkopuolelle ja käynnistä `启动语音输入.bat`.
Paina **Ctrl+Space** missä tahansa syötekentässä aloittaaksesi nauhoituksen ja uudelleen lisätäksesi tekstin.
Manuaalinen korjaus: pura virallinen v2.6 client.zip / server.zip ja SenseVoice-malli, aja `git apply patch.diff` juuressa (tai kopioi `overlay/`), ja kopioi sitten `scripts/` asennuksen juureen.
Mallin polku: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Järjestelmävaatimukset

Windows virallisella v2.6 asiakas-/palvelinohjelmalla ja SenseVoice-Small-ONNX-mallilla (~414 MB, ladattu ylävirran julkaisuista, ei sisälly tähän).

## Huomautukset

- Malleja ja suoritettavia tiedostoja ei ole tässä repositoriossa — vain lähdekoodikorjaukset ja skriptit (muutama kymmenen KB).
- Ylävirran päivitykset ylikirjoittavat overlay-muutokset ja vaativat uuden korjauksen; Ctrl+Space on varattu, määritä uudelleen `config_client.py`-pikanäppäimissä (esim. F9, Alt+Q).

## Lisenssi ja kiitokset

Ylävirran HaujetZhao/CapsWriter-Offline on MIT; korjaukset ja skriptit täällä myös MIT — katso README.md.

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](README.md)

