[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Wurtinol ɓesdugo aslu maccuɗo be jaawal Windows/autostart scriptji ngam HaujetZhao/CapsWriter-Offline v2.6. Waylitta hold-CapsLock-to-talk bee Ctrl+Space toggle, e ɗon laɓɓina fuɗɗam maɓɓol je wala, windowji console, kujeji je wala be kuuɗe je heɓataake.

## Feddeeji

- Ctrl+Space press-to-toggle be real modifier+key matching; joɗɗinugo key ɗon itta, e Plain Space wala batte
- Wattinol fuɗɗam/dammugo ko wurtini nder code (wala kujeji je mari haaje); silent je ɗon laara hauti be punctuation tan wala.
- Moottore default wayli haa SenseVoice (ko ɓuri jaawal e ko ɓuri laaɓugo ha CPU, punctuation nder-go'o); modelji be protocol je wala memama
- Supervisor ɗon laara kala 4 sec: hurgol lekki jahol, BrokenPipe, port 6016, larula kawtal, e fuɗɗitinan kujeji je wala
- Ɓikkon fuɗɗama be CREATE_NO_WINDOW (wala windowji console ɓale); VBS je ɗon suuɗa e optional boot autostart

## Fedde fuɗɗam

Lustini: download [full bundle with model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), wurtin ha yaasi drive sistem be huwugo `启动语音输入.bat`.
Maktel **Ctrl+Space** ha nder nokkuure nastol ngam fuɗɗugo windi, nden maɓɓel fahin ngam nastinugo bindol.
Jaɓɓorgo Dabare: itta official v2.6 client.zip / server.zip be SenseVoice model, jaɓ `git apply patch.diff` nder root (ko bo copy `overlay/`), nden copy `scripts/` ha root install.
Laawol misaalu: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Kootol

Windows be v2.6 official client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, wala nder ndu).

## Nootaaji

- Modelji be executable'en wala nder ɗo repo ⁇ patches e scriptji source tan (dozenji seɗɗa KB).
- Fartolji je ɗon ɓesda ɗon jaɓɓa boɗɗum be waylitolji e yiɗi ɓe ɗo waɗa habaru; Ctrl+Space ɗon mari, ɓe ɗo waɗana ɗum nder dabareeji laɓɓinol `config_client.py` (bana F9, Alt+Q).

## License & Credits

Upstream HaujetZhao/CapsWriter-Offline woni MIT; patches be scriptji ɗo'o bo'o ɗon nder MIT ⁇ laara README.md.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

