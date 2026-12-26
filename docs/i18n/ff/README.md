[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Cellel tagdi ɓesngu Windows mawɗo/ autostart script for HaujetZhao/CapsWriter-Offline v2.6. O jeyta doololugo-CapsLock to talk bee ctrl+Space, o jeyta fuɗɗituki, windows console, signalji ɗi ɗon maaki e kuuɗe ɗe ɓe mbaawataa warugo.

## Feddeeji

- Ctrl+Space press-to-toggle e modifier real+key match; hakkilantaaki key naa'a fawta, nden plain Space naa'a hawti
- Ɗee koode fuɗɗam/ɓaawo ɓesngu ɗi ɓe waɗi nder code (koode ɗe ɓe yiɗi naa); ɗum addata no'o ɗon waɗana tan
- Motori default fuɗɗii to SenseVoice (ko ɓuri saffugo e ɓurgo ha CPU, taƴuki nder nder); modelle e protocol ɗon hawta
- Mawɗo ɗon ɗaɓɓita ko'e 4 s: ɓandu tagdi, BrokenPipe, port 6016, haala hawtaade, e fuɗɗugo jeewte moƴƴande
- Ɓiɓɓe fuɗɗii e CREATE_NO_WINDOW (ko walaa jaŋde console ɓaleeɓe); VBS fuɗɗugo ɓoygo e boot autostart

## Fedde fuɗɗam

Hino noddoto: downloada [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ƴettude yaasi ɓaawo ɓamgal sistem e jaɓɓude `启动语音输入.bat`.
Fuli **Ctrl+Space** nder fannu fuɗnaaki ngam fuɗɗugo jaaynde, nden boo fooli ɗiɗaɓu ngam hawtaade ɗemngal.
Wano taƴo: ƴettude v2.6 client.zip / server.zip e model SenseVoice, waɗugo `git apply patch.diff` nder root (ko copy `overlay/`), nden coppa `scripts/` to root installation.
laawol model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Kootol

Windows be client/server v2.6 official plus model SenseVoice-Small-ONNX (~ 414 MB, jaɓɓii diga ɓaawo release, hawtaayi ɗo).

## Nootaaji

- Models e executables naa nder repo ⁇ tan source patches e script (feewte doose KB).
- Ɓeydaaki ɓesngu fuɗɗam ɓeydata waylude jaayndeeji e ɓeydooji; Ctrl+Space ina jeyaa, ɓeydoo ɗum nder `config_client.py` wayla (misaalu F9, Alt+Q).

## License & Credits

HaujetZhao/CapsWriter-Offline ko MIT; patches e scriptji ɗo kadi MIT ⁇ yi'e README.md.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

