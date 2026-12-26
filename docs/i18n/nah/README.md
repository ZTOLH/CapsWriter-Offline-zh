[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chīnamēca Edition (Ctrl+Space Tlatlāzquiliztli)

HaujetZhao/CapsWriter-Offline v2.6 ipan Windows patch + daemon/auto-start tlālācameliztli. 「CapsLock tlatlāliztli tlātōlli」 tlapatlāli 「Ctrl+Space ce tlahuīc tlapēhua, occepa tlamocuitlahuī」, restart, tlālticpac tlāliztli, ayac tlatzotzonlli auh tlācopa process tlamācehuiliztli tlālticpac.

## Tlālācictlōz

- Ctrl+Space tlapēhua / tlamocuitlahuī, real modifier+key tlatlāliztli; tlatlāliztli ayac tlatlācēni; Ctrl ayac space tlālticpac
- Tlapēhua / tlamocuitlahuī tlatzotzonlli code tlālticpac, audio amatl ayac; ayac tlatzotzonlli punctuation ayac tlapatlāli
- Default SenseVoice (CPU tlālticpac tlahuīc auh tlamācehuiliztli, punctuation), model/protocol ayac tlapatlāli
- Daemon 4 s ixquichca process tree, BrokenPipe, port 6016 auh tlatlāliztli tlachīcahuī, tlahtlāz occepa tlapēhua
- Subprocess CREATE_NO_WINDOW, tlālticpac ayac; vbs tlālticpac tlāliztli + auto-start tlacēliliztli

## Tlapēhualiztli Tlahuīc

[Model shoho mōztlāliztli (553 MB)](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) xictlāltili, system disk tlālticpac xictlāzquili auh `启动语音输入.bat` ome tlahuīc xictlāmaztlāli.
Ixquich tlaquiliztli tlālticpac **Ctrl+Space** xictlāmaztlāli tlātōlli, occepa xictlāmaztlāli tlatlāzquili.
Mācehuiliztli patch: v2.6 client.zip / server.zip auh SenseVoice model, root `patch.diff` xictlālili auh `git apply patch.diff` (ba `overlay/` copy), `scripts/` root xictlāzquili.
Model tlāliztli: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Tlanēquiliztli

Windows; official v2.6 client + server auh SenseVoice-Small-ONNX (~414 MB, upstream release, ini amatl tlālticpac ayac).

## Tlālācictlāliztli

- Model auh exe ini tlālticpac ayac, only patch auh tlālācameliztli (mācuīlli KB).
- Upstream client tlapatlāliztli overlay tlapīz, occepa xictlapachīhua; Ctrl+Space tlatlāliztli hole config_client.py shortcuts tlapatlāli (F9, Alt+Q...).

## Tlācēliliztli auh Tlāzcāliztli

Upstream HaujetZhao/CapsWriter-Offline MIT; patch auh script MIT, README.md xictlachiya.

---

Tlāhuel tlamatiliztli, tlapictli auh mōztlapōhuiliztli, xictlachiya: [Mērōtlāca Chīnamēca README](../../../README.md)

