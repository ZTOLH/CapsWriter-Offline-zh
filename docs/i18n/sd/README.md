[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline چيني وڌايو نسخو (Ctrl + اسپيس toggle)

ڪلائنٽ ذريعو پيچ پلس ونڊوز سپروائيزر / خودڪار شروع اسڪرپٽس لاء HaujetZhao/CapsWriter-Offline v2.6. هڪ Ctrl + اسپيس toggle سان hold-CapsLock-to-talk کي تبديل ڪري ٿو، ۽ ٻيهر شروع ڪرڻ جي ناڪاميون، ڪنسول ونڊوز، غائب اشارن ۽ غير بحال عملن کي درست ڪري ٿو.

## خاصيتون

- Ctrl + اسپيس پريس-to-toggle حقيقي modifier + ڪنجي سان ملائڻ؛ ڪلي کي هٽائڻ نه ٿو منسوخ ڪري، ۽ صاف Space متاثر نه آهي
- ڪوڊ ۾ پيدا ٿيل مصنوعي شروع / اسٽاپ آڊيو اشارا (ڪابه اثاثو جي ضرورت ناهي) ؛ صرف پوائنٽونشن خاموشي داخل نه ڪئي وئي آهي
- ڊفالٽ انجڻ SenseVoice تي تبديل ٿيو (سي پي يو تي تيز ۽ وڌيڪ صحيح ، اندروني پوائنٽونشن) ؛ ماڊل ۽ پروٽوڪول غير محفوظ
- سپروائيزر هر 4 سيڪنڊن ۾ چيڪ ڪري ٿو: پروسيس وڻ جي صحت ، BrokenPipe ، پورٽ 6016 ، ڪنيڪشن جي حالت ، ۽ ناڪام حصو ٻيهر شروع ڪيو
- ٻارن کي CREATE_NO_WINDOW سان شروع ڪيو ويو (ڪنهن به ڪارو ڪنسول ونڊوز نه آهي) ؛ پوشيده VBS اسٽارٽ ۽ اختياري بوٽ خودڪار شروعات

## جلدي شروع

سفارش ڪئي وئي: [مڊل سان مڪمل بيلٽ، 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ، سسٽم ڊرائيو کان ٻاهر ڪڍو ۽ `启动语音输入.bat` هلائي.
رڪارڊنگ شروع ڪرڻ لاءِ **Ctrl + Space** کي ڪنهن به انٽ فيلڊ ۾ دٻايو ، پوءِ متن داخل ڪرڻ لاءِ ٻيهر دٻايو.
دستي پيچ: سرڪاري v2.6 client.zip / server.zip ۽ SenseVoice ماڊل کي ڪڍو، `git apply patch.diff` کي روٽ ۾ هلائي (يا `overlay/` نقل ڪريو) ، پوءِ `scripts/` کي انسٽال روٽ تي ڪاپي ڪريو.
ماڊل رستو: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## ضرورتون

ونڊوز سرڪاري v2.6 ڪلائنٽ / سرور سان گڏوگڏ SenseVoice-Small-ONNX ماڊل (~ 414 MB ، اپ اسٽريم رليز مان ڊائون لوڊ ٿيل ، هتي شامل نه آهن).

## نوٽ

- ماڊل ۽ executables هن repo ۾ نه آهن ⁇ صرف ذريعو patches ۽ scripts (ڪجهه درجن KB).
- مٿي اپڊيٽ overwrite overlay تبديليون ۽ وري-patching جي ضرورت آهي؛ Ctrl + اسپيس محفوظ آهي، `config_client.py` shortcuts ۾ ان کي ٻيهر mapping (مثال طور F9، Alt + Q).

## لائسنس ۽ ڪريڊٽ

مٿي وهڪرو HaujetZhao / CapsWriter-Offline MIT آهي؛ هتي پيچ ۽ اسڪرپٽ پڻ MIT آهن ⁇ ڏسو README.md.

---

وڌيڪ تفصيل، اسڪرين شاٽ ۽ مڪمل دستاويز لاءِ ڏسو [مڪمل آسان ٿيل چيني README](../../../README.md)

