[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · **ગુજરાતી** · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline ચીની ઉન્નત આવૃત્તિ (Ctrl+Space ટોગલ)

HaujetZhao/CapsWriter-Offline v2.6 માટે ક્લાયન્ટ સ્ત્રોત પેચ અને Windows સુપરવાઇઝર/ઓટોસ્ટાર્ટ સ્ક્રિપ્ટ. CapsLock દબાવી બોલવાની જગ્યાએ Ctrl+Space ટોગલ લાવે છે અને રીસ્ટાર્ટ નિષ્ફળતા, કન્સોલ વિન્ડો, સંકેતની ખોટ અને ન પુનઃપ્રાપ્ત થયેલી પ્રક્રિયાઓ સુધારે છે.

## મુખ્ય સુવિધાઓ

- વાસ્તવિક modifier+કી મેચિંગ સાથે Ctrl+Space દબાવી ટોગલ; કી દબાવી રાખવાથી રદ થતું નથી અને સાદી Space અસરગ્રસ્ત થતી નથી
- કોડમાં જનરેટ થયેલા શરૂ/બંધ ઓડિયો સંકેત (એસેટ ફાઈલ વગર); ફક્ત વિરામચિહ્નો ધરાવતી મૌનતા દાખલ થતી નથી
- ડિફોલ્ટ એન્જિન SenseVoice પર બદલ્યું (CPU પર ઝડપી અને ચોક્કસ, વિરામચિહ્નો અંતર્નિર્મિત); મોડેલ અને પ્રોટોકોલ અપરિવર્તિત
- સુપરવાઇઝર દર 4 s એ તપાસે: પ્રક્રિયા-વૃક્ષ આરોગ્ય, BrokenPipe, પોર્ટ 6016, જોડાણ સ્થિતિ, અને નિષ્ફળ ભાગ ફરી શરૂ કરે
- બાળ પ્રક્રિયાઓ CREATE_NO_WINDOW થી ચાલે છે (કાળી કન્સોલ વિન્ડો નથી); છુપાયેલ VBS સ્ટાર્ટઅપ અને ઐચ્છિક બૂટ ઓટોસ્ટાર્ટ

## ઝડપી શરૂઆત

ભલામણ: [મોડેલ સાથે સંપૂર્ણ બંડલ, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ડાઉનલોડ કરો, સિસ્ટમ ડ્રાઇવની બહાર કાઢો અને `启动语音输入.bat` ચલાવો.
કોઈપણ ઇનપુટ ફીલ્ડમાં **Ctrl+Space** દબાવી રેકોર્ડિંગ શરૂ કરો, ટેક્સ્ટ દાખલ કરવા ફરી દબાવો.
મેન્યુઅલ પેચ: સત્તામેળ v2.6 client.zip / server.zip અને SenseVoice મોડેલ કાઢો, રૂટમાં `git apply patch.diff` ચલાવો (અથવા `overlay/` કૉપિ કરો), પછી `scripts/` ઇન્સ્ટોલ રૂટમાં કૉપિ કરો.
મોડેલ પાથ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## સિસ્ટમ આવશ્યકતાઓ

સત્તાવાર v2.6 client/server અને SenseVoice-Small-ONNX મોડેલ (~414 MB, અપસ્ટ્રીમ રિલીઝથી ડાઉનલોડ, અહીં સમાવિષ્ટ નથી) સાથે Windows.

## નોંધો

- આ રેપોમાં મોડેલ અને એક્ઝિક્યુટેબલ નથી — ફક્ત સ્ત્રોત પેચ અને સ્ક્રિપ્ટ (થોડા દસ KB).
- અપસ્ટ્રીમ અપગ્રેડ overlay ફેરફારો ભૂંસી નાખે છે અને ફરી પેચ કરાવે છે; Ctrl+Space અનામત છે, `config_client.py` શોર્ટકટમાં બદલો (દા.ત. F9, Alt+Q).

## લાઇસન્સ અને ક્રેડિટ

અપસ્ટ્રીમ HaujetZhao/CapsWriter-Offline MIT છે; અહીંના પેચ અને સ્ક્રિપ્ટ પણ MIT — જુઓ README.md.

---

સંપૂર્ણ વિગતો, સ્ક્રીનશોટ અને તકનીકી ટિપ્પણીઓ માટે જુઓ [સંપૂર્ણ ચીની દસ્તાવેજીકરણ](README.md)

