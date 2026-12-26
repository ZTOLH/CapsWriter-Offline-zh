[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Edizzjoni msaħħa Ċiniża (Ctrl+Space toggle)

Il- client source patch flimkien ma' Windows supervisor/autostart scripts għal HaujetZhao/CapsWriter-Offline v2.6. Issib hold-CapsLock-to-talk b'Ctrl+Space toggle, u jirranġa fallimenti ta' restart, finestrejn tal-konsola, sinjali mingħajru u proċessi mhux irkuprati.

## Karatteristiċi

- Ctrl+Space press-to-toggle ma' modifier+key reali li jaqblu; il-qtugħ tal-klawż ma jnixxix, u Spazju sempliċi mhux affettwat
- Signali awdjoċi sintetizzati tal-bidu/tmiem iġġenerati fil-kodiċi (mhux hemm bżonn ta' assi); ma jiddaħħalx silenzi b'puntatura biss
- Il-magna ta' default imqabbla għal SenseVoice (aktar mgħaġġla u aktar preċiża fuq il-CPU, punctuation mibnija); mudelli u protokoll mhux immiss
- Superviżur jivverifika kull 4 s: is-saħħa tal-għamla tal-proċess, BrokenPipe, port 6016, l-istat ta' konnessjoni, u jerġa' jibda l-parti fallita
- Tfal li jitnieda b'CREATE_NO_WINDOW (ebda finera tal-konsola iswed); VBS imħabbsa tniedi u otomatika tniedi ta ' boot opzzjonali

## Bidu malajr

Rakkomandat: tniżżel il-[bundlu sħiħ mal-mudell, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), estratt barra d-drive tas-sistema u tmexxi `启动语音输入.bat`.
Ippubblika l-istampa ta' wara li tkun qed tagħmel dan.
Patch manwali: estratta l- v2.6 uffiċjali client.zip / server.zip u l-mudell SenseVoice, tmexxi `git apply patch.diff` fil-għeruq (jew ikkopja `overlay/`), imbagħad tikkopja ZTF2Z għall-għeruqa installazzjoni.
Modell ta' passi: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Rekwiżiti

Windows b'klijent/server uffiċjali v2.6 flimkien ma' modelu SenseVoice-Small-ONNX (~414 MB, tniżżel minn rilazzjonijiet upstream, mhux inkluż hawn).

## Noti

- Modelli u eżegwibbli mhumiex f'dan repo ⁇ biss patches sorsi u skripti (xi ftit għexieren ta ' KB).
- L-aġġornamenti ta' qabel jikteb fuq il-bidliet tal-overlay u jeħtieġu li jerġgħu jiġu mmattizzati; Ctrl+Space huwa riżervat, ir-rimapja tiegħu fil-qtugħ ta' `config_client.py` (eż. F9, Alt+Q).

## Il-liċenzja u l-krediti

Upstream HaujetZhao/CapsWriter-Offline huwa MIT; patches u skripti hawn huma wkoll MIT ⁇ ara README.md.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

