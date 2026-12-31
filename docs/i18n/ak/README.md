[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Ɛde Ctrl+Space yɛ adwuma de si hold-CapsLock-to-talk ananmu, na ɛsan di restart failures, console windows, missing cues ne unrecovered processes.

## Nneɛma a ɛwɔ hɔ

- Ctrl+Space-to-toggle with real modifier+key matching; key no a w'atwe no nsiw kwan, na Plain Space no nso nka ho
- Synthesized start/stop audio cues generated in code (no assets needed); no punctuation-only silence is inserted
- Default engine a wɔsakyera no kɔ SenseVoice (neɛ ɛyɛ ntɛm na ɛkyere adwene wɔ CPU, built-in nsensanee mu); models ne protocol a wɔnkaa ho
- Supervisor hwɛ 4 s biara: process tree health, BrokenPipe, port 6016, connection state, na restarts ɔfã a anyɛ yie no
- Mmofra a wɔde CREATE_NO_WINDOW (a wonhyehyɛ console windows) adi dwuma; wɔkora VBS ase ne optional boot autostart

## Ahyɛase a Ɛtwa Ntɛm

Ahyεase: twe [nkrataafa a εma no nyinaa ne nea yεde asεm no, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip, twe fi system drive no mu na fa `启动语音输入.bat` di dwuma.
Hyɛ **Ctrl+Space** wɔ baabi biara a wobɛkyerɛ mu na ama woatumi ahyɛ aseɛ akyerɛw, na afei hyɛ bio de kyerɛ nsɛm no ase.
Manual patch: twe official v2.6 client.zip / server.zip ne SenseVoice model no, run `git apply patch.diff` wɔ root (anaa copy `overlay/`), na afei fa `scripts/` kɔ install root mu.
Model path: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Nsεm a wɔde di dwuma

Windows a ne official v2.6 client/server plus SenseVoice-Small-ONNX model (~414 MB, downloaded from upstream releases, not included here).

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Models ne executables nni saa repo yi mu — source patches ne scripts nkutoo (KB dumien kakraa bi).
- Upstream upgrades overwrite overlay changes na ɛhia sɛ wɔsan yɛ patching; Ctrl+Space no yɛ reserved, reset it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Adwumayɛ ho agyinatuo ne nkontaabu

Upstream HaugetZhao/CapsWriter-Offline ne MIT; patches ne scripts a ɛwɔ ha nso yɛ MIT — hwɛ README.md.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

