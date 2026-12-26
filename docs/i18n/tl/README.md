[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Client source patch kasama ang Windows supervisor/autostart scripts para sa HaujetZhao/CapsWriter-Offline v2.6. Pinapalitan ang pagpindot nang matagal ng CapsLock ng Ctrl+Space toggle, at-naayos ang mga pagkabigo sa restart, console window, nawawalang cue at hindi na-recover na proseso.

## Mga Pangunahing Tampok

- Ctrl+Space toggle na may tunay na modifier+key matching; ang pagpindot nang matagal ay hindi nagkakansela at ang karaniwang space ay hindi naaapektuhan
- Synthesized na start/stop audio cue na nilikha sa code (walang kailangang asset); walang ipinapasok na katahimikan na may tanda baca lamang
- Ang default engine ay pinalitan ng SenseVoice (mas mabilis at mas tumpak sa CPU, may built-in na bantas); hindi binago ang mga modelo at protocol
- Sinusuri ng supervisor bawat 4 s: kalusugan ng process tree, BrokenPipe, port 6016, estado ng koneksyon at ini-restart ang may depektong bahagi
- Ang mga child process ay inilulunsad na may CREATE_NO_WINDOW (walang itim na console window); nakatagong VBS autostart at opsyonal na pagsimula kasama ng system

## Mabilis na Pagsisimula

Inirerekomenda: i-download ang [buong bundle na may modelo, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), i-extract sa labas ng system drive at patakbuhin ang `启动语音输入.bat`.
Pindutin ang **Ctrl+Space** sa anumang input field para magsimulang mag-record, at pindutin muli para ipasok ang teksto.
Manwal na patch: i-extract ang opisyal na v2.6 client.zip / server.zip at ang SenseVoice model, patakbuhin ang `git apply patch.diff` sa root (o kopyahin ang `overlay/`), pagkatapos kopyahin ang `scripts/` sa installation root.
Path ng modelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Mga Kinakailangan sa System

Windows na may opisyal na v2.6 client/server at SenseVoice-Small-ONNX model (~414 MB, mula sa upstream releases, hindi kasama rito).

## Mga Tala

- Walang mga modelo at executable sa repo na ito — mga source patch at script lamang (ilang dosenang KB).
- Ang mga upgrade ng upstream ay nagma-overwrite ng overlay changes at nangangailangan ng muling pag-patch; nakalaan ang Ctrl+Space, i-remap sa `config_client.py` shortcuts (hal. F9, Alt+Q).

## Lisensya at Kredito

Ang upstream HaujetZhao/CapsWriter-Offline ay MIT; ang mga patch at script rito ay MIT rin — tingnan ang README.md.

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](../../../README.md)

