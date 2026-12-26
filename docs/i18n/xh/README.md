[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle)

I-Client source patch plus Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Indawo yokugcina iCapsLock-to-talk nge-Ctrl+Space toggle, kwaye ilungisa ukusilela kokuqalisa kwakhona, iifestile zekhonsoli, imiqondiso engekhoyo kunye neenkqubo ezingabuyanga.

## Iimpawu

- Ctrl+Space press-to-toggle kunye modifier real + isitshixo ukufanisa; ukubamba isitshixo musa ukucima, kwaye Plain Space ayichaphazeleki
- Iimpawu zokuqalisa / zokumisa ezenziwe ngombhalo (akukho zixhobo ezifunekayo); akukho cwaka olungeniswayo
- Injini engazenzekelayo iguqulwe kwi-SenseVoice (khawuleza kwaye ichaneke ngakumbi kwi-CPU, ukuchwetheza okufakelweyo); iimodeli kunye neprotocol ayithintwanga
- Umhloli ujonga rhoqo emva kweesekhondi ezine: impilo yomthi wenkqubo, BrokenPipe, isikhumulo 6016, imeko yonxibelelwano, kwaye uqalise kwakhona inxalenye engakhange isebenze kakuhle
- Abantwana baqaliswa nge-CREATE_NO_WINDOW (akukho windows emnyama yekhonsoli); ukuqala okufihliweyo kweVBS kunye nokuqalisa ngokuzenzekelayo

## Qalisa Ngokukhawuleza

Kunconywa: khuphela [ibhanki epheleleyo kunye nemodeli, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ukhuphe ngaphandle kwesithuthi senkqubo uze uqalise i-`启动语音输入.bat`.
Cinezela i-**Ctrl+SpaceZTPB Z kulo naliphi na ilizwe lokungena ukuze uqalise ukurekhoda, uze ucinezele kwakhona ukufaka umbhalo.
Isixazululo esikhutshwayo: ukhupha i-v2.6 esemthethweni client.zip / server.zip kunye nemodeli yeSenseVoice, sebenzisa i-`git apply patch.diff` kwingcambu (okanye ukope i-Ztp1Z), emva koko ukope i -`scripts/` kwi-root yokufaka.
Indlela yesimo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Iimfuno

IWindows enev2.6 esemthethweni yomxhasi / yeseva kunye nemodeli yeSenseVoice-Small-ONNX (~ 414 MB, ikhutshwe kwiinguqulelo zangaphambili, azifakwanga apha).

## Amanqaku

- Iimodeli kunye neeprojekthi ezenziwayo azikho kule repo ⁇ kuphela izixazulo ze-patch kunye nezicwangciso (iibhilidi ezimbalwa zeKB).
- Ukuphuculwa kwangaphambili kubhala ngaphezulu utshintsho lwe-overlay kwaye kufuna ukufakelwa kwakhona; Ctrl + Indawo igcinwe, iphinde ihlolwe kwiindlela ezimfutshane ze`config_client.py` (umz. F9, Alt + Q).

## Iilayisensi & iikhredithi

Upstream HaujetZhao/CapsWriter-Offline yi MIT; izixazululo kunye neenkqubo apha nazo ziyi MIT ⁇ bona README.md

---

Ukuze ufumane iinkcukacha ezingakumbi, imifanekiso yesikrini kunye namaxwebhu apheleleyo, bona [INDLELA Yokufunda IsiTshayina EYONKE](../../../README.md)

