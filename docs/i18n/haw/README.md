[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Simplified Edition (Ctrl+Space toggle)

Ka mea hoʻohana kumu patch a me nā hua'ōlelo o ka luna / autostart no HaujetZhao / CapsWriter-Offline v2.6. Hoʻololi i ke kauoha-CapsLock-e kamaʻilio me kahi Ctrl + Space toggle, a hoʻoponopono i nā hōʻeha hou ʻana, console windows, cues haʻalele a me ka hana unrecoverable.

## Nā Hiʻohiʻona

- Ctrl+Space kaomi-e hoʻololi me ke kūlike o nā mea hoʻoponopono+key; ʻaʻole e kāohi ana i ka kī, a ʻa'ole ia e hana i ka Space
- Hoʻoulu ʻia nā mea hoʻolaha leo hoʻomaka/hoʻopau i loko o ka kāleka (ʻaʻole pono nā waiwai); ʻaʻohe hoʻokomo ʻana i ke kūleʻa-nāna wale nō
- Ka mea hoʻoili default i ka SenseVoice (hoʻonui a pololei aku ma CPU, hōʻailona i loko); nā kāleka a me ka protocol untouched
- Ka nānā ʻana o ka luna i kēlā me kēia 4 s: ka olakinoʻano, BrokenPipe, port 6016, ke kūlana pilina a hoʻomaka hou i ka hapa hewa
- Hoʻomaka nā keiki me CREATE_NO_WINDOW (ʻaʻohe puka aniani console dull); hoʻouka VBS hōʻino a me ka hoʻomaka ʻana i ke kauoha koho

## Ka hoʻomaka wikiwiki

Hoʻohiki: e hoʻoiho i ka [hoʻohui piha me ka hōʻailona, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), e lawe mai ma waho o ka drive system a holo `启动语音输入.bat`.
Paʻi **Ctrl+SpaceZTPBz i kekahi papa inoa ho'āʻo e ho'omaka ai i ka hōʻike, a laila paʻi hou e kāpili i ke kākau.
Pahu Manual: extract v2.6 client.zip / server.zip a me ka hoʻolālā SenseVoice, e hol `git apply patch.diff` o i ka ʻōpū (a i ʻole k `overlay/` ope ), a laila ko `scripts/` pe ZPT2Z i ke kumu hoʻouka.
Kaʻao hōʻailona: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Nā pono

Windows me ka mea kūʻai / server v2.6 a me SenseVoice-Small-ONNX (~ 414 MB, i hoʻouna ʻia mai nā hōʻike upstream, ʻaʻole i komo ma aneʻi).

## Nā Mana

- ʻAʻole nā ​​moʻo a me nā hoʻokō i kēia repo - wale nō nā pāpale kumu a me ka script (he mau haneli KB).
- Upstream hoʻomaikaʻi e kākau i nā loli overlay a pono hou-patching; Ctrl + Space ua mālama ʻia, remap ia ma `config_client.py` shortcuts (e like me F9, Alt + Q).

## Kaʻana like & Credits

ʻO ka hauʻoli HaujetZhao/CapsWriter-Offline he MIT; nā pāpale a me nā scripts ma aneʻi he MIT hoʻi — e nānā i README.md.

---

No nā kiko'ī hou aʻe, screenshots a me ka palapala piha, e nānā i [Full Chinese hoʻohālike README](../../../README.md)

