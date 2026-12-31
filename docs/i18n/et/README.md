[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Hiina täiustatud versioon (Ctrl+Raam)

Kliendi lähtekoodi patch plus Windows supervisor/autostart skriptid HaujetZhao/CapsWriter-Offline v2.6 jaoks. Asendab hold-CapsLock-to-talk Ctrl+Space vahetusega ja parandab taaskäivitamise vigad, konsooli aknad, puuduvad vihjeid ja taastamata protsesse.

## Eesmärgid

- Ctrl + Space-press-to-toggle with real modifier+key matching; võtme hoidmine ei tühistata ja tavaline ruum pole mõjutatud
- Koodiga loodud sünteesitud start/stop helisignaalid (vara ei ole vajalik); ainult punktuuriga vaikust ei lisata
- Standardmootor on lülitatud SenseVoice'i (kiire ja täpsem protsessor, sisseehitatud punktuuri); mudelid ja protokoll puutumata
- Juhendaja kontrollib iga 4 s: protsessi puu tervist, BrokenPipe, port 6016, ühenduse seisundit ja käivitab ebaõnnestunud osa
- Lapsed käivitati CREATE_NO_WINDOW-iga (musta konsooli akendeta); varjatud VBS käivitamine ja valikuline käivitusautostart

## Kiire algus

Soovitatav: laadida alla [täielik pakett koos mudeliga, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip, eemaldada süsteemiladist ja käivitada `启动语音输入.bat`.
Salvestamise alustamiseks vajutage mis tahes sisendväljal tasku **Ctrl+Space**, seejärel vajutage uuesti teksti lisamiseks.
Manuaalne parandamine: ekstraheerige ametlik v2.6 klient.zip / server.zip ja SenseVoice mudel, käivitage `git apply patch.diff` juuris (või kopeerige `overlay/`), seejärel kopeerige `scripts/` installimise juuresse.
Mudeli tee: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Nõuded

Windows koos ametliku v2.6 kliendi/serveri ja SenseVoice-Small-ONNX mudeliga (~414 MB, allalaaditud ülesvoolu versioonidest, ei sisaldu siin).

## Märkused

- Modelle ja täidetavaid versioone ei ole selles repo ⁇ ainult allikaplaate ja skripte (mõned tosinad KB).
- Upstream-i uuendused ülekirjutavad ülepaigutusmuudatusi ja nõuavad ümberpaigutamist; Ctrl+Raum on reserveeritud, kaardistage see `config_client.py`-i otseteedena (nt F9, Alt+Q).

## Litsents ja krediidid

Upstream HaujetZhao/CapsWriter-Offline on MIT; patchid ja skriptid siin on ka MIT ⁇ vaata README.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

