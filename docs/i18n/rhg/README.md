[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline China Edition (Ctrl+Space diya rekord)

HaujetZhao/CapsWriter-Offline v2.6 upor Windows patch + daemon/auto-start script. 「CapsLock dhore kotha bola」 bodol kori 「Ctrl+Space ek bar chaple shuru, aru ek bar chaple shesh」 kora hoy; restart, kalo window, shabd na ola aru process kharap hoar somoshya thek.

## Khas-khas

- Ctrl+Space toggle rekord, real modifier+key match; dhore thakle cancel hoy na; Ctrl na thakle space normal
- Shuru/shesh shabd code diya banao, audio file na; shabd na hole punctuation jog hoy na
- Default engine SenseVoice (CPU-ot taro aru thik, punctuation shoho); model/protocol bodol na
- Daemon har 4 s process tree, BrokenPipe, port 6016 aru connection jachai kori kharap hoa puno shuru kore
- Subprocess CREATE_NO_WINDOW, kalo console na; hidden vbs shuru + optional auto-start

## Honta Shuru

[Model shoho pura package (553 MB)](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) download kori system disk bahire unzip kori `启动语音输入.bat` dui bar click korun.
Jekono text box-ot **Ctrl+Space** chapi kotha bolo, abar chapi insert korun.
Nije patch: v2.6 client.zip / server.zip aru SenseVoice model download, root-ot `patch.diff` rakhi `git apply patch.diff` chalao (ba `overlay/` copy), tarpor `scripts/` root-ot copy korun.
Model path: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Chai-ba

Windows; official v2.6 client + server aru SenseVoice-Small-ONNX (~414 MB, upstream release, ei repo-ot nai).

## Khet-khet

- Model aru exe etat nai, shudhu patch aru script (koyek dash KB).
- Upstream client update korle overlay muche jabe, abar patch korte hobe; Ctrl+Space busy hole config_client.py shortcuts-ot bodolun (F9, Alt+Q...).

## Laisens aru Dhonnobad

Upstream HaujetZhao/CapsWriter-Offline MIT; patch aru script-o MIT, README.md dekhaun.

---

Beshi bisari, chobi aru pura likhia faala, dekha: [Pura Sohoj Chinia README](../../../README.md)

