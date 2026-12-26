[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinwa Edisyon amelyore (Ctrl+Espas chanje)

Patch sous kliyan plis Windows sipèvizyon / otomatik kòmanse script pou HaujetZhao/CapsWriter-Offline v2.6. Ranplase kenbe-CapsLock-to-talk ak yon Ctrl + espas chanje, epi ranje echèk rekòmanse, fenèt konsol, siy manke ak pwosesis ki pa rekipere.

## Karakteristik

- Ctrl+Espas la-près-a-toggle ak modifier reyèl+kle matche; kenbe kle a pa anile, ak espas senp se pa afekte
- Sinteze kòmanse / sispann siyal odyo ki te pwodwi nan kòd (pa gen okenn byen nesesè); pa enkli silans ponktyasyon sèlman
- Motè default chanje nan SenseVoice (pi vit ak pi egzat sou CPU, ponctuation bati-an); modèl ak pwotokòl pa touche
- Sipèvizè tcheke chak 4 s: sante pye bwa pwosesis, BrokenPipe, pò 6016, kondisyon koneksyon, ak rekòmanse pati a echwe
- Timoun yo te lanse ak CREATE_NO_WINDOW (pa gen fenèt konsol nwa); VBS anboche kòmanse ak otomatikman boot opsyonèl

## Kòmanse rapid

Rekòmande: telechaje [pach konplè ak modèl, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ekstrè deyò kondwi sistèm lan epi kouri `启动语音输入.bat`.
Peze **Ctrl+Space** nan nenpòt ki jaden opinyon yo kòmanse anrejistreman, Lè sa a, peze ankò pou enpoze tèks la.
Patch manyèl: ekstrè v2.6 ofisyèl client.zip / server.zip ak modèl la SenseVoice, kouri `git apply patch.diff` nan rasin lan (oswa kopi `overlay/`), Lè sa a, kopi `scripts/` nan rasine enstale a.
Modèl chemen: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Rechèch

Windows ak ofisyèl v2.6 kliyan / sèvè plis SenseVoice-Small-ONNX modèl (~ 414 MB, telechaje soti nan lage upstream, pa enkli isit la).

## Nòt

- Modèl ak egzekutab yo pa nan repo sa a ⁇ sèlman patch sous ak script (yon kèk douzèn KB).
- Upgrades monte kouvri chanjman kouch ak mande pou re-patching; Ctrl + Espas se rezève, remape li nan `config_client.py` kout wout (egzanp F9, Alt + Q).

## Lisans & Kredi

Upstream HaujetZhao/CapsWriter-Offline se MIT; patch ak script isit la yo tou MIT ⁇ gade README.md.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

