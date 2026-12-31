[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline نسخه پیشرفته چینی (Ctrl+Space toggle)

پچ منبع مشتری به علاوه اسکریپت های سرپرستی / اتو استارت ویندوز برای HaujetZhao/CapsWriter-Offline v2.6. جایگزین نگه داشتن CapsLock-to-talk با یک سوئیچ Ctrl+Space می شود و خرابی های راه اندازی مجدد ، پنجره های کنسول ، نشانه های گمشده و فرآیندهای بازیابی نشده را برطرف می کند.

## ځانګړتياوې

- Ctrl+Space فشار برای تغییر با مطابقت اصلی اصلاح کننده+کلید؛ نگه داشتن کلید لغو نمی شود و Plain Space تحت تأثیر قرار نمی گیرد
- نشانه های صوتی شروع / توقف تولید شده در کد (بدون نیاز به دارایی ها) ؛ سکوت فقط با علامت گذاری وارد نمی شود
- موتور پیش فرض به SenseVoice تغییر داده شده است (سریع تر و دقیق تر در CPU ، علامت گذاری داخلی) ؛ مدل ها و پروتکل بدون تاثیر
- ناظر هر 4 ثانیه یکبار بررسی می کند: سلامت درخت فرآیند، BrokenPipe، پورت 6016، وضعیت اتصال و دوباره شروع بخش شکست خورده
- کودکان با CREATE_NO_WINDOW (بدون پنجره های کنسول سیاه) راه اندازی می شوند؛ شروع VBS پنهان و شروع خودکار بوت اختیاری

## چټک پېل

توصیه شده: دانلود [پول کامل با مدل، 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ، استخراج درایو سیستم و اجرای `启动语音输入.bat`.
برای شروع ضبط، **Ctrl+Space** را در هر فیلد ورودی فشار دهید و سپس برای وارد کردن متن دوباره فشار دهید.
تصحیح دستی: استخراج نسخه رسمی v2.6 client.zip / server.zip و مدل SenseVoice، اجرای `git apply patch.diff` در ریشه (یا کپی کردن `overlay/`) ، سپس کپی `scripts/` به ریشه نصب.
مسیر مدل: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`

## اړتياوې

ویندوز با نسخه رسمی v2.6 مشتری / سرور به علاوه مدل SenseVoice-Small-ONNX (~ 414 مگابایت، دانلود شده از نسخه های بالا ، در اینجا گنجانده نشده است).

## يادښتونه

- مدل ها و فایل های اجرایی در این repo نیست ⁇ فقط source patchها و اسکریپت ها (چند ده کیلو بایت)
- به روزرسانی های پیشرو تغییرات پوشش را بر روی آنها می نویسند و نیاز به اصلاح مجدد دارند؛ Ctrl+Space رزرو شده است، آن را در میانبردهای `config_client.py` (به عنوان مثال F9 ، Alt+Q) تغییر دهید.

## منښتليک او شکريه

Upstream HaujetZhao/CapsWriter-Offline MIT است؛ پچ ها و اسکریپت های اینجا نیز MIT هستند ⁇ README.md را ببینید.

---

د نورو معلوماتو لپاره، screenshots او بشپړ اسناد، وګورئ [بشپړ ساده چينايي README](../../../README.md)

