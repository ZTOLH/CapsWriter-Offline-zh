[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline ķīniešu uzlabojums (Ctrl+Spēka maiņa)

Klienta avotu patch plus Windows pārrauga/autostart skriptus HaujetZhao/CapsWriter-Offline v2.6. aizvieto hold-CapsLock-to-talk ar Ctrl+Space svītrošanu, un labo atsākšanas kļūdas, konsoles logi, trūkst pamācības un neatgriezeniski procesi.

## Īpaši

- Ctrl+Space spiediens, lai mainītu ar reālu modifikatoru+tastu atbilstību; atslēgas turēšana neatceļ, un vienkārša vieta nav ietekmēta
- Sintezēti, kodā radīti sākuma/beiguma skaņas signāli (nevajadzīgas aktīvas); nav iekļauta tikai interpunkcijas klusums
- Nosacījuma dzinējs pārvietots uz SenseVoice ( ātrāks un precīzāks ar CPU, iebūvēta punktuācija); modeļi un protokols neietekmēti
- Uzraugs pārbauda katru 4 s: procesa koka veselība, BrokenPipe, 6016 porti, savienojuma stāvoklis, un atkārtoti iesākta neveiksmīga daļa
- Bērni, kas uzsākti ar CREATE_NO_WINDOW (bez melno konzola logu); slēpts VBS sākums un izvēlīgs starta automāts

## Spiediet ātri

Ieteicams: lejupielādēt [pilnu komplektu ar modeli, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip, izņemt no sistēmas diska un iesākt `启动语音输入.bat`.
Lai sāktu ierakstīšanu, iespiediet jebkādu ievades laukumu ar nospiedumiem **Ctrl+Space** un pēc tam atkārtojiet, lai ievietotu tekstu.
Manuāls papildinājums: ekstrahē oficiālo v2.6 client.zip / server.zip un SenseVoice modeli, iespiediet `git apply patch.diff` saknē (vai kopējiet `overlay/`), pēc tam kopieriet `scripts/` uz instalācijas sakni.
Modeļa ceļš: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Prasības

Windows ar oficiālo v2.6 klientu/serveri un SenseVoice-Small-ONNX modeli (~414 MB, lejupielādēts no augšupējā versijas, nav iekļauts šeit).

## Piezīmes

- Modeļi un izpildāmie datori šajā repo nav iekļauti ⁇ tikai avots plāksteri un skriptus (dažas desmiti KB).
- Upstream uzlabojumi pārraksta pārklājuma izmaiņas un prasa atkārtošanu; Ctrl+Space ir rezervēts, pārmapējiet to `config_client.py` atslēgvārdos (piemēram, F9, Alt+Q).

## Licences & Kredīti

Upstream HaujetZhao/CapsWriter-Offline ir MIT; patches un skriptus šeit ir arī MIT ⁇ skatīt README.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

