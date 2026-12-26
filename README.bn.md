[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · **বাংলা** · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline চীনা উন্নত সংস্করণ (Ctrl+Space টগল)

HaujetZhao/CapsWriter-Offline v2.6-এর জন্য ক্লায়েন্ট সোর্স প্যাচ ও Windows সুপারভাইজার/অটোস্টার্ট স্ক্রিপ্ট। CapsLock চেপে কথা বলার বদলে Ctrl+Space টগল আনে এবং রিস্টার্ট ব্যর্থতা, কনসোল উইন্ডো, সংকেতের অভাব ও অপুনরুদ্ধারকৃত প্রক্রিয়ার সমস্যা ঠিক করে।

## মূল বৈশিষ্ট্য

- প্রকৃত মডিফায়ার+কী মিলানসহ Ctrl+Space চেপে টগল; কী চেপে ধরে রাখলে বাতিল হয় না, এবং সাধারণ Space প্রভাবিত হয় না
- কোডে তৈরি স্টার্ট/স্টপ অডিও সংকেত (অ্যাসেট লাগবে না); কেবল বিরামচিহ্নবিশিষ্ট নীরবতা ঢোকানো হয় না
- ডিফল্ট ইঞ্জিন SenseVoice (CPU-তে দ্রুত ও নিখুঁত, অন্তর্নির্মিত বিরামচিহ্ন); মডেল ও প্রোটোকল অপরিবর্তিত
- সুপারভাইজার প্রতি 4 s-এ পরীক্ষা করে: প্রক্রিয়া-বৃক্ষ স্বাস্থ্য, BrokenPipe, পোর্ট 6016, সংযোগ অবস্থা, এবং ব্যর্থ অংশ পুনরায় চালু করে
- চাইল্ড প্রক্রিয়া CREATE_NO_WINDOW দিয়ে চলে (কালো কনসোল উইন্ডো নয়); লুকানো VBS স্টার্টআপ ও ঐচ্ছিক বুট অটোস্টার্ট

## দ্রুত শুরু

সুপারিশকৃত: [মডেলসহ সম্পূর্ণ বান্ডল, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ডাউনলোড করুন, সিস্টেম ড্রাইভের বাইরে খুলুন এবং `启动语音输入.bat` চালান।
যেকোনো ইনপুট ফিল্ডে **Ctrl+Space** চেপে রেকর্ডিং শুরু করুন, তারপর টেক্স্ট ঢোকাতে আবার চাপুন।
ম্যানুয়াল প্যাচ: অফিশিয়াল v2.6 client.zip / server.zip ও SenseVoice মডেল খুলুন, রুটে `git apply patch.diff` চালান (বা `overlay/` কপি করুন), তারপর `scripts/` ইনস্টল রুটে কপি করুন।
মডেল পথ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`।

## সিস্টেম প্রয়োজনীয়তা

Windows, অফিশিয়াল v2.6 client/server এবং SenseVoice-Small-ONNX মডেল (~414 MB, আপস্ট্রিম রিলিজ থেকে ডাউনলোড, এখানে অন্তর্ভুক্ত নয়)।

## নোট

- এই রেপোতে মডেল ও এক্সিকিউটেবল নেই—কেবল সোর্স প্যাচ ও স্ক্রিপ্ট (কয়েক দশ KB)।
- আপস্ট্রিম আপগ্রেড overlay পরিবর্তন মুছে দেয় ও পুনরায় প্যাচ করতে হয়; Ctrl+Space সংরক্ষিত, `config_client.py` শর্টকটে বদলান (যেমন F9, Alt+Q)।

## লাইসেন্স ও কৃতিত্ব

আপস্ট্রিম HaujetZhao/CapsWriter-Offline MIT; এখানকার প্যাচ ও স্ক্রিপ্টও MIT — দেখুন README.md।

---

বিস্তারিত, স্ক্রিনশট ও প্রযুক্তিগত তথ্যের জন্য দেখুন [সম্পূর্ণ চীনা ডকুমেন্টেশন](README.md)

