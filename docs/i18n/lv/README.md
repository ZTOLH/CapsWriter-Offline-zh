[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter bezsaistes ķīniešu uzlabotais izdevums (Ctrl+Space pārslēgšana)

Klienta avota ielāps un Windows pārrauga/automātiskās palaišanas skripti HaujetZhao/CapsWriter-Offline v2.6. Aizstāj taustiņu Hold-CapsLock, lai runātu ar slēdžu Ctrl+Space, un tiek novērstas restartēšanas kļūmes, konsoles logi, trūkstošās norādes un neatkoptie procesi.

## Īpaši

- Ctrl+Space nospiediet, lai pārslēgtu ar reālu modifikatora+taustiņu saskaņošanu; turot taustiņu, tas netiek atcelts, un vienkāršais Space netiek ietekmēts
- Sintezēti sākuma/pārtraukšanas audio signāli, kas ģenerēti kodā (nav nepieciešami līdzekļi); klusums tikai ar pieturzīmēm netiek ievietots
- Noklusējuma dzinējs pārslēgts uz SenseVoice (ātrāks un precīzāks CPU, iebūvētas pieturzīmes); modeļi un protokols neskarti
- Uzraugs pārbauda ik pēc 4 sekundēm: procesa koka stāvokli, BrokenPipe, portu 6016, savienojuma stāvokli un restartē neveiksmīgo daļu
- Bērni palaisti ar CREATE_NO_WINDOW (nav melnu konsoles logu); hidden VBS startup and optional boot autostart

## Spiediet ātri

Ieteicams: lejupielādējiet [pilnu komplektu ar modeli, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), izņemiet no sistēmas diska un palaidiet `启动语音输入.bat`.
Nospiediet **Ctrl+Space** jebkurā ievades laukā, lai sāktu ierakstīšanu, pēc tam nospiediet vēlreiz, lai ievietotu tekstu.
Manuāls ielāps: izņemiet oficiālo v2.6 client.zip / server.zip un SenseVoice modeli, palaidiet `git apply patch.diff` saknē (vai kopējiet `overlay/`), pēc tam kopējiet `scripts/` instalēšanas saknē.
Modeļa ceļš: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Prasības

Windows ar oficiālu v2.6 klientu/serveri, kā arī SenseVoice-Small-ONNX modeli (~414 MB, lejupielādēts no augšējiem laidieniem, šeit nav iekļauts).

## Piezīmes

- Modeļi un izpildāmie faili nav šajā repo — tikai avota ielāpi un skripti (daži desmiti KB).
- Augšupējie jauninājumi pārraksta pārklājuma izmaiņas un prasa atkārtotu ielāpu; Ctrl+Space ir rezervēts, pārkartojiet to `config_client.py` saīsnēs (piemēram, F9, Alt+Q).

## Licences & Kredīti

Upstream HaujetZhao/CapsWriter-Offline is MIT; ielāpi un skripti šeit arī ir MIT — skatiet README.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

