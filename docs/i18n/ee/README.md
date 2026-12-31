[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Axɔdzedze)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Eɖɔli hold-CapsLock-to-talk kple Ctrl+Space toggle, eye eɖɔa restart failures, console windows, missing cues and unrecovered processes ɖo.

## Nɔnɔmeawo

- Ctrl+Axɔ-ƒonɔamesi-ta-to-toggle kple modifier+key matching; key dzi nɔnɔ meɖea asi le eŋu o, eye Aƒe ƒe akpa si mele eme o la hã metoa edzi o
- Wowɔ nya siwo fia be woadze egɔme/adzudzɔ la le mɔ̃ dzi (wohiã nu bubuwo o); wometsɔ nya si fiaa nuŋɔŋlɔawo ko la kpe ɖe eŋu o
- Mɔ̃ si le mɔ̃a dzi la trɔ zu SenseVoice (e nye esi de ŋgɔ wu eye wòsɔ nyuie wu le CPU, kple nuŋɔŋlɔdzesi siwo le eme); womete ŋu kpɔ modelawo kple ɖoɖowɔɖi siwo li la o
- Dzɔla la léa ŋku ɖe nu sia ŋu le sekɛnd 4 ɖesiaɖe me: dɔwɔna ƒe ati ƒe nɔnɔme, BrokenPipe, port 6016, kadodo ƒe nɔnɔme, eye wògadzea akpa si gblẽ la gɔme
- Ðeviwo dze egɔme kple CREATE_NO_WINDOW (dzidzɔƒe yibɔwo mele console windows o); VBS ƒe gɔmedzedze si le ɣaɣla kple boot autostart tiatia

## Dze egɔme kaba

Akɔfa: download the [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ɖe wo le system drive la me eye nàtsɔ `启动语音输入.bat` awɔ dɔe.
Zi **Ctrl+Space** dzi le nuŋɔŋlɔ ƒe akpa ɖesiaɖe me be nàdze nuŋlɔɖi gɔme, eye gaƒo edzi ake ne nàde ŋɔŋlɔa.
Asinuŋɔŋlɔgbalẽ: ɖe client.zip / server.zip ƒe version 2.6 si nye asinuŋɔŋlɔdzesi la kple SenseVoice ƒe kpɔɖeŋua, do `git apply patch.diff` le ke me (alo kɔ `overlay/`), eye nàɖe `scripts/` ɖe ke me.
Mɔ si dzi woato awɔ ɖoɖo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ele be woawɔ nu

Windows kple v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Ŋɔŋlɔwo

- Nu siwo wotsɔ wɔa dɔ le nu siawo me la menye mɔ̃wo kple nuŋɔŋlɔdzesi siwo dzi woato (GB akpe ʋɛ aɖewo) koe le repo sia me o.
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space nye esi wodzra ɖo ɖi, woɖɔe ɖo le `config_client.py` shortcuts (le kpɔɖeŋu me F9, Alt+Q).

## Mɔɖeɖe & Gaɖenɔnɔ

Dzigbe HaugetZhao/CapsWriter-Offline nye MIT; patches kple scripts le afisia hã nye MIT — kpɔ README.md.

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

