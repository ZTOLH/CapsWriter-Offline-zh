[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

Patch orin ar c'hlient ha skriptoù Windows supervisor/autostart evit HaujetZhao/CapsWriter-Offline v2.6. Erlec'hiañ a ra hold-CapsLock-to-talk gant un alc'hwez Ctrl+Space, ha reizhañ fazioù adloc'hañ, prenestroù ar c'honsol, arouezioù mankout hag argerzhioù dic'hortoz.

## Perzhioù

- Ctrl+Esaouenn pouezañ-evit-alc'hwezañ gant kemmañ gwirion+tochennoù keñveriañ; pa vez dalc'het an alc'hwez ne vez ket nullet, ha n'eo ket gwallet an esaouenn eeun
- Arouezioù kleweled start/stop sintezet krouet e-barzh ar c'hod (n'eus ket ezhomm eus arc'hwelioù); n'eo ket ensoc'het ar sioulder gant ar poentadur hepken
- Treuzkaset eo bet al lusker dre ziouer da SenseVoice (buanoc'h ha resisoc'h war ar CPU, poentadur enkorfet); patromoù ha protokol hep bezañ touchet
- Gwiriañ a ra ar merour bep 4 eilenn: yec'hed ar wezenn argerzh, BrokenPipe, porzh 6016, stad ar c'hennask, hag adloc'hañ a ra al lodenn c'hwitet
- Bugale lañset gant CREATE_NO_WINDOW (prenestroù du ebet evit ar goñsolenn); loc'hañ VBS kuzh ha loc'hañ emgefre dibar

## Loc' hañ buan

Erbedet: pellgargañ ar [pakad klok gant ar patrom, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), tennañ e-maez ar c'heflusker reizhiad ha lañsañ `启动语音输入.bat`.
Pouezit war **Ctrl+Space** e kement tachenn enankañ evit kregiñ gant an enrollañ, ha pouezit en-dro evit enlakaat an destenn.
Patch dre zorn: tennañ ofisiel v2.6 client.zip / server.zip hag ar patrom SenseVoice, lañsañ `git apply patch.diff` er gwrizienn (pe kopiañ `overlay/`), ha goude kopiañ `scripts/` er gwrizienn staliañ.
Hent ar patrom: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Reoù ret

Windows gant ur c'hlient/servijer v2.6 ofisiel hag ur patrom SenseVoice-Small-ONNX (~414 MB, pellgarget diwar embannadurioù a-us, n'eo ket enlakaet amañ).

## Notenn

- N'emañ ket ar patromoù hag an arc'hwelioù da gas da benn er sanailh-mañ — patchoù ha skriptoù orin hepken (un nebeud dosennadoù Kio).
- An hizivadennoù a-us a dreuzskriv ar c'hemmoù dreist-holl hag a c'houlenn bezañ adkempennet; Miret eo Ctrl+Esaouenn, adkartennaouit anezhañ e berradennoù `config_client.py` (da sk. F9, Alt+Q).

## Aotre & titouroù

Upstream HaujetZhao/CapsWriter-Offline eo MIT; ar patchoù hag ar skriptoù amañ a zo MIT ivez — gwelit README.md.

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

