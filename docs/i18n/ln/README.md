[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Kopona + Kokoma)

Patch source client plus Windows superviseur/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Ekosomba hold-CapsLock-to-talk na Ctrl+Space, mpe ekosilisa ba faux ya restart, fenetre ya console, ba signes oyo ezangi mpe ba processus ezongi te.

## Bizaleli

- Ctrl+Espace press-to-toggle na modifier ya solo+matching key; kokanga fungola ekobebisa te, mpe Space plain ezali te
- Ba signes audio ya synthétisé oyo ebandaka/ebimaka na code (esengeli te kozala na ba actifs); ezali na silences te oyo esalemi kaka na punctuation
- Motuka ya libosoliboso ekɔtaki na SenseVoice (na CPU, oyo ezali kosala malamu koleka mpe na ndenge ya sikisiki); ba modɛlɛ mpe protocol ezangaki likama
- Mokɛngɛli azali kotala nsima ya 4 s: maladi ya nzete ya process, BrokenPipe, port 6016, état ya connexion, mpe azali kozongisa eteni oyo ebebi
- Bana babandaki na CREATE_NO_WINDOW (soki bafenetre ya konsole ezali moindo te); VBS ebombami mpe boot automate

## Kobanda mbangu

Likanisi: kokoma [bokambi mobimba na modèle, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), kobimisa yango na libándá ya système drive mpe kobenda `启动语音输入.bat`.
Mpo na kobanda kokoma, tyá **Ctrl+Space** na esika nyonso oyo okɔti mpo na kobɛta yango, mpe tyá lisusu mpo na kotya makomi.
Patch ya mania: kolongola client.zip / server.zip ya Leta mpe modèle SenseVoice, kobeta `git apply patch.diff` na root (to kokoma `overlay/`), bongo kokoma ZTF2Z na root install.
Ndakisa ya nzela: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Masɛngami

Windows na client/server ya officiel v2.6 plus modèle SenseVoice-Small-ONNX (~414 MB, oyo ebimisami na ba versions upstream, ezali te na kati).

## Ba notes

- Ba modèles mpe ba exécutables ezali te na repo oyo ⁇ kaka ba patches source mpe ba scripts (ba dozen KB).
- Ba misolo ya liboso ezali kokoma lisusu makambo oyo ebongolaki etanda mpe esɛngaka kozongisa yango; Ctrl+Space ezali na esika, kobongisela yango nzela ya mokuse na `config_client.py` (na ndakisa F9, Alt+Q).

## Licence & Credits

HaujetZhao/CapsWriter-Offline ezali MIT; patches mpe scripts awa ezali mpe MIT ⁇ tala README.md.

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

