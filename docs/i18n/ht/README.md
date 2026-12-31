[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinwa Edisyon Enhanced (Ctrl+Espas chanje)

Kliyan sous patch plis Windows sipèvizè / oto kòmanse Scripts pou HaujetZhao/CapsWriter-Offline v2.6. Ranplase kenbe-CapsLock-a-pale ak yon Ctrl+Espas chanje, ak ranje reouvri echèk, fenèt konsole, endikasyon ki manke ak pwosesis ki pa rekipere.

## Karakteristik

- Ctrl+Espas-près pou chanje ak reyèl modifier+key matching; kenbe kle a pa anile, ak plas senp se afekte
- Synthesized kòmanse / sispann siyal odyo ki te pwodwi nan kòd (pa gen okenn byen nesesè); se ponktiyasyon-sèlman silans pa inserted
- Default motè chanje nan SenseVoice (pi vit ak pi egzat sou CPU, bati-an ponktiyasyon); modèl ak pwotokòl intact
- Siveyans tcheke chak 4 s: pwosesis pye bwa sante, BrokenPipe, pò 6016, koneksyon eta, ak rdemare pati a echwe
- Timoun lanse ak CREATE_NO_WINDOW (pa gen okenn fenèt nwa konsole); kache VBS demaraj ak opsyonèl oto-demaraj bòt

## Kòmanse rapid

Rekòmande: telechaje [pawòl konplè ak modèl, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrè deyò kondwi sistèm lan epi kouri `启动语音输入.bat`.
Sur **Ctrl+Space** nan nenpòt jaden opinyon pou kòmanse anrejistreman, Lè sa a, peze ankò pou insert tèks la.
Manyèl patch: ekstrè ofisyèl v2.6 client.zip / server.zip ak modèl la SenseVoice, kouri `git apply patch.diff` nan rasin lan (oswa kopi `overlay/`), Lè sa a, kopi `scripts/` nan rasen an enstale.
Modèl chemen: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Rechèch

Windows ak ofisyèl v2.6 kliyan / sèvè plis SenseVoice-Small-ONNX modèl (~ 414 MB, telechaje soti nan lage upstream, pa enkli isit la).

## Nòt

- Modèl ak ekzekutabl yo pa nan repo sa a ⁇ sèlman sous patch ak script (kèk douzèn KB).
- Upstream amelyorasyon supèrskripte chanjman superposition ak mande pou re-patch; Ctrl + Espas se rezève, remap li nan `config_client.py` rakoursi (egzanp F9, Alt + Q).

## Lisans & Kredi

Upstream HaujetZhao/CapsWriter-Offline se MIT; patch ak script isit la yo tou MIT ⁇ gade README.md.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

