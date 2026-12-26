[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space kapcsoló)

Kliens forráskód-javítás, valamint Windows felügyeleti/automatikus indító szkriptek a HaujetZhao/CapsWriter-Offline v2.6-hoz. A CapsLock nyomva tartását Ctrl+Space kapcsolóval váltja fel, és javítja az újraindítási hibákat, a konzolablakokat, a hiányzó jelzéseket és a nem helyreállított folyamatokat.

## Fő funkciók

- Ctrl+Space kapcsolás valódi módosító+billentyű egyeztetéssel; a nyomva tartás nem szakítja meg, a sima szóköz érintetlen marad
- Kódban szintetizált indító/leállító hangjelzések (nincsenek erőforrásfájlok); nem szúr be csak központozást tartalmazó csendet
- Az alapértelmezett motor SenseVoice-ra váltott (CPU-n gyorsabb és pontosabb, beépített központozás); a modellek és a protokoll változatlanok
- A felügyelő 4 s-onként ellenőrzi: a folyamatfa egészségét, BrokenPipe-ot, a 6016-os portot, a kapcsolat állapotát, és újraindítja a hibás részt
- A gyermekfolyamatok CREATE_NO_WINDOW kapcsolóval indulnak (nincsenek fekete konzolablakok); rejtett VBS automatikus indítás és opcionális rendszerindításkori indulás

## Gyors indítás

Ajánlott: töltse le a [teljes csomagot modellel, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), csomagolja ki a rendszermeghajtón kívülre, és futtassa a `启动语音输入.bat` fájlt.
Nyomja meg a **Ctrl+Space** billentyűket bármely beviteli mezőben a felvétel indításához, majd újra a szöveg beszúrásához.
Kézi javítás: csomagolja ki a hivatalos v2.6 client.zip / server.zip és a SenseVoice modellt, futtassa a `git apply patch.diff` parancsot a gyökérben (vagy másolja az `overlay/` mappát), majd másolja a `scripts/` mappát a telepítés gyökerébe.
Modellútvonal: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Rendszerkövetelmények

Windows a hivatalos v2.6 kliens/szerverrel és a SenseVoice-Small-ONNX modellel (~414 MB, a upstream kiadásokból letöltve, itt nem mellékelt).

## Megjegyzések

- Modellek és futtatható fájlok nincsenek ebben a tárolóban — csak forráskód-javítások és szkriptek (néhány tucat KB).
- A upstream frissítések felülírják az overlay módosításait és újbóli javítást igényelnek; a Ctrl+Space fenntartott, rendelje át a `config_client.py` gyorsbillentyűknél (pl. F9, Alt+Q).

## Licenc és köszönetnyilvánítás

A upstream HaujetZhao/CapsWriter-Offline MIT; az itteni javítások és szkriptek szintén MIT — lásd README.md.

---

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](../../../README.md)

