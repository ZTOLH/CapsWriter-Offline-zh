[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Hiina täiustatud väljaanne (Ctrl+Tühikuklahv)

Kliendi lähtetekst ja Windowsi järelvaataja/automaatkäivitusskriptid HaujetZhao/CapsWriter-Offline v2.6 jaoks. Asendab rääkimiseks klahvi all hoidmine ja CapsLock lülitiga Ctrl+Space ning parandab taaskäivitamise tõrked, konsooliaknad, puuduvad näpunäited ja taastamata protsessid.

## Eesmärgid

- Ctrl+Tühik vajutage ümberlülitamiseks reaalse modifikaatori+klahvi sobitamisega; klahvi hoidmine ei tühista ja tavalist tühikut see ei mõjuta
- Sünteesitud käivitamise/lõpetamise helisignaalid, mis on genereeritud koodis (vara pole vaja); ainult kirjavahemärkidega vaikust ei sisestata
- Vaikimisi mootor lülitati SenseVoice'ile (CPU-l kiirem ja täpsem, sisseehitatud kirjavahemärgid); mudelid ja protokoll puutumata
- Supervisor kontrollib iga 4 sekundi järel: protsessipuu olek, BrokenPipe, port 6016, ühenduse olek ja taaskäivitab ebaõnnestunud osa
- Lapsed käivitati rakendusega CREATE_NO_WINDOW (mustad konsooliaknad puuduvad); peidetud VBS-i käivitamine ja valikuline alglaadimise automaatkäivitus

## Kiire algus

Soovitatav: laadige alla [täielik komplekt mudeliga, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstraktige väljapoole süsteemidraivi ja käivitage `启动语音输入.bat`.
Salvestamise alustamiseks vajutage mis tahes sisestusväljal **Ctrl+Space**, seejärel vajutage uuesti teksti sisestamiseks.
Manuaalne plaaster: ekstraktige ametlik v2.6 client.zip / server.zip ja SenseVoice'i mudel, käivitage `git apply patch.diff` juurkataloogis (või kopeerige `overlay/`), seejärel kopeerige `scripts/` installijuuresse.
Mudeli tee: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Nõuded

Windows ametliku v2.6 kliendi/serveriga pluss SenseVoice-Small-ONNX mudeliga (~414 MB, allalaaditud ülesvoolu versioonidest, ei ole siin kaasas).

## Märkused

- Mudelid ja käivitatavad failid selles repos pole – ainult lähtetekstid ja skriptid (mõnikümmend KB).
- Ülesvoolu versiooniuuendused kirjutavad ülekatte muudatused üle ja nõuavad uuesti paikamist; Ctrl+Tühik on reserveeritud, vastendage see `config_client.py` otseteedes (nt F9, Alt+Q).

## Litsents ja krediidid

Ülesvoolu HaujetZhao/CapsWriter-Offline on MIT; plaastrid ja skriptid on siin ka MIT - vaadake README.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

