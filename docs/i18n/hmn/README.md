[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Cov ntaub ntawv los ntawm cov neeg siv thiab Windows tus saib xyuas/autostart scripts rau HaujetZhao / CapsWriter-Offline v2.6. Replaces hold-CapsLock-to-talk nrog Ctrl + Space toggle, thiab fixes restart failures, console windows, missing cues and unrecovered processes.

## Cov yam ntxwv

- Ctrl+Space nias-rau-toggle nrog tus hloov +key matching; tuav lub khawm tsis tshem tawm, thiab Space yog plain tsis cuam tshuam
- Synthesized pib/nres audio cues tsim hauv cov code (tsis muaj khoom siv xav tau); tsuas yog qhov chaw nres tsis muab tso rau
- Default engine hloov mus rau SenseVoice (nyob ceev dua thiab ntau tshaj qhov tseeb ntawm CPU, built-in punctuation); cov qauv thiab protocol tsis tau kov
- Tus saib xyuas yuav kuaj txhua 4 s: kev noj qab haus huv ntawm cov ntoo, BrokenPipe, port 6016, lub tebchaws txuas thiab rov pib dua qhov tsis ua haujlwm
- Cov menyuam tau pib nrog CREATE_NO_WINDOW (tsis muaj cov qhov rais console dub); VBS startup hidden thiab boot autostart optional

## Ntxiv mus

Nco ntsoov: rub tawm [lub bundle tag nrho nrog tus qauv, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), extract sab nraud ntawm lub system tsav thiab khiav `启动语音输入.bat`.
Press **Ctrl+SpaceZTPBz nyob rau hauv ib qho input field kom pib recording, ces nias dua los tso cov ntawv.
Manual patch: extract official v2.6 client.zip / server.zip thiab lub SenseVoice qau `git apply patch.diff` v, khiav hauv root (lo `overlay/` s yog copy ), ces `scripts/` copy ZPT2Z rau nruab root.
Model txoj kev: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Cov kev xav tau

Windows nrog tus neeg siv/server v2.6 thiab SenseVoice-Small-ONNX (~414 MB, tau rub tawm los ntawm cov ntawv tso cai ua ntej, tsis suav hauv no).

## Nqe

- Cov qauv thiab cov ntawv ua haujlwm tsis muaj nyob hauv qhov chaw khaws cia no — tsuas yog cov ntaub ntawv los ntawm kev kho kom zoo nkauj thiab cov lus sau (ib co txhiab KB).
- Upstream upgrades overwrite overlay hloov thiab xav tau re-patching; Ctrl + Space yog reserved, remap nws hauv `config_client.py` shortcuts (xws li F9, Alt + Q).

## Daim ntawv tso cai & Credits

HaujetZhao/CapsWriter-Offline yog MIT; cov ntawv kho thiab cov lus sau nyob ntawm no kuj yog MIT — saib README.md.

---

Rau ntau yam ntxiv, screenshots thiab tag nrho cov ntaub ntawv, saib [Full Simplified Chinese README](../../../README.md)

