[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline na kena itabataba vakavinakataki ni vosa Vakajaina (Ctrl+Space toggle)

Na parasa ni ivurevure ni client plus na Windows vakaitutu/autostart scripts me baleta na HaujetZhao/CapsWriter-Offline v2.6. Replaces hold-CapsLock-to-talk with a Ctrl+Space toggle, and fixes restart failures, console windows, missing cues and unrecovered processes.

## iTuvatuva

- Ctrl+Space press-to-toggle with real modifier+key matching; tiko na idola e sega ni bokoca, ka sega ni tarai tu na vanua
- Synthesized tekivu/tauyavu na ivakatakilakila ni domo e tauyavutaki ena nabavuni (sega ni gadrevi na iyautaukeni); sega ni vakatikori tu na galu-vakacavara ga
- Na idini ni Default sa veisau ki na SenseVoice (sa totolo ka donu cake ena CPU, tara-e loma na itutu); ivakaraitaki kei na itikotiko ni sega ni tara
- Na i liuliu ni jeke 4 s: na bulabula ni kau ni iwalewale, BrokenPipe, 6016 ni katubaleka, ituvaki ni isema, ka tekivu tale na tiki sega ni cakacaka
- Gone tavoci vata kei na CREATE_NO_WINDOW (sega ni dua na katubaleka ni console loaloa); vunitaki VBS startup and optional boot autostart

## Tekivu totolo

Vakatututaki: lavetaka na [full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), kauta tani mai na draiva ni ivakarau ka cicivaka na `启动语音输入.bat`.
Tabaka na **Ctrl+Space** ena dua na vanua ni curu mo tekivu katoni, qai tabaka tale me vakacurumi kina na itukutuku.
Na patch ni liga: lavetaka na v2.6 client.zip / server.zip kei na ivakaraitaki ni SenseVoice, ciciva na en `git apply patch.diff` a vuanikau (se lavetaka na ), q `overlay/` ai lavetaka na zTP2Z `scripts/` ki na vuanikaua ni vakadodonutaki.
Na sala ni ivakaraitaki: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Na ka e gadrevi

Windows vata kei na v2.6 vakailesilesi client/server plus SenseVoice-Lalai-ONNX ivakaraitaki (~414 MB, lavetaki mai upstream releases, sega ni okati eke).

## iVakamacala

- Na ivakaraitaki kei na executables e sega ni tiko ena repo oqo walega na ivurevure patches kei na scripts (e vica na drau na KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (eg F9, Alt+Q). Na vakavoui ni mua e na veisautaka na veisau ni overlay ka gadrevi kina na kena vakavinakataki tale.

## Laivani & iTaukei

Upstream HaujetZhao/CapsWriter-Offline e MIT; patches kei na scripts eke era talega MIT raica na README.md.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

