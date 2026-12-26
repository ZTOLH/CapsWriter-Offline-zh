[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Zzit-nyi Edition (Ctrl+Space Ngagge)

HaujetZhao/CapsWriter-Offline v2.6 gge Windows patch + daemon/auto-start. 「CapsLock zza ngagge」 pat 「Ctrl+Space zzyx, oz zo」, restart, window gga, ap-shy, ap-ex process gge.

## Sse-zhybbu

- Ctrl+Space zzyx/zo, modifier+key ndo; zza ap-ndza; Ctrl ap-ho space ndo
- Zzyx/zo shy code gge bbu, audio file ap-ho; shy ap-ho punctuation ap-zo
- Default SenseVoice (CPU gge la, punctuation), model/protocol ap-pat
- Daemon 4 s gge process tree, BrokenPipe, port 6016, connection ndo; ap-ex gge oz zzyx
- Subprocess CREATE_NO_WINDOW, window gga ap-ho; vbs gge auto-start

## Hxep-zzit ap-zyx

[Model shoho lox (553 MB)](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) lox, system disk ap-ke, `启动语音输入.bat` nyip box zo.
Tso zzit-ke gge **Ctrl+Space** zo ngagge, oz zo bbu-ke.
Patch bbu: v2.6 client.zip / server.zip gge SenseVoice model, root `patch.diff` ke, `git apply patch.diff` (ba `overlay/` copy), `scripts/` root ke.
Model ke: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Ap-dzu sse

Windows; v2.6 client + server gge SenseVoice-Small-ONNX (~414 MB, upstream release, ii repo gge ap-ho).

## Zzit-mo

- Model gge exe ii ap-ho, patch gge script zza (KB).
- Upstream client pat overlay ap-ke, oz patch; Ctrl+Space zza gge config_client.py shortcuts pat (F9, Alt+Q...).

## Bbu-la gge ndo

Upstream HaujetZhao/CapsWriter-Offline MIT; patch gge script MIT, README.md hxep.

---

Bahu zzit-mo, ap-zo lox gge zzit-hmo, hxep: [Nuosu-ndza Zzit-hmo README](../../../README.md)

