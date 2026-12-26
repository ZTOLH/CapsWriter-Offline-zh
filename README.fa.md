[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · **فارسی (ایران)** · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline ویرایش بهبودیافته چینی (تغییر با Ctrl+Space)

وصله کد منبع کارخواه به‌همراه اسکریپت‌های ناظر/راه‌اندازی خودکار ویندوز برای HaujetZhao/CapsWriter-Offline v2.6. به‌جای نگه‌داشتن CapsLock برای صحبت، تغییر Ctrl+Space را می‌آورد و خطاهای راه‌اندازی مجدد، پنجره‌های کنسول، نبود نشانه‌ها و فرآیندهای بازیابی‌نشده را رفع می‌کند.

## ویژگی‌های اصلی

- تغییر با فشار Ctrl+Space بر اساس تطابق واقعی modifier+کلید؛ نگه‌داشتن کلید لغو نمی‌کند و Space ساده تحت تأثیر قرار نمی‌گیرد
- نشانه‌های صوتی شروع/توقف سنتز شده در کد (بدون فایل دارایی)؛ سکوت دارای تنها علائم نگارش درج نمی‌شود
- موتور پیش‌فرض به SenseVoice تغییر یافت (روی CPU سریع‌تر و دقیق‌تر، علائم نگارش داخلی)； مدل و پروتکل تغییر نکرده‌اند
- ناظر هر 4 s بررسی می‌کند: سلامت درخت فرآیند، BrokenPipe، درگاه 6016، وضعیت اتصال، و بخش خراب را مجدداً راه‌اندازی می‌کند
- فرآیندهای فرزند با CREATE_NO_WINDOW اجرا می‌شوند (پنجره کنسول سیاه نیست)؛ راه‌اندازی VBS پنهان و خودکاربودن اختیاری هنگام بوت

## شروع سریع

توصیه‌شده: [بسته کامل همراه مدل، 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) را دانلود کنید، خارج از درایو سیستم استخراج و `启动语音输入.bat` را اجرا نمایید.
در هر فیلد ورودی **Ctrl+Space** بزنید تا ضبط شروع شود، سپس دوباره بزنید تا متن درج گردد.
وصله دستی: client.zip / server.zip رسمی v2.6 و مدل SenseVoice را استخراج کنید، در ریشه `git apply patch.diff` اجرا نمایید (یا `overlay/` را کپی کنید)، سپس `scripts/` را به ریشه نصب کپی کنید.
مسیر مدل: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## نیازمندی‌های سیستم

ویندوز با کارخواه/سرور رسمی v2.6 و مدل SenseVoice-Small-ONNX (~414 MB، از انتشارات بالادست دانلود می‌شود، اینجا گنجانده نشده).

## نکات

- مدل‌ها و فایل اجرایی در این مخزن نیستند — تنها وصله منبع و اسکریپت‌ها (چند ده KB).
- ارتقای بالادست تغییرات overlay را بازنویسی می‌کند و وصله مجدد می‌خواهد؛ Ctrl+Space رزرو است، آن را در میانبرهای `config_client.py` تغییر دهید (مثلاً F9، Alt+Q).

## مجوز و مشارکت‌کنندگان

بالادست HaujetZhao/CapsWriter-Offline MIT است؛ وصله‌ها و اسکریپت‌های اینجا نیز MIT — رجوع کنید به README.md.

---

برای جزئیات کامل، تصاویر و نکات فنی به [مستندات کامل چینی](README.md)

