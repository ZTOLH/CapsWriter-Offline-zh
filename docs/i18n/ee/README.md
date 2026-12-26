[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch kple Windows supervisor/autostart scriptwo na HaujetZhao/CapsWriter-Offline v2.6. Etsɔ Ctrl+Space trɔna ɖe Hold-CapsLock-to-talk ŋu, eye wòɖɔa nu siwo gblẽ le ɖoɖowɔwɔ ƒe mɔ̃ dzi, akɔɖodzikpɔla me fesrewo, dzesi siwo womekpɔ gbɔ o kple dɔwɔwɔ siwo womeɖe o la ɖo.

## Nɔnɔmeawo

- Ctrl+Space Press-to-toggle kple nyateƒe trɔ̃ɖigbalẽvi+gbeƒogbe; ne èlé ʋɔ la, màɖe asi le eŋu o, eye teƒe si me mele o la mekpɔ ŋusẽ ɖe edzi o
- Wodoa gbeɖegbeɖe ƒe dzesi siwo wotsɔ wɔ ɖoɖowo (siwo mehiã na ŋusẽ aɖeke o); womenaa nuƒoƒo le afi si wodea dzesi ɖo la ko o
- Wotsɔ mɔ̃ si dzi woda asi ɖo la yi SenseVoice (si le kplamatsɛ eye wòle pɛpɛpɛ wu, nuŋɔŋlɔdzesi si wowɔ ɖe eme); modɛl kple ɖoɖowɔɖia meɖo kpe edzi o
- Kpɔla kpɔa nu sia nu si dzɔ la gbɔ le sekɛnd ene ɖesiaɖe me: dɔwɔɖui ƒe ati ƒe lãmesẽ, BrokenPipe, mɔ̃ 6016, kadodo ƒe nɔnɔme, eye wògaɖoa akpa si gblẽ la ɖe megbe
- Ðeviwo do go kple CREATE_NO_WINDOW (amedzroɖuiwo ƒe fesre aɖeke mele eme o); VBS-ɖoƒonu si me womexe o kple afɔɖeɖe si dzi woazãna le mɔa dzi la

## Dze egɔme kaba

Nu si wòle be nàwɔ: Da [nu siwo katã le nu me kple kpɔɖeŋu, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip la ɖi, nàɖe wo ɖa le sisimenuŋusẽfianu la gbɔ eye nàtsɔ `启动语音输入.bat` adze edzi.
Ne èdi be yeadze egɔme ŋlɔm la, te **Ctrl+Space** ɖe nuɖuxi ɖesiaɖe me, eye nàte eŋu ake atsɔ ade nuŋlɔɖia.
Asinuŋɔŋlɔgbalẽ: ɖe client.zip / server.zip ƒe version 2.6 si nye asinuŋɔŋlɔdzesi la kple SenseVoice ƒe kpɔɖeŋua, do `git apply patch.diff` le ke me (alo kɔ `overlay/`), eye nàɖe `scripts/` ɖe ke me.
Mɔ si dzi míato la nye `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ele be woawɔ nu

Windows si me client/server version 2.6 kple SenseVoice-Small-ONNX ƒe kpɔɖeŋu (~ 414 MB, siwo wofɔ tso ŋgɔgbemenuwo me la mele eme o).

## Ŋɔŋlɔwo

- Nu siwo wotsɔ wɔa dɔ le nu siawo me la menye mɔ̃wo kple nuŋɔŋlɔdzesi siwo dzi woato (GB akpe ʋɛ aɖewo) koe le repo sia me o.
- Ne wowɔ ŋgɔgbededewo la, woŋlɔa nu siwo trɔna ɖe edzi la ɖe edzi eye wodea ŋugble tso eŋu; Ctrl+Space nye teƒe si wolɔ̃na be woaɖo ta `config_client.py`-toƒe kpuiwo me (le kpɔɖeŋu me F9, Alt+Q).

## Mɔɖeɖe & Gaɖenɔnɔ

HaujetZhao/CapsWriter-Offline nye MIT; patches kple script siwo le afi sia hã nye MIT ⁇ kpɔ README.md.

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

