[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](../../../README.md)

