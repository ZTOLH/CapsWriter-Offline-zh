[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](../../../README.md)

