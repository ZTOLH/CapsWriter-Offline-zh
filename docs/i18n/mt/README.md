[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edizzjoni mtejba Ċiniża (Ctrl+Spazju toggle)

Parċa tas-sors tal-klijent flimkien ma 'skripti ta' superviżur/awto-start tal-Windows għal HaujetZhao/CapsWriter-Offline v2.6. Jissostitwixxi hold-CapsLock-to-talk b'tqabbil Ctrl+Space, u jiffissa fallimenti ta 'ristart, twieqi tal-konsola, indikazzjonijiet nieqsa u proċessi mhux irkuprati.

## Karatteristiċi

- Ctrl + Spazju press-to-toggle ma ' modifikatur reali + key taqbel; iżommu l-buttuna ma tikkanċellax, u Plain Spazju huwa mhux affettwat
- Sempliċiment, l-awdjo ta' start/stop ġenerat fil-kodiċi (l-ebda assi meħtieġa); is-silenzju tal-puntwazzjoni biss ma jiddaħħalx
- Il-magna predefinita mibdula għal SenseVoice (aktar mgħaġġla u aktar preċiża fuq CPU, punteġġjar inkorporat); il-mudelli u l-protokoll mhux milquta
- Is-superviżur jiċċekkja kull 4 s: is-saħħa tas-siġra tal-proċess, BrokenPipe, il-port 6016, l-istat tal-konnessjoni, u jerġa ' jibda l-parti li naqset
- Tfal imnedija b' CREATE_NO_WINDOW (l- ebda twieqi tal- konsola sewda); bidu VBS moħbi u boot autostart fakultattiv

## Bidu malajr

Irrakkomandat: niżżel il- [pakkett sħiħ bil-mudell, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), neħħi barra mill-unità tas-sistema u tmexxi `启动语音输入.bat`.
Agħfas **Ctrl+Space** fi kwalunkwe kamp ta' input biex tibda tirrekordja, imbagħad agħfas mill-ġdid biex tiddaħħal it-test.
Parċa manwali: estrazzjoni uffiċjali v2.6 client.zip / server.zip u l-mudell SenseVoice, tmexxi `git apply patch.diff` fil-għerq (jew ikkopja `overlay/`), imbagħad ikkopja zTP2Z għar-riġel tal-installazzjoni.
It-triq tal-mudell: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Rekwiżiti

Windows b'klient/server uffiċjali v2.6 flimkien mal-mudell SenseVoice-Small-ONNX (~414 MB, imniżżel minn rilaxx upstream, mhux inkluż hawn).

## Noti

- Il-mudelli u l-eżegwibbli mhumiex f'dan ir-repo ⁇ biss il-patches tas-sors u l-iskripti (ftit għexieren ta ' KB).
- L-aġġornamenti upstream jissostitwixxu l-bidliet ta' overlay u jeħtieġu li jerġgħu jiġu rpattizzati; Ctrl+Space huwa riżervat, immappawh mill-ġdid fil-konnessjonijiet `config_client.py` (eż. F9, Alt+Q).

## Il-liċenzja u l-krediti

Upstream HaujetZhao/CapsWriter-Offline huwa MIT; patches u skripts hawn huma wkoll MIT ⁇ ara README.md.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

