[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline چيني بهتر ٿيل ايڊيشن (Ctrl+اسپيس ٽوگل)

HaujetZhao/CapsWriter-Offline v2.6 لاءِ ڪلائنٽ سورس پيچ پلس ونڊوز سپروائيزر / آٽو اسٽارٽ اسڪرپٽ. Ctrl+Space ٽوگل سان hold-CapsLock-to-talk کي تبديل ڪري ٿو ، ۽ ناڪاميءَ کي بحال ڪري ٿو ، ڪنسول ونڊوز ، غائب اشارو ۽ غير بحال ٿيل عمل.

## خاصيتون

- Ctrl+Space پريس-to-toggle with real modifier+key matching؛ ڪيڊ کي رکندي منسوخ نه ڪيو ويندو آهي، ۽ سادي اسپيس متاثر نه ٿيندي آهي
- ڪوڊ ۾ ٺاهيل آڊيو شروع / اسٽاپ اشارا (ڪابه اثاثن جي ضرورت ناهي) ؛ صرف نشاندهي وارو خاموشي داخل نه ڪئي وئي آهي
- ڊفالٽ انجڻ SenseVoice ڏانهن تبديل ڪيو ويو (سي پي يو تي وڌيڪ تيز ۽ وڌيڪ صحيح ، بلٽ ان پوائنٽيشن) ؛ ماڊل ۽ پروٽوڪول اڻ ڇڪيل
- سپروائيزر هر 4 s: عمل وڻ جي صحت، BrokenPipe، پورٽ 6016، سلسلو رياست چيڪ ۽ ناڪام حصو restarts
- CREATE_NO_WINDOW سان شروع ٿيل ٻار (ڪوبه ڪارو ڪنول ونڊوز) ؛ لڪيل وي بي ايس جي شروعات ۽ اختياري بوٽ آٽو اسٽارٽ

## جلدي شروع

تجويز ڪيل: ڊائون لوڊ ڪريو [مڪمل بنڈل سان ماڊل، 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ، سسٽم ڊرائيو کان ٻاهر ڪڍو ۽ `启动语音输入.bat` هلائي.
رڪارڊنگ شروع ڪرڻ لاءِ ڪنهن به انپٽ فيلڊ ۾ **Ctrl+Space** کي دٻايو، پوءِ متن داخل ڪرڻ لاءِ ٻيهر دٻايو.
دستي پيچ: رسمي v2.6 client.zip / server.zip ۽ SenseVoice ماڊل کي ڪ extractو ، `git apply patch.diff` روٽ ۾ هلايو (يا `overlay/` نقل ڪريو) ، پوءِ `scripts/` انسٽال ڪرڻ واري روٽ تي نقل ڪريو.
ماڊل جو رستو: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## ضرورتون

ونڊوز سرڪاري v2.6 ڪلائنٽ / سرور سان گڏ SenseVoice-Small-ONNX ماڊل (~ 414 ايم بي ، اپ اسٽريم رليز مان ڊائون لوڊ ڪيو ويو ، هتي شامل نه آهي).

## نوٽ

- ماڊل ۽ ايگزيڪيوٽبل هن ريپو ۾ نه آهن ⁇ صرف سورس پيچز ۽ اسڪرپٽ (ڪجهه درجن KB).
- اپ اسٽريم اپ گريڊ اوور لائي تبديلين کي ختم ڪري ٿو ۽ ٻيهر پيچ ڪرڻ جي ضرورت آهي. Ctrl+Space محفوظ آهي ، ان کي `config_client.py` شارٽ ڪٽس ۾ ريمپ ڪريو (مثال طور F9 ، Alt+Q).

## لائسنس ۽ ڪريڊٽ

Upstream HaujetZhao/CapsWriter-Offline MIT آهي؛ هتي پيچ ۽ اسڪرپٽ پڻ MIT آهن ⁇ README.md ڏسو.

---

وڌيڪ تفصيل، اسڪرين شاٽ ۽ مڪمل دستاويز لاءِ ڏسو [مڪمل آسان ٿيل چيني README](../../../README.md)

