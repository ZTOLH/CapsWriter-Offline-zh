[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Esika ya kofungola)

Patch ya source client plus ba script ya superviseur/autostart ya Windows mpo na HaujetZhao/CapsWriter-Offline v2.6. Ezwi esika ya hold-CapsLock-to-talk na Ctrl+Space, mpe esilisi kokosa ya kofungola lisusu, ba fenêtre ya console, ba indices oyo ezangi mpe ba processus ezonga te.

## Bizaleli

- Ctrl+Esika ya kofina-na-kobongola na molongoli ya solo + fungola oyo ekokani; kokanga fungola ekobebisa te, mpe Esika ya polele ezali na ntina te
- Ba signal audio ya ebandeli/kosukisa oyo esalemi na code (ba assets eza te); ba silences kaka ya ponctuation etyami te
- Motuka ya moboko ebongwani na SenseVoice (moke mpe ya sikisiki koleka na CPU, ponctuation oyo ekangami); ba modèles mpe protocole ezobongwana te
- Superviseur atalaka mbala 4 s: bosolo ya nzete ya processus, BrokenPipe, porte 6016, état ya connexion, mpe abandaka lisusu eteni oyo ebungaki
- Bana babandaki na CREATE_NO_WINDOW (bafenetre ya console ya moindo te); bobandi ya VBS ebombami mpe botami ya bouton ya kofungola oyo esengami

## Kobanda mbangu

Esengeli: kotia na internet [liboke mobimba ya modɛlɛ, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), kobimisa yango na disque ya système mpe kosala `启动语音输入.bat`.
Batela **Ctrl+Space** na esika nyonso ya kotia mpo na kobanda kokoma, mpe na nsima tia lisusu mpo na kotia makomi.
Patch ya mandala: kobimisa client.zip/server.zip na v2.6 mpe modele SenseVoice, kokimisa `git apply patch.diff` na liziba (to kopanza `overlay/`), bongo kopanza ZPT2Z na libenga ya botongi.
Nzela ya modèle: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Masɛngami

Windows na client/serveur v2.6 plus SenseVoice-Small-ONNX model (~414 MB, ekitisami na ba version ya likolo, ezwami awa te).

## Ba notes

- Ba modèles mpe ba executables ezali na kati ya repo oyo te ⁇ kaka ba patches ya source mpe ba scripts (ba dozenes ya KB).
- Kobongisa ya likolo ekomi na likolo ya mbongwana ya kotia mpe esengi kosembola; Ctrl+Esika ezali kobombama, komeka yango lisusu na ba nzela mikuse `config_client.py` (na ndakisa F9, Alt+Q).

## Licence & Credits

HaujetZhao/CapsWriter-Offline ezali MIT; ba patches mpe ba scripts oyo ezali awa ezali mpe MIT ⁇ tala README.md.

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

