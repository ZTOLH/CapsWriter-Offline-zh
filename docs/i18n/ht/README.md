[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Espas)

Patch sous kliyan plis Windows sipèvizè/autostart scripts pou HaujetZhao/CapsWriter-Offline v2.6. Ranplase hold-CapsLock-to-talk ak yon baskil Ctrl + Espas, epi korije echèk rekòmanse, fenèt konsole, siyal ki manke ak pwosesis ki poko refè.

## Karakteristik

- Ctrl + Espas peze-pou-toggle ak modifikasyon reyèl + matche kle; kenbe kle a pa anile, ak espas plenn pa afekte
- Sentèz kòmanse/sispann siyal odyo ki te pwodwi nan kòd (pa gen okenn byen nesesè); silans ponktiyasyon sèlman pa mete
- Motè default chanje nan SenseVoice (pi vit ak pi egzak sou CPU, bati-an ponktiyasyon); modèl ak pwotokòl intact
- Sipèvizè tcheke chak 4 s: pwosesis sante pyebwa, BrokenPipe, pò 6016, eta koneksyon, epi rekòmanse pati ki echwe a.
- Timoun yo te lanse ak CREATE_NO_WINDOW (pa gen fenèt konsole nwa); kache VBS demaraj ak si ou vle bòt autostart

## Kòmanse rapid

Rekòmande: telechaje [plen pake ak modèl, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrè deyò kondwi sistèm lan epi kouri `启动语音输入.bat`.
Peze **Ctrl+Space** nan nenpòt jaden antre pou kòmanse anrejistreman, epi peze ankò pou mete tèks la.
Patch manyèl: ekstrè ofisyèl v2.6 client.zip / server.zip ak modèl SenseVoice, kouri `git apply patch.diff` nan rasin lan (oswa kopi `overlay/`), Lè sa a, kopi `scripts/` nan rasin enstale a.
Chemen modèl: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Rechèch

Windows ak kliyan/sèvè ofisyèl v2.6 plis SenseVoice-Small-ONNX modèl (~414 MB, telechaje soti nan degaje en, pa enkli isit la).

## Nòt

- Modèl ak ègzèkutabl yo pa nan repo sa a - sèlman plak sous ak scripts (kèk douzèn KB).
- Upstream upgrade yo kouvri chanjman ki kouvri epi mande pou re-patching; Ctrl + Espas rezève, remap li nan rakoursi `config_client.py` (egzanp F9, Alt + Q).

## Lisans & Kredi

En HaujetZhao/CapsWriter-Offline se MIT; patch ak scripts isit la tou se MIT — gade README.md.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

