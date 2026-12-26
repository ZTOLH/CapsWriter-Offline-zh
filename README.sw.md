[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · **Kiswahili** · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Toleo Lililoboreshwa la Kichina (kubadilisha kwa Ctrl+Space)

Viraka vya msimbo wa mteja pamoja na hati za usimamizi/kuanza kiotomatiki za Windows kwa HaujetZhao/CapsWriter-Offline v2.6. Hubadilisha kushikilia CapsLock kuzungumza na kubadilisha kwa Ctrl+Space, na hutatua kushindwa kuanza upya, madirisha ya console, ishara zinazokosekana na michakato isiyorejeshwa.

## Vipengele Vikuu

- Ctrl+Space kubofya-kubadilisha kwa ulinganifu halisi wa modifier+kitufe; kushikilia kitufe hakughairi, na Space ya kawaida haiathiriki
- Ishara za sauti za kuanza/kusimamisha zilizoundwa kwenye msimbo (hakuna faili za picha/sauti zinazohitajika); ukimya wenye alama za uakifishaji pekee hauingizwi
- Injini chaguo-msingi imebadilishwa kuwa SenseVoice (haraka na sahihi zaidi kwenye CPU, uakifishaji uliojumuishwa); modeli na itifaki hazijabadilishwa
- Msimamizi hukagua kila 4 s: afya ya mti wa michakato, BrokenPipe, bandari 6016, hali ya muunganisho, na huanza upya sehemu iliyoshindwa
- Michakato ya watoto huzinduliwa kwa CREATE_NO_WINDOW (hakuna madirisha meusi ya console); kuanza kwa VBS iliyofichwa na kuanza kiotomatiki wakati wa kuwasha kwa hiari

## Kuanza Haraka

Inapendekezwa: pakua [kifurushi kamili chenye modeli, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), toa nje ya diski ya mfumo na uendeshe `启动语音输入.bat`.
Bofya **Ctrl+Space** kwenye sehemu yoyote ya kuandika ili kuanza kurekodi, kisha bofya tena ili kuingiza maandishi.
Viraka vya mikono: toa client.zip / server.zip rasmi v2.6 na modeli ya SenseVoice, endesha `git apply patch.diff` kwenye folda kuu (au nakili `overlay/`), kisha nakili `scripts/` kwenye folda ya usakinishaji.
Njia ya modeli: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Mahitaji ya Mfumo

Windows pamoja na mteja/server rasmi v2.6 na modeli ya SenseVoice-Small-ONNX (~414 MB, hupakuliwa kutoka matoleo ya chanzo, haijumuishwi hapa).

## Maelezo

- Modeli na faili za utekelezaji haziko kwenye repo hii — viraka vya chanzo na hati tu (makumi ya KB).
- Masasisho ya chanzo hubadilisha mabadiliko ya overlay na kuhitaji kuweka viraka tena; Ctrl+Space imehifadhiwa, ibadilishe kwenye njia za mkato za `config_client.py` (km F9, Alt+Q).

## Leseni na Shukrani

Chanzo cha HaujetZhao/CapsWriter-Offline ni MIT; viraka na hati hapa pia ni MIT — angalia README.md.

---

Kwa maelezo yote, picha za skrini na maelezo ya kiufundi, angalia [Nyaraka kamili kwa Kichina](README.md)

