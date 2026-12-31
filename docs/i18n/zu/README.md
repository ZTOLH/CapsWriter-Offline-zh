[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Isikhala sokushintsha)

I-patch yomthombo weklayenti kanye nezikripthi zokuphatha / zokuqalisa ngokuzenzakalela zeWindows zeHaujetZhao / CapsWriter-Offline v2.6. Ishintsha i-hold-CapsLock-to-talk nge-Ctrl + Space toggle, futhi ilungisa ukwehluleka kokuqala kabusha, amawindi ekhonsoli, izinkomba ezingekho nezinqubo ezingabuyiswanga.

## Izici

- Ctrl+Isikhala sokucindezela ukuguqula ngokufanisa okwangempela kwe-modifier+key; ukubamba ukhiye akuhoxisi, futhi isikhala esivamile asithinteki
- Izinkomba ezihlanganisiwe zokuqala / zokumisa umsindo ezikhiqizwe ngekhodi (akukho zimpahla ezidingekayo); ukuthula kokuphumula kuphela akufakwanga
- Injini ezenzakalelayo ishintshelwe ku-SenseVoice (ishesha futhi inembe kakhulu kwi-CPU, iziphumlisi ezakhelwe ngaphakathi); amamodeli nephrothokholi kungathintwanga
- Umphathi uhlola zonke 4 s: inqubo isihlahla impilo, BrokenPipe, port 6016, uxhumano isimo, futhi iqala kabusha ingxenye ehlulekile
- Izingane eziqaliswe nge CREATE_NO_WINDOW (awekho amawindi omnyama wekhonsoli); ukuqala okufihliwe kwe-VBS nokuqalisa ngokuzenzakalelayo kokuqalisa

## Qala Ngokushesha

Kunconywa: landa i- [full bundle with model, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ukhiphe ngaphandle kwe-drive yesistimu bese uqhuba i-`启动语音输入.bat`.
Cindezela i-**Ctrl+SpaceZTPBz kunoma iyiphi inkambu yokufaka ukuze uqale ukurekhoda, bese uphinda ucinezela ukuze ufake umbhalo.
Isiqeshana sokwenziwa ngesandla: khipha i-v2.6 client.zip / server.zip esemthethweni kanye nemodeli ye-SenseVoice, sebenzisa `git apply patch.diff` empandeni (noma kopisha `overlay/`), bese ukopisha `scripts/` kumsuka wokufaka.
Indlela yemodeli: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Izidingo

Amawindi ane-v2.6 esemthethweni yeklayenti / iseva kanye ne-SenseVoice-Small-ONNX imodeli (~ 414 MB, elandiwe kusuka ekukhishweni okuphezulu, engafakiwe lapha).

## Amanothi

- Amamodeli nokusebenzisekayo awekho kule repo — amapheshi omthombo kuphela nezikripthi (ama-KB ambalwa ambalwa).
- Ukuthuthukiswa kwe-upstream kubhala ngaphezulu izinguquko ze-overlay futhi kudinga ukuphinda kulungiswe kabusha; I-Ctrl + Isikhala igodliwe, yifake kabusha kuzinqamuleli ze-`config_client.py` (isb. F9, Alt + Q).

## Amalayisense Nezikweletu

I-Upstream HaujetZhao/CapsWriter-Offline yi-MIT; amapheshi nemibhalo lapha nakho kuyi-MIT - bona README.md.

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

