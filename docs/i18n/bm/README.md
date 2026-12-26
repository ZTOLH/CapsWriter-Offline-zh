[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch ni Windows supervisor/autostart script for HaujetZhao/CapsWriter-Offline v2.6. O bɛ hold-CapsLock-to-talk sigi sen kan Ctrl+Space toggle fɛ, ka segin baara kɛcogo yɛlɛmabaliw, konsoli finɛtiriw, siginikɛlaw tununa ani baara minnu ma sɔrɔ.

## Fɛɛrɛw

- Ctrl+Space press-to-toggle ni modifier+key matching; key ka marali tɛ bali, ani Space plain tɛ ɲɛ
- Fɛɛrɛ minnu bɛ kɛ ka mɔgɔ bila sira ka kumaɲɔgɔnya daminɛ ni a jɔli la, olu ye sɛbɛn ɲɛ B.
- Mobili min bɛ yɛlɛma ka kɛ SenseVoice ye (a ka surun ani a ka ɲi kosɛbɛ CPU kan, a kɔnɔna sɛbɛncogo); modɛliw ni protokola tɛ magaya
- Kɛnɛbɔlɔ bɛ a lajɛ segin 4 o segin: baara kɛcogo yiri kɛnɛ, BrokenPipe, portigi 6016, jɛɲɔgɔnya cogoya, ani ka yɔrɔ tiɲɛni bila kura
- Denmisɛnw ye CREATE_NO_WINDOW (konsoli finɛtiriw tɛ finitigi); VBS ka baara daminɛ dogo ani a jɔli yɛrɛkɛlen

## Aw bɛ aw ka baara daminɛ joona

A fɔli: [Fɔlen ni modɛli ye, MB 553](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip ka bɔ a kɔnɔ, k'a bɔ sisitɛmu la ani ka `启动语音输入.bat` bila.
Aw bɛ **Ctrl + Space** digi yɔrɔ o yɔrɔ la walasa ka sɛbɛnni daminɛ, o kɔ aw bɛ segin a kan ka sɛbɛn ɲɛ fara.
Fɛɛrɛ: ka v2.6 client.zip / server.zip ni SenseVoice modɛli bɔ, ka `git apply patch.diff` bila root kɔnɔ (wala ka `overlay/` kopi), o kɔ ka `scripts/` kopi install root la.
Modɛli sira: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Kanw ni kanw

Windows ni v2.6 client/server ka baarakɛyɔrɔ ye ani SenseVoice-Small-ONNX modɛli (~ 414 MB, a bɔra kunnafoniw la, o tɛ lajɛ).

## Fɛɛrɛ min bɛ fɔ

- Modɛlw ni kan ka kɛ minnu bɛ se ka baara kɛ, olu tɛ nin repo kɔnɔ ⁇ bɔyɔrɔ patchw dɔrɔn de la ani sɛbɛninw (KB tan ni fila).
- Fɔlɔ yɛlɛmali bɛ yɛlɛma ni sɛbɛnni ye ka kan ka segin ka tugu ɲɔgɔn na; Ctrl+Space bɛ bila sen kan, a ka segin `config_client.py` surukuba la (misali la F9, Alt+Q).

## Lisiɛnsi ni juruw

Upstream HaujetZhao/CapsWriter-Offline ye MIT; patches ni scriptw bɛ yan fana ye MIT ⁇ lajɛ README.md.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

