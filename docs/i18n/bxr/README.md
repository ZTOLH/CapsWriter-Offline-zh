[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Хитад үргэн хуви (Ctrl+Space toggle)

Client-Source-Patch болон Windows Supervisor/Autostart Scripts for HaujetZhao/CapsWriter-Offline v2.6. hold-CapsLock-to-talk Ctrl+Space toggle-тай залгадаг, ба дахин эхилхэгүй болоходо, консолын тэнгэринүүдтэ, һүрөөгүй түлэбүүдтэй болон сэргэгдөөгүй үйлэлнүүдтэ зохиджодог.

## Түнхэнэй

- Ctrl+Space дабаха-биш тогорхойтой болоходо, үнэндээ модификатор+томоотой; түүрээн бариха болодоггүй, харин Spaceнь нөлөөлөөд байдаггүй
- Synthesized start/stop audio cues generated in code (no assets needed); punctuation-only silence is not inserted
- Үхибүүнэй горимой мотор SenseVoice руу шилжүүлэгдээ (удалшаатай ба CPU-да үнэншэлтэй, оршуулгын тэмдэгүүд); загварууд болон протоколнууд хараагүй байна
- Supervisor 4 с-hаа нэгэтэ шалгана: process tree health, BrokenPipe, port 6016, connection state, and restarts the failed part
- Үльгэрүүд CREATE_NO_WINDOW-тай эхилхэ (хар консолын тэнгэринүүд үгы); VBS залажа эхилээ ба сонгогдоогүй автозапускай залгадаг

## Шэнэхээн

Залуушуулда: татажа абаарай [тоон бундель, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), системын дискэнһээ гаргаад, `启动语音输入.bat`-ые хүдэлгөө.
**Ctrl+SpaceZTPBz түүжэ, ямаршье оруулга газарта бэшэхэ эхилхын тулада, дабаад дахин төөрэнгүй текст оруулахын түлөө.
2013 онһоо хойшо: 6-н жэлэй туршада (2009 он болотор) - 47,5 сая түхэригэй мүнгэнэй дэмжэлгэтэй «Спутни `git apply patch.diff` к» телекомпаниин болон «Росте `overlay/` леком» корпорациин х `scripts/` оорондо байгуулагдаһан гэрээнүүд.
Модельна талмай: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Бүтэгдэл

Windows 2.6 client/server болон SenseVoice-Small-ONNX (~414 MB, татагдаһан upstream releases, эндэ ороһонгүй).

## Номууд

- Модель болон хэрэглүүлдэг зүйлнүүд энэ репо-до үгы — зөвхөн эхын софтэ ба скриптүүд (нэгшэ хэдэн дусаан KB).
- Upstream upgrades overwrite overlay changes and require re-patching; Ctrl+Space is reserved, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Лиценз ба шагналнууд

Upstream HaujetZhao/CapsWriter-Offline is MIT; patches and scripts here are also MIT — see README.md.

---

Тоон баримтанууд, зурагууд болон бусад дэлгэрэнгы мэдээнүүдые харахада, үзэхэ хэрэгтэй [Түнхэн уянгаталан бэшэһэн хятад README](../../../README.md)

