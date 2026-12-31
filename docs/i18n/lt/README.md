[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# „CapsWriter-Offline“ kinų patobulintas leidimas (Ctrl + tarpo perjungimas)

Kliento šaltinio pataisa ir Windows prižiūrėtojo / automatinio paleidimo scenarijai, skirti HaujetZhao / CapsWriter-Offline v2.6. Pakeičia „Hold-CapsLock“, kad kalbėtų, jungikliu „Ctrl“ + tarpo klavišas ir ištaisomos iš naujo paleidimo gedimai, konsolės langai, trūkstami ženklai ir neatkurti procesai.

## Įvairūs požymiai

- Ctrl + tarpo paspaudimas ir perjungimas su tikrojo modifikatoriaus + klavišo atitikimu; Laikant klavišą neatšaukiama, o paprastas tarpas neturi įtakos
- Kode sugeneruoti sintezuoti pradžios/sustabdymo garso signalai (nereikia jokių išteklių); tik skyrybos ženklų tyla neįterpiama
- Numatytasis variklis perjungtas į „SenseVoice“ (greitesnis ir tikslesnis CPU, įtaisyta skyryba); modeliai ir protokolas nepaliesti
- Prižiūrėtojas tikrina kas 4 s: proceso medžio būklę, BrokenPipe, 6016 prievadą, ryšio būseną ir iš naujo paleidžia nepavykusią dalį
- Vaikai paleisti su CREATE_NO_WINDOW (nėra juodų konsolės langų); paslėptas VBS paleidimas ir pasirenkamas įkrovos automatinis paleidimas

## Greitas pradžia

Rekomenduojama: atsisiųskite [visą paketą su modeliu, 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ištraukite iš sistemos disko ir paleiskite `启动语音输入.bat`.
Paspauskite **Ctrl + Space** bet kuriame įvesties lauke, kad pradėtumėte įrašymą, tada paspauskite dar kartą, kad įterptumėte tekstą.
Rankinis pataisas: ištraukite oficialų v2.6 client.zip / server.zip ir SenseVoice modelį, paleiskite `git apply patch.diff` šaknyje (arba nukopijuokite `overlay/`), tada nukopijuokite `scripts/` į diegimo šaknį.
Modelio kelias: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Reikalavimas

„Windows“ su oficialiu v2.6 klientu / serveriu ir „SenseVoice-Small-ONNX“ modeliu (~414 MB, atsisiųsta iš ankstesnių leidimų, čia neįtraukta).

## Pastabos

- Modelių ir vykdomųjų failų šiame atpirkime nėra – tik šaltinio pataisos ir scenarijai (kelios dešimtys KB).
- Atnaujinimai prieš srovę perrašo perdangos pakeitimus ir reikalauja iš naujo pataisyti; Ctrl + tarpas yra rezervuotas, perjunkite jį `config_client.py` sparčiaisiais klavišais (pvz., F9, Alt + Q).

## Licencijos ir kreditai

Prieš srovę HaujetZhao/CapsWriter-Offline yra MIT; pataisos ir scenarijai čia taip pat yra MIT – žr. README.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

