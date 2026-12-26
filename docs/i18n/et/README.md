[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Hiina täiustatud väljaanne (Ktrl+Raadi vahetamine)

Kliendi allikad patch pluss Windows-i juhtiv/autostart skriptid HaujetZhao/CapsWriter-Offline v2.6. asendatakse hold-CapsLock-to-talk Ctrl+Space vahetusega ning parandatakse uuesti käivitamise häired, konsolist väljapääsud, puuduvad märgid ja taastamata protsessid.

## Eesmärgid

- Ctrl+Space pressi-to-toggle tegeliku modifikator+nõudlus; võtme hoidmine ei tühistaks ning puhas ruum ei mõjuta
- Koodiga loodud sünteesitud start-/stop-audio signaalid (ei vaja vahendeid); ei sisestata ainult punktuaatide abil vait
- Eeldatult lülitatud mootor SenseVoice'le (mõistmatus ja täpsus CPU-s, sisseehitatud punktuaat); mudelid ja protokoll on puutumatud
- Kontrollija kontrollib iga 4 sekundi järel: protsesspuidu tervis, BrokenPipe, port 6016, ühendus seisund ja alustab uuesti ebaõnnestunud osa
- Lapsed, kes käivitati CREATE_NO_WINDOW (ei ole mustad konsolikindlad); VBS-i startimine varjatud ja valikuline algus automaatselt

## Kiire algus

Soovitatav: alla laadida [täispakett mudeliga, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), eemaldada süsteemipoes ja rakendada `启动语音输入.bat`.
Kui sa tahad alustada salvestamist, vajuta **Ctrl+Space** iga sisetöövälja ja vajuta uuesti teksti lisamiseks.
Käsikäik: eemaldage ametlik v2.6 client.zip / server.zip ja SenseVoice mudel, käivitage `git apply patch.diff` juuresse (või kopeerige `overlay/`), seejärel koopiage `scripts/` installimise juuresse.
Mudeeliteed: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Nõuded

Windows, millel on ametlik v2.6 klient/server pluss SenseVoice-Small-ONNX mudel (~414 MB, alla laaditud upstream-leiludest, ei ole siin kaasatud).

## Märkused

- Mudelid ja täidetavad ei ole selles repo ⁇ ainult allikad patchid ja skriptid (mõned tuhandeid KB).
- Eelmine uuendamine ületab kattude muutusi ja nõuab uuesti patšimist; Ctrl+Space on reserveeritud, see ümber kaardistatakse `config_client.py` lühendites (nt F9, Alt+Q).

## Litsents ja krediidid

Upstream HaujetZhao/CapsWriter-Offline on MIT; parche ja skriptid siin on ka MIT ⁇ vaata README.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

