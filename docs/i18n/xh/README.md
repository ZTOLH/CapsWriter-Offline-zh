[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Isithuba sokutshintsha)

I-patch yomthombo womxhasi kunye ne-Windows supervisor/autostart scripts yeHaujetZhao/CapsWriter-Offline v2.6. ithatha indawo ye-hold-CapsLock-to-talk nge-Ctrl+Space toggle, kwaye ilungisa ukusilela kokuqalisa kwakhona, iifestile zekhonsoli, izikhombisi ezingekhoyo kunye neenkqubo ezingabuyiswanga.

## Iimpawu

- Ctrl+Space press-to-toggle with real modifier+key matching; ukubamba isitshixo akuyirhoxisi, kwaye Plain Space ayichaphazeleki
- Iimpawu zokuqala / zokumisa eziveliswe kwikhowudi (akukho zixhobo zifunekayo); ukuphazamiseka kokuphumla kuphela akufakwanga
- Injini emiselweyo itshintshelwe kwi-SenseVoice (ngokukhawuleza nangokuchanekileyo kwi-CPU, uphawu olwakhiweyo); iimodeli kunye nomgaqo-nkqubo awuchaphazelekanga
- Umphathi ujonga yonke imizuzwana emi-4: impilo yomthi wenkqubo, iBrokenPipe, izibuko 6016, imeko yoqhagamshelo, kwaye uqalise kwakhona icandelo elonakeleyo
- Abantwana baqalise ngeCREATE_NO_WINDOW (akukho windows zenkqubo emnyama); ukuqala kweVBS efihliweyo kunye nokuqalisa ngokuzenzekelayo kokukhetha

## Qalisa Ngokukhawuleza

Kucetyiswa: khuphela i-[full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ukhuphe ngaphandle kwedrive yenkqubo kwaye usebenzise i-`启动语音输入.bat`.
Cofa u-**Ctrl+SpaceZTPB Z kuyo nayiphi na intsimi yokufaka ukuze uqalise ukurekhoda, emva koko ucinezele kwakhona ukuze ufake umbhalo.
Isilungiso sesandla: khupha i-v2.6 esemthethweni yomxhasi.zip / iseva.zip kunye nemodeli yeSenseVoice, sebenzisa i-`git apply patch.diff` kwingcambu (okanye ukope i`overlay/`), emva koko ukope i`scripts/` kwi-root yokufaka.
Indlela yemodeli: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Iimfuno

Iifestile ezinomthengi / iseva esemthethweni ye-2.6 kunye nemodeli ye-SenseVoice-Small-ONNX (~ 414 MB, ekhutshwe kwiinguqulelo eziphezulu, ezingafakwanga apha).

## Amanqaku

- Iimodeli nezinto eziphunyeziweyo azikho kule repo — kuphela iipetshi zentsusa kunye nezikripti (ishumi elinesibini le-KB).
- Ukuphuculwa kwezinto eziphezulu kubhala ngaphezulu iinguqu ze-overlay kwaye zifuna ukuphinda zilungiswe; I-Ctrl + Isithuba igcinwe, yiphinde uyibeke kwiindlela ezimfutshane ze-`config_client.py` (umz F9, Alt + Q).

## Iilayisensi & iikhredithi

Phezulu kweHaujetZhao/CapsWriter-Offline yiMIT; amaphetshana kunye nezikripthi apha nazo ziyi-MIT - bona README.md.

---

Ukuze ufumane iinkcukacha ezingakumbi, imifanekiso yesikrini kunye namaxwebhu apheleleyo, bona [INDLELA Yokufunda IsiTshayina EYONKE](../../../README.md)

