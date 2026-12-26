[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · **தமிழ்** · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline சீன மேம்படுத்திய பதிப்பு (Ctrl+Space மாற்றி)

HaujetZhao/CapsWriter-Offline v2.6-க்கான வாடிக்கையாளர் மூல இணைப்பும் Windows கண்காணிப்பு/தானியங்கி தொடக்கக் குறிப்புகளும். CapsLock அழுத்திப் பேசுவதற்குப் பதில் Ctrl+Space மாற்றியைக் கொண்டுவருகிறது; மறுதொடக்கத் தோல்வி, கன்சோல் சாளரங்கள், குறிகள் இல்லாமை, மீட்கப்படாத செயல்முறைகளைச் சரிசெய்கிறது.

## முக்கிய அம்சங்கள்

- உண்மையான modifier+விசை பொருத்தத்துடன் Ctrl+Space அழுத்தி மாற்றுதல்; விசையை அழுத்திப் பிடித்தால் ரத்தாகாது, சாதாரண Space பாதிக்கப்படாது
- குறியீட்டிலேயே உருவாக்கப்பட்ட தொடக்க/நிறுத்த ஒலிக் குறிகள் (கோப்புகள் தேவையில்லை); நிறுத்தற்குறிகள் மட்டுமுள்ள அமைதி செருக்கப்படாது
- இயல்புநிலை இயந்திரம் SenseVoice-க்கு மாற்றப்பட்டது (CPU-யில் விரைவும் துல்லியமும், நிறுத்தற்குறிகள் உள்ளமை); மாதிரியும் நெறிமுறையும் மாறவில்லை
- கண்காணிப்பு ஒவ்வொரு 4 s-க்கும் சரிபார்க்கிறது: செயல்முறை மர ஆரோக்கியம், BrokenPipe,துறை 6016, இணைப்பு நிலை, தோல்வியடைந்த பகுதியை மறுதொடக்கம் செய்தல்
- மகள் செயல்முறைகள் CREATE_NO_WINDOW மூலம் தொடங்குகின்றன (கருப்பு கன்சோல் சாளரம் இல்லை); மறைக்கப்பட்ட VBS தொடக்கம் மற்றும் விருப்பத் தானியங்கி தொடக்கம்

## விரைவுத் தொடக்கம்

பரிந்துரை: [மாதிரியுடன் முழுத் தொகுப்பு, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) பதிவிறக்கி கணினி இயக்ககத்திற்கு வெளியே பிரித்து `启动语音输入.bat` இயக்கவும்.
ஏதேனும் உள்ளீட்டுப் புலத்தில் **Ctrl+Space** அழுத்திப் பதிவு தொடங்கி, உரையைச் செருக மீண்டும் அழுத்தவும்.
கையேடு இணைப்பு: அதிகாரப்பூர்வ v2.6 client.zip / server.zip மற்றும் SenseVoice மாதிரியைப் பிரித்து, மூலக் கோப்புறையில் `git apply patch.diff` இயக்கவும் (அல்லது `overlay/` நகலெடுக்கவும்), பிறகு `scripts/` நிறுவல் மூலத்திற்கு நகலெடுக்கவும்.
மாதிரிப் பாதை: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## கணினி தேவைகள்

அதிகாரப்பூர்வ v2.6 client/server மற்றும் SenseVoice-Small-ONNX மாதிரி (~414 MB, மேல்நிலை வெளியீட்டிலிருந்து பதிவிறக்கம், இங்கு சேர்க்கப்படவில்லை) கொண்ட Windows.

## குறிப்புகள்

- இந்தக் களஞ்சியத்தில் மாதிரிகளும் இயக்கக் கோப்புகளும் இல்லை — மூல இணைப்புகளும் குறிப்புகளும் மட்டுமே (சில பத்து KB).
- மேல்நிலை மேம்படுத்தல்கள் overlay மாற்றங்களை மேலெழுதி மீண்டும் இணைக்க வேண்டும்; Ctrl+Space ஒதுக்கப்பட்டுள்ளது, `config_client.py` குறுக்குவழியில் மாற்றவும் (எ.கா. F9, Alt+Q).

## உரிமம் & நன்றி

மேல்நிலை HaujetZhao/CapsWriter-Offline MIT; இங்குள்ள இணைப்புகளும் குறிப்புகளும் MIT — காண்க README.md.

---

முழு விவரங்கள், திரைச் சித்திரங்கள் மற்றும் தொழில்நுட்ப குறிப்புகளுக்கு பார்க்கவும் [முழு சீன ஆவணம்](README.md)

