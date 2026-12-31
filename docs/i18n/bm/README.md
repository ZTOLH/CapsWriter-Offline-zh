[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle) -Sɔrɔyɔrɔ min bɛ se ka kɛ ni fɛn ye

client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. A bɛ hold-CapsLock-to-talk kɛ ni Ctrl+Space toggle ye, ani ka filiyɔrɔ kuraw bila sen kan, console fenɛtiriw, kunnafoni minnu tununa ani baara min ma sɔrɔ.

## Fɛɛrɛw

- Ctrl+Espace ka yɛlɛma ni modifier + key matching; a bɛ to ka sigi, a tɛ ban, ani Espace kɛnɛ ma yɛlɛma
- Synthesized start/stop audio cues generated in code (no assets needed); siginiden-dɔrɔn dɔrɔn silence tɛ don
- Motori defautou yèlèma ka kè SenseVoice ye (min ka teliya ani min ka kènè CPU la, ponktonation min dilannen don); modèlw ni protocoll tè touché
- Superviseur bé tchèkè 4 s o bè: process tree health, BrokenPipe, port 6016, connection state, and restarts the failed part
- Denmisɛnw daminɛna ni CREATE_NO_WINDOW (ni finɛtiri konɔli finman tɛ); VBS daminɛ dogolen ani lakika bɔlɔ yɛrɛta daminɛ

## Aw bɛ aw ka baara daminɛ joona

A ka kan: [Fɛn min bɛ sɔrɔ a kɔnɔ, o ni modɛli, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ka bɔ yen ka `启动语音输入.bat` boli.
Presser **Ctrl+Space** donni yɔrɔ la walasa ka kunnafoniw sɛbɛn, o kɔ presser ko kura walasa ka kunnafonidi kɛ.
Fɛɛrɛ min bɛ kɛ ni bolo ye: ka client.zip/server.zip v2.6 bɔli ani SenseVoice model, ka `git apply patch.diff` boli (walima ka `overlay/` kopi), o kɔ ka `scripts/` kopi kɛ ka a sigi root kɔnɔ.
Modèle sira: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Kanw ni kanw

Windows ni v2.6 client/server ani SenseVoice-Small-ONNX model (~414 MB, a bɛ sɔrɔ sanfɛla la, a ma don yan).

## Fɛɛrɛ min bɛ fɔ

- Modeliw ni executables tɛ nin repo in kɔnɔ — source patches ni scripts dɔrɔn (KB tan ni damadɔ).
- Upstream ka yɛlɛmali bɛ overwrite yɛlɛma ani a bɛ mako ɲɛ ka patching kura kɛ; Ctrl+Space bɛ mara, ka a yɛlɛma `config_client.py` sira surumanw la (misali la F9, Alt+Q).

## Lisiɛnsi ni juruw

Sanfɛ HaugetZhao/CapsWriter-Offline ye MIT ye; patɔrɔnw ni sɛbɛnni minnu bɛ yan, olu fana ye MIT ye — aw ye README.md lajɛ.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

