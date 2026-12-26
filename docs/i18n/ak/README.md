[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Ɛde Ctrl+Space toggle na ɛsiesie Hold-CapsLock-to-talk, na ɛsiesie restart faakoɔ, console windows, ɛnkyerɛw a ɛreyɛ ayera ne nnwuma a wɔnnyae.

## Nneɛma a ɛwɔ hɔ

- Ctrl+Space-to-toggle ne modifier+key a edi mu; key no a wɔkura no ntwe, na plain Space nni hɔ a ɛhaw
- Nkyerεkyerεmu a εma kwan ma wͻnfa kasa no di dwuma wɔ kasa mu (nhyε nnfasoɔ biara); nkrataa a εma nsεm nkutoo no, ɛnka ho
- Default engine switched to SenseVoice (a ɛreyɛ ntɛm na ɛyɛ pɛpɛɛpɛ wɔ CPU, ponctuation a ɛwɔ mu); nnwom ne protocol nkekae
- Ɔhwɛfoɔ no hwɛ 4 biara: process tree health, BrokenPipe, port 6016, connection state, na ɔsan bɔ faako a ɛtɔ
- Mmofra a wɔde CREATE_NO_WINDOW (nso nnwom nkontaabo mfɛnsere) adi dwuma; VBS start a ahinta ne boot auto-start a wɔpaw no

## Ahyɛase a Ɛtwa Ntɛm

Nkɔmmɔ: twe [fa mfoni no nyinaa, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), yi firi system drive no akyi na kɔyɛ `启动语音输入.bat`.
Dato **Ctrl+Space** wɔ input field biara mu de bɛhyɛ aseɛ akyerɛw, na afei dato bio de akɔto text no.
Nnamfo patch: twe official v2.6 client.zip / server.zip ne SenseVoice model no, di `git apply patch.diff` wɔ ntini mu (anaa kɔtwa `overlay/`), na kɔtwe `scripts/` kɔfa to root.
Nhyehyεe kwan: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Nsεm a wɔde di dwuma

Windows a ɛwɔ Client/Server version 2.6 ne SenseVoice-Small-ONNX (~414 MB, wɔato afi upstream releases mu, ɛnka ho wɔ ha).

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Nhwɛso ne nsɛm a wɔde di dwuma no nni repo yi mu ⁇ nsԑmpattoo ne nkyerɛwee nko (nkrankakra kb).
- Upstream upgrade no di nsɛm a wɔasesa wɔ so na ɛhia sɛ wɔsan twe ho; Ctrl+Space yɛ baabi a wɔde sie, fa toto ho bio wɔ `config_client.py` abrɛseɛ (sɛ nhwɛsoɔ F9, Alt+Q).

## Adwumayɛ ho agyinatuo ne nkontaabu

Upstream HaujetZhao/CapsWriter-Offline yɛ MIT; patches ne script wɔ ha nso yɛ MIT ⁇ hwɛ README.md.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

