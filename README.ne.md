[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · **नेपाली** · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space टगल)

HaujetZhao/CapsWriter-Offline v2.6 का लागि क्लाइन्ट स्रोत प्याच र Windows सुपरभाइजर/अटोस्टार्ट स्क्रिप्टहरू। CapsLock थिचिराखेर बोल्ने तरिकालाई Ctrl+Space टगलले बदल्छ र पुनःसुरु असफलता, कन्सोल विन्डो, हराइरहेका संकेत र नउठेका प्रक्रियाहरू सुधार्छ।

## मुख्य विशेषताहरू

- वास्तविक modifier+key मिलानसहित Ctrl+Space टगल; थिचिराख्दा रद्द हुँदैन र साधारण Space प्रभावित हुँदैन
- कोडमै उत्पन्न सिन्थेसाइज्ड सुरु/रोक अडियो संकेतहरू (कुनै सम्पत्ति फाइल आवश्यक छैन); केवल विरामचिन्ह भएको मौनता घुसाइँदैन
- पूर्वनिर्धारित इन्जिन SenseVoice मा बदलिएको (CPU मा छिटो र सटीक, निर्मित विरामचिन्ह); मोडेल र प्रोटोकल अपरिवर्तित
- सुपरभाइजरले हरेक 4 s मा जाँच गर्छ: प्रक्रिया-रूख स्वास्थ्य, BrokenPipe, पोर्ट 6016, जडान अवस्था, र बिग्रेको भाग पुनःसुरु गर्छ
- बाल प्रक्रियाहरू CREATE_NO_WINDOW सहित सुरु (कालो कन्सोल विन्डो हुँदैन); लुकाइएको VBS अटोस्टार्ट र वैकल्पिक बुट स्टार्ट

## छिटो सुरुवात

सिफारिस: [मोडेलसहित पूर्ण बन्डल, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) डाउनलोड गरी प्रणाली ड्राइभबाहिर निकाल्नुहोस् र `启动语音输入.bat` चलाउनुहोस्।
कुनै पनि इनपुट फिल्डमा **Ctrl+Space** थिची रेकर्डिङ सुरु गर्नुहोस् र फेरि थिची पाठ घुसाउनुहोस्।
म्यानुअल प्याच: आधिकारिक v2.6 client.zip / server.zip र SenseVoice मोडेल निकाल्नुहोस्, रूटमा `git apply patch.diff` चलाउनुहोस् (वा `overlay/` कपी गर्नुहोस्), त्यसपछि `scripts/` लाई इन्स्टलेसन रूटमा कपी गर्नुहोस्।
मोडेल पथ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`।

## प्रणाली आवश्यकताहरू

आधिकारिक v2.6 क्लाइन्ट/सर्भर र SenseVoice-Small-ONNX मोडेल (~414 MB, अपस्ट्रिम रिलिजबाट डाउनलोड, यहाँ समावेश छैन) भएको Windows।

## नोटहरू

- यस रिपोमा मोडेल र exe छैनन् — केवल स्रोत प्याच र स्क्रिप्ट (केही दर्जन KB)।
- अपस्ट्रिम अपग्रेडले overlay परिवर्तन मेटाउँछ र फेरि प्याच गर्नुपर्छ; Ctrl+Space आरक्षित छ, `config_client.py` मा फेरि तोक्नुहोस् (जस्तै F9, Alt+Q)।

## इजाजतपत्र र श्रेय

अपस्ट्रिम HaujetZhao/CapsWriter-Offline MIT हो; यहाँका प्याच र स्क्रिप्ट पनि MIT हुन् — README.md हेर्नुहोस्।

---

पूर्ण विवरण, स्क्रिनसट र प्राविधिक नोटहरूका लागि हेर्नुहोस् [पूर्ण चिनियाँ कागजात](README.md)

