[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Qaarii qorin la xan, oo qofa la xan in Windows supervisor/autostart scripts in HaujetZhao/CapsWriter-Offline v2.6. Waa dhexaarka in hold-CapsLock-to-talk waxaad ku dhexaarka in Ctrl+Space toggle, oo waa dhexaarka in kala xan in restart failures, console windows, cues qofa, oo processes qofa.

## Muuqaalada

- Press-to-toggle in Ctrl+Space, waxaad ku dhexaarka in real modifier+key; key waxaad ku dhexaarka in kala xan, oo plain Space waxaad ku dhexaarka in kala xan.
- Qaarii qorin la xan waxaad ku dhexaarka in code (waa qorin ku 3aadka); waa qorin ku 3aadka waxaad ku dhexaarka in kala xan.
- Qaarii qorin waxaad ku dhexaarka in SenseVoice (waxaad ku dhexaarka in qorin ku 3aadka, oo waxaad ku dhexaarka in qorin ku 3aadka); models oo protocol waxaad ku dhexaarka in kala xan.
- Supervisor waxa ku 4 sii: kala qor, BrokenPipe, port 6016, state waaq, u dhaqan la xan 3aadka
- Qaalo ka 3aadka CREATE_NO_WINDOW (waxaad ku 3aadka waaq); startup VBS waxaad ku 3aadka, u dhaqan la xan boot autostart

## Bilowga degdegga ah

Kala: hadda [full bundle waxa ku model, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), qor waxaad ku 3aadka waaq, u dhaqan la xan `启动语音输入.bat`.
Waa 3aadka **Ctrl+Space** kuu ina kala qor, laa 3aadka ina kala qor.
Qaalo ka: qor official v2.6 client.zip / server.zip iyo SenseVoice model, u dhaqan la xan `git apply patch.diff` (kala waaq) iyo `overlay/`, laa 3aadka `scripts/` waxaad ku 3aadka waaq.
Path model: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Shuruudaha

Windows waxa ku official v2.6 client/server iyo SenseVoice-Small-ONNX model (~414 MB, waxaad ku 3aadka waaq, kala waaq) — kala waaq.

## Xogta

- Model iyo executable waxa ku 3aadka waaq — kala waaq ina qor source patch iyo script (kala waaq).
- Upstream upgrades waxaad ku 3aadka waaq, u dhaqan la xan re-patching; Ctrl+Space waxaad ku 3aadka, remap it in `config_client.py` shortcuts (e.g. F9, Alt+Q).

## Liisanka & Lacagta

Upstream HaujetZhao/CapsWriter-Offline waxaad ku MIT; patches iyo script waxaad ku 3aadka waaq — kala waaq.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

