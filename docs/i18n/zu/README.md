[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl + Isikhala sokushintsha)

Iklayenti umthombo patch plus Windows supervisor / autostart scripts for HaujetZhao/CapsWriter-Offline v2.6. Ishintsha hold-CapsLock-to-talk nge Ctrl + Space ukushintshanisa, futhi silungise ukuqala kabusha ukwehluleka, iwindi console, izimpawu ezingekho kanye nezinqubo ezingabuyiswanga.

## Izici

- Ctrl + Isikhala cindezela-to-toggle nge modifier real + ukhiye ukufanisa; ukubamba ukhiye akusho ukukhansela, futhi Plain Isikhala akuphazanyiswa
- Izimpawu zokuqala/zokumisa ezihlanganisiwe ezenziwa ngekhodi (azikho izinsiza ezidingekayo); akufakwa ukuthula okuqoshiwe kuphela
- Injini engazenzakaleli ishintshwe yaya ku-SenseVoice (ishesha futhi inembile kakhulu kwi-CPU, ukuchithwa kwephuzu okufakiwe); amamodeli neprotocol akuthinti
- Umhloli uhlola njalo ngemizuzwana emine: isimo sesihlahla senqubo, i-BrokenPipe, isikhumulo 6016, isimo sokuxhuma, bese uqala kabusha ingxenye elahlekile
- Izingane ziqalisiwe nge-CREATE_NO_WINDOW (akukho mahwindi amnyama wekhonsolo); ukuqala okufihliwe kwe-VBS nokuqalisa ngokuzenzakalelayo okungakhethwayo

## Qala Ngokushesha

Kunconywa: landa [iqoqo eligcwele lemodeli, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ukhiphe ngaphandle kwesistimu yedrayivu bese usebenza i-`启动语音输入.bat`.
Cindezela i-**Ctrl + SpaceZTPB Z kunoma iyiphi inkambu yokungenisa ukuze uqale ukuqopha, bese uphinda ucindeze ukufaka umbhalo.
Isixazululo esiku-inthanethi: Khipha i-v2.6 esemthethweni client.zip / server.zip kanye nemodeli yeSenseVoice, sebenzisa i-`git apply patch.diff` emthonjeni (noma ukopishe i-Ztp1z), bese ukopisha i-ZTF2Z kumthombo wokufaka.
Indlela yesibonelo: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Izidingo

Windows nge v2.6 esemthethweni iklayenti / iseva plus SenseVoice-Small-ONNX imodeli (~ 414 MB, ilandwe kusukela ukukhishwa upstream, akufakiwe lapha).

## Amanothi

- Amamodeli kanye ne-executables akuyona kule repo ⁇ kuphela amaphakethe womthombo nemibhalo yesandla (ama-KB ambalwa).
- Ukuvuselelwa okuqhubekayo kubhala kabusha izinguquko zokugqagqana futhi kudinga ukufakwa kabusha; Ctrl + Isikhala sigcinwe, sihlelwe kabusha ngezindlela ezifushane ze-`config_client.py` (isb. F9, Alt + Q).

## Amalayisense Nezikweletu

Upstream HaujetZhao/CapsWriter-Offline yi MIT; izingqinamba nemibhalo lapha nayo i-MIT ⁇ bheka README.md.

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

