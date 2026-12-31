[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline kinų išplėstinis leidimas (Ctrl+Space perjungimas)

Kliento šaltinio pataisa ir "Windows" priežiūros/autostart skriptų HaujetZhao/CapsWriter-Offline v2.6. pakeičia hold-CapsLock-to-talk su Ctrl+Space jungikliu, ir ištaisys pakartotinio paleidimo gedimus, konsolės langus, trūkstamas užuominas ir neatkurtus procesus.

## Įvairūs požymiai

- Ctrl+Space paspaudimas perjungti su tikru modifikatorių+rakto suderinimu; rakto laikymas neatšaukiamas, o paprastas Space neturi įtakos
- Sintetiškai sugeneruoti garso signalai, skirti pradėti arba sustabdyti darbą (neprivaloma naudoti jokių elementų); įtraukta tik interpunkcijos tyla
- Nustatytas variklis pakeistas į "SenseVoice" (greitesnis ir tikslesnis CPU, įmontuota interpunkcija); modeliai ir protokolas nepaliesti
- Priežiūrėtojas tikrina kas 4 s: proceso medžio būklę, BrokenPipe, 6016 prievadą, ryšio būseną ir iš naujo paleisti pažeistą dalį
- Vaikai paleisti su CREATE_NO_WINDOW (be juodų konsolės langų); paslėptas VBS paleidimas ir neprivalomas automatinis paleidimo paleidimas

## Greitas pradžia

Rekomenduojama: atsisiųsti [pilną rinkinį su modeliu, 553 MB] https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip, ištrinti iš sistemos disko ir paleisti `启动语音输入.bat`.
Spauskite **Ctrl+Space** bet kuriame įvesties lauke, kad pradėtumėte įrašyti, tada dar kartą paspauskite, kad įterptumėte tekstą.
Rankinis pataisas: ištraukite oficialią v2.6 client.zip / server.zip ir SenseVoice modelį, paleiskite `git apply patch.diff` į šaknį (arba nukopijuokite `overlay/`), tada nukopijuoti `scripts/` į įdiegimo šaknį.
Modelio kelias: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Reikalavimas

Windows su oficialios v2.6 kliento/serverio ir SenseVoice-Small-ONNX modelio versija (~414 MB, atsisiųsta iš pirminių leidimų, čia neįtraukta).

## Pastabos

- Modeliai ir vykdytini dokumentai nėra šiame repo ⁇ tik šaltinių pataisos ir skriptų (kelių dešimčių KB).
- Upstream atnaujinimai perrašo apkrovos pakeitimus ir reikalauja pakartotinio pataisymo; Ctrl+Space yra rezervuota, perrašykite ją `config_client.py` trumposiuose keliuose (pvz., F9, Alt+Q).

## Licencijos ir kreditai

Upstream HaujetZhao/CapsWriter-Offline yra MIT; pataisos ir skriptų čia taip pat yra MIT ⁇ žr. README.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

