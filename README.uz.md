[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · **Oʻzbekcha** · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space almashtirgich)

HaujetZhao/CapsWriter-Offline v2.6 uchun mijoz manba yamogʻi va Windows nazorat/avtoishga tushirish skriptlari. Gapirish uchun CapsLock ushlab turishni Ctrl+Space almashtirgichi bilan almashtiradi, qayta ishga tushish xatolari, konsol oynalari, yoʻqolgan signallar va tiklanmagan jarayonlarni tuzatadi.

## Asosiy xususiyatlar

- Haqiqiy modifier+tugma mosligi bilan Ctrl+Space almashtirish; ushlab turish bekor qilmaydi, oddiy Space taʼsirlanmaydi
- Kodda sintez qilingan boshlash/toʻxtash ovoz signallari (resurs fayllari kerak emas); faqat tinish belgilaridan iborat jimlik qoʻshilmaydi
- Standart dvigatel SenseVoice ga almashtirildi (CPU da tezroq va aniqroq, oʻrnatilgan tinish belgilari); modellar va protokol oʻzgarmagan
- Nazoratchi har 4 s tekshiradi: jarayon daraxti sogʻligʻi, BrokenPipe, 6016 porti, ulanish holati va nuqsonli qismni qayta ishga tushiradi
- Bola jarayonlar CREATE_NO_WINDOW bilan ishga tushiriladi (qora konsol oynalari yoʻq); yashirin VBS avtoishga tushirish va ixtiyoriy tizim bilan boshlash

## Tez boshlash

Tavsiya: [model bilan toʻliq toʻplam, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) yuklab oling, tizim diskidan tashqariga oching va `启动语音输入.bat` ni ishga tushiring.
Istalgan kiritish maydonida **Ctrl+Space** bosing — yozish boshlanadi, matnni kiritish uchun yana bosing.
Qoʻlda yamoq: rasmiy v2.6 client.zip / server.zip va SenseVoice modelini oching, ildizda `git apply patch.diff` ni ishga tushiring (yoki `overlay/` ni nusxalang), keyin `scripts/` ni oʻrnatish ildiziga nusxalang.
Model yoʻli: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Tizim talablari

Rasmiy v2.6 klient/server va SenseVoice-Small-ONNX modeli (~414 MB, upstream chiqarishlaridan yuklanadi, bu yerda kiritilmagan) boʻlgan Windows.

## Izohlar

- Bu repoda modellar va bajariluvchi fayllar yoʻq — faqat manba yamoqlari va skriptlar (bir necha oʻn KB).
- Upstream yangilanishlari overlay oʻzgarishlarini ustiga yozadi va qayta yamoqlash talab qilinadi; Ctrl+Space band qilingan, `config_client.py` tezkor tugmalarida qayta belgilang (mas. F9, Alt+Q).

## Litsenziya va eʼtirof

Upstream HaujetZhao/CapsWriter-Offline MIT; bu yerdagi yamoqlar va skriptlar ham MIT — README.md ga qarang.

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](README.md)

