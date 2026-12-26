[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · **لہندا پنجابی** · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline چینی بہتر ایڈیشن (Ctrl+Space ٹوگل)

HaujetZhao/CapsWriter-Offline v2.6 واسطے کلائنٹ سورس پیچ تے ونڈوز سپروائزر/آٹو سٹارٹ سکرپٹ۔ CapsLock دبا کے بولن دی تھاں Ctrl+Space ٹوگل لیاؤندا اے، تے ری سٹارٹ ناکامی، کنسول ونڈوواں، گم شدہ اشارے تے نہ بحال ہوئے عمل ٹھیک کردا اے۔

## اہم خصوصیتاں

- سچی modifier+کی میچنگ نال Ctrl+Space دبا کے بدلن؛ کی دبائی رکھن نال منسوخ نئیں ہُندا، تے سادہ Space متاثر نئیں
- کوڈ وچ بݨائے سٹارٹ/سٹاپ آڈیو اشارے (بغیر اثاثہ فائل)؛ صرف رموز والی خاموشی نئیں پائی جاندی
- ڈیفالٹ انجن SenseVoice اُتے بدلیا گیا (CPU اُتے تیز تے درست، رموز اندرونی)؛ ماڈل تے پروٹوکول نہیں بدلے
- سپروائزر ہر 4 s وچ جانچدا اے: عمل درخت دی صحت، BrokenPipe، پورٹ 6016، کنکشن حالت، تے ناکام حصہ مڑ چلاؤندا اے
- بچے دے عمل CREATE_NO_WINDOW نال چلدے نيں (کالی کنسول ونڈو نئیں)؛ لُکیا VBS سٹارٹ اپ تے اختیاری بوٹ آٹو سٹارٹ

## جلدی شروعات

تجویز: [ماڈل نال مکمل بنڈل، 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ڈاؤن لوڈ کرو، سسٹم ڈرائیو توں باہر کڈھو تے `启动语音输入.bat` چلاؤ۔
کسے وی ان پٹ فیلڈ وچ **Ctrl+Space** دبا کے ریکارڈنگ شروع کرو، مگروں متن پاؤن واسطے دوبارہ دباؤ۔
ہتھوں پیچ: سرکاری v2.6 client.zip / server.zip تے SenseVoice ماڈل کڈھو، روٹ وچ `git apply patch.diff` چلاؤ (یا `overlay/` کاپی کرو)، مگروں `scripts/` انسٹال روٹ وچ کاپی کرو۔
ماڈل راستہ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`۔

## سسٹم دیاں لوڑاں

ونڈوز، سرکاری v2.6 client/server تے SenseVoice-Small-ONNX ماڈل (~414 MB، اپ سٹریم ریلیز توں ڈاؤن لوڈ، ایتھے شامل نئیں)۔

## نوٹس

- اس ریپو وچ ماڈل تے ایگزیکیوٹیبل نئیں — صرف سورس پیچ تے سکرپٹ (چند دسیاں KB)۔
- اپ سٹریم اپ گریڈ overlay بدلے مٹا دیندے نيں تے مڑ پیچ کرنا پینڈا اے؛ Ctrl+Space راخی ہوئی اے، `config_client.py` شارٹ کٹ وچ بدلو (مثال F9، Alt+Q)۔

## لائسنس تے شکریہ

اپ سٹریم HaujetZhao/CapsWriter-Offline MIT اے؛ ایتھے دے پیچ تے سکرپٹ وی MIT — ویکھو README.md۔

---

مکمل تفصیل، سکرین شاٹ تے تکنیکی نوٹس واسطے ویکھو [مکمل چینی دستاویزات](README.md)

