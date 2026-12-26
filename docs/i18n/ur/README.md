[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](../../../README.md)

