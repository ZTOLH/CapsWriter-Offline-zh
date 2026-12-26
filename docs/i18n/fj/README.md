[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Na client source patch plus na Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. E sosomitaka na taura-CapsLock-to-talk ena dua na Ctrl+Space switching, ka vakavinakataka na cala ni restart, katubaleka ni console, yali tiko na ivakatakilakila kei na kena sega ni taleitaki na veigagadre.

## iTuvatuva

- Ctrl+Space press-to-toggle kei na kena veisemati na modifier+key; sega ni bokoci na taurivaka na ki, ka sega ni tara na vanua
- Na kena vakacurumi na ivakatakilakila ni vakatekivu/vakavalagi e caka ena ivolanikalou (sega ni gadrevi na iyaya); sega ni vakamatatataki na vosa lala
- Na enjinia e sega ni vakayagataki ena SenseVoice (na totolo ka donu cake ena CPU, na kena vakacurumi na matavosa); e sega ni vakaleqai na modules kei na protocol
- E dau dikeva na dauniveilawa e veivagauna: na ituvaki ni kau, BrokenPipe, port 6016, ituvaki ni kena sema, qai restart na tiki cala
- Era sa tekivu na gone ena CREATE_NO_WINDOW (sega ni dua na katubaleka ni console loaloa); VBS vuni start kei na kena boot autostart

## Tekivu totolo

E vakatututaki: lavetaka na [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), kauta tani mai na draiva ni ivakarau qai cicivaka na `启动语音输入.bat`.
Tabaka na **Ctrl+Space** ena vanua ni curu me tekivu kina na kena volai, qai tabaka tale me vakadavori kina na itukutuku.
Na patch ni liga: lavetaka na v2.6 client.zip / server.zip kei na ivakaraitaki ni SenseVoice, ciciva na `git apply patch.diff` ena vuanikau (se lavetaka na `overlay/`), qai lavetaka na zTP2Z ki na vuanikaua ni vakadodonutaki.
Na gaunisala ni vakatakarakara: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Na ka e gadrevi

Na Windows kei na v2.6 vakailesilesi/server vaka kina na SenseVoice-Small-ONNX (~414 MB, lavetaki mai na kena i vakatagedegede ni toso, e sega ni okati eke).

## iVakamacala

- Na ivakaraitaki kei na executables e sega ni tiko ena repo oqo ⁇ ga na ivurevure ni patches kei na script (e vica na tini na KB).
- Na vakavinakataki ni toso e dau overwritten na veisau ni overlay ka gadrevi kina na patching tale; Ctrl+Space sa maroroi, re-mapped ena shortcuts `config_client.py` (me kena ivakaraitaki F9, Alt+Q).

## Laivani & iTaukei

Upstream HaujetZhao/CapsWriter-Offline e MIT; patches kei na script eke era talega MIT ⁇ raica README.md.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

