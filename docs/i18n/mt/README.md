[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Spazju toggle)

Garża tas-sors tal-klijent flimkien ma' skripts ta' superviżur/autostart tal-Windows għal HaujetZhao/CapsWriter-Offline v2.6. Jissostitwixxi hold-CapsLock-to-talk b'toggle Ctrl+Space, u jiffissa fallimenti mill-bidu mill-ġdid, twieqi tal-console, cues nieqsa u proċessi mhux irkuprati.

## Karatteristiċi

- Ctrl + Spazju press-to-toggle b'modifikatur reali + tqabbil taċ-ċavetta; iż-żamma taċ-ċavetta ma tikkanċellax, u l-Ispazju sempliċi ma jiġix affettwat
- Sintetizzati start/stop audio cues iġġenerat fil-kodiċi (l-ebda assi meħtieġa); silenzju tal-punteġġjatura biss ma jiddaħħalx
- Magna default qalbet għal SenseVoice (aktar veloċi u preċiża fuq CPU, punteġġjatura integrata); mudelli u protokoll mhux mittiefsa
- Is-superviżur jiċċekkja kull 4 s: jipproċessa s-saħħa tas-siġar, BrokenPipe, port 6016, stat tal-konnessjoni, u jerġa 'jibda l-parti falluta
- Tfal imnedija bi CREATE_NO_WINDOW (l-ebda twieqi tal-console iswed); istartjar VBS moħbi u awtostart tal-boot fakultattiv

## Bidu malajr

Rakkomandat: niżżel il-[pakkett sħiħ mal-mudell, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), estratt barra s-sewqan tas-sistema u ħaddem `启动语音输入.bat`.
Agħfas **Ctrl + Space** fi kwalunkwe qasam ta 'input biex tibda tirreġistra, imbagħad agħfas mill-ġdid biex daħħal it-test.
Garża manwali: estratt uffiċjali v2.6 client.zip / server.zip u l-mudell SenseVoice, mexxi `git apply patch.diff` fl-għerq (jew kopja `overlay/`), imbagħad kopja `scripts/` fl-għerq tal-installazzjoni.
Mogħdija tal-mudell: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Rekwiżiti

Windows b'klijent/server uffiċjali v2.6 flimkien ma' mudell SenseVoice-Small-ONNX (~ 414 MB, imniżżel minn rilaxxi upstream, mhux inkluż hawn).

## Noti

- Mudelli u eżekutibbli mhumiex f'dan ir-repo - irqajja u skripts tas-sors biss (ftit tużżani KB).
- Upstream upgrades jissostitwixxu bidliet overlay u jeħtieġu patching mill-ġdid; Ctrl+Spazju huwa riżervat, immappjah mill-ġdid fi shortcuts `config_client.py` (eż. F9, Alt+Q).

## Il-liċenzja u l-krediti

Upstream HaujetZhao/CapsWriter-Offline huwa MIT; garżi u skripts hawnhekk huma wkoll MIT — ara README.md.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

