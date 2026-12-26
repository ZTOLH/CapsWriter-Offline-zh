[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · **اردو** · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline چینی بہتر ایڈیشن (Ctrl+Space ٹوگل)

HaujetZhao/CapsWriter-Offline v2.6 کے لیے کلائنٹ سورس پیچ اور ونڈوز سپروائزر/آٹو اسٹارٹ اسکرپٹس۔ CapsLock دبا کر بولنے کی جگہ Ctrl+Space ٹوگل لاتا ہے، اور ری اسٹارٹ ناکامی، کنسول ونڈوز، غائب اشاروں اور غیر بحال شدہ عملوں کو ٹھیک کرتا ہے۔

## اہم خصوصیات

- حقیقی ماڈیفائر+کی میچنگ کے ساتھ Ctrl+Space دبا کر ٹوگل؛ کلید دبائے رکھنے سے منسوخ نہیں ہوتا، اور سادہ Space متاثر نہیں ہوتا
- کوڈ میں تخلیق کردہ شروع/رکنے کے آڈیو اشارے (بغیر اثاثوں); صرف رموز کے خاموشی داخل نہیں کی جاتی
- ڈیفالٹ انجن SenseVoice (CPU پر تیز اور درست، اندرونی رموز)； ماڈل اور پروٹوکول تبدیل نہیں
- سپروائزر ہر 4 s میں جانچتا ہے: عمل درخت کی صحت، BrokenPipe، پورٹ 6016، کنکشن کی حالت، اور ناکام حصے کو دوبارہ شروع کرتا ہے
- بچے کے عمل CREATE_NO_WINDOW سے چلتے ہیں (کالی کنسول ونڈو نہیں)؛ پوشیدہ VBS اسٹارٹ اپ اور اختیاری بوٹ آٹو اسٹارٹ

## فوری آغاز

تجویز کردہ: [ماڈل کے ساتھ مکمل بنڈل، 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ڈاؤن لوڈ کریں، سسٹم ڈرائیو سے باہر نکالیں اور `启动语音输入.bat` چلائیں۔
کسی بھی ان پٹ فیلڈ میں **Ctrl+Space** دبا کر ریکارڈنگ شروع کریں، پھر متن داخل کرنے کے لیے دوبارہ دبائیں۔
دستی پیچ: سرکاری v2.6 client.zip / server.zip اور SenseVoice ماڈل نکالیں، روٹ میں `git apply patch.diff` چلائیں (یا `overlay/` کاپی کریں)، پھر `scripts/` کو انسٹال روٹ میں کاپی کریں۔
ماڈل راستہ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`۔

## سسٹم کی ضروریات

ونڈوز، سرکاری v2.6 client/server اور SenseVoice-Small-ONNX ماڈل (~414 MB، اپ اسٹریم ریلیز سے ڈاؤن لوڈ، یہاں شامل نہیں)۔

## نوٹس

- اس ریپو میں ماڈل اور ایگزیکیوٹیبل نہیں — صرف سورس پیچ اور اسکرپٹس (کچھ دسیوں KB)۔
- اپ اسٹریم اپ گریڈ overlay تبدیلیاں مٹا دیتے ہیں اور دوبارہ پیچ کرنا پڑتا ہے؛ Ctrl+Space محفوظ ہے، `config_client.py` شارٹ کٹ میں بدلیں (مثلاً F9، Alt+Q)۔

## لائسنس اور سہرا

اپ اسٹریم HaujetZhao/CapsWriter-Offline MIT ہے؛ یہاں کے پیچ اور اسکرپٹس بھی MIT ہیں — دیکھیں README.md۔

---

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](README.md)

