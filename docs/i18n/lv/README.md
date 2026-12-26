[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Kīnisko paplašinātu izziņu (Ctrl+Space)

Klienta avots parks plus Windows pārraudzības/autostarta skripti HaujetZhao/CapsWriter-Offline v2.6. aizstāj hold-CapsLock-to-talk ar Ctrl+Space apgriezienu un novērš atkārtotu darbības traucējumus, konsolā esošās akmeņus, trūkstamus signālus un neatgūstamus procesus.

## Īpaši

- Ctrl+Space pulcēt ar tikšanos ar īstu modificatoru+klājām; slēgts, uz kuru turēsies, neatceļ un plaša vieta nav ietekmēta
- Sintētiski kodā radītie start/stop audio signāli (nevajag izmantot aktīvus); nav ievietots tikai interpunkcijas slīpums
- Paranda motors pārvērsusies uz SenseVoice (griežāka un precīzāka CPU, īslaicīga interpunkcija); modeļi un protokols neattiecas
- Uzraudzītājs pārbauda katru 4 sekundu: procesa koks veselības, BrokenPipe, 6016 portu, savienojuma stāvoklis un atceļ kļūdainu daļu
- Bērni, kas startēti ar CREATE_NO_WINDOW (bez melna konsolā esošajiem akcijām); slēgt VBS sākums un izvēles boot automātisks sākums

## Spiediet ātri

Rekomendēts: lejupielādēt [pilns pakets ar modeļu, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), izvadi ārpus sistēmas diska un izvadīt `启动语音输入.bat`.
Ja vēlaties sākt ierakstu, iespiediet **Ctrl+Space** jebkurā ievades laukā un atkal iespiedieties tekstu ievietošanai.
Manuale patch: izvadi oficiālo v2.6 client.zip / server.zip un SenseVoice modeļu, izvad `git apply patch.diff` kodā (vai kopiē `overlay/`), tad kopīji `scripts/` uz instalatora kodā.
Modeļa ceļš: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Prasības

Windows ar oficiālo v2.6 klienta/servera plus SenseVoice-Small-ONNX modeli (~414 MB, lejupielādēts no augšējā versijas, nav iekļauts šeit).

## Piezīmes

- Modēli un izpildes ierīces šajā repo ⁇ nav tikai avotu parādījumi un skripti (lietas desmit KB).
- Upstream upgrades pārskati pārveidot pārklājumu izmaiņas un prasa atkārtoti saplēst; Ctrl+Space ir rezervēta, to pārkarto `config_client.py` īstiem maršrutu (piemēram, F9, Alt+Q).

## Licences & Kredīti

Upstream HaujetZhao/CapsWriter-Offline ir MIT; patches un skripti šeit ir arī MIT ⁇ skatīt README.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

