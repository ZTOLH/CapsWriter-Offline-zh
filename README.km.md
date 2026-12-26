[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · **ភាសាខ្មែរ** · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (ប៊ូតុងប្ដូរ Ctrl+Space)

បំណះប្រភពកូដកម្មវិធីអតិថិជន ព្រមទាំងស្គ្រីបត្រួតពិនិត្យ/ចាប់ផ្ដើមស្វ័យប្រវត្តិសម្រាប់ Windows សម្រាប់ HaujetZhao/CapsWriter-Offline v2.6។ ជំនួសការចុច CapsLock ឱ្យជាប់ពេលនិយាយ ដោយប៊ូតុងប្ដូរ Ctrl+Space និងកែតម្រូវការបរាជ័យពេលចាប់ផ្ដើមឡើងវិញ បង្អួចកុងសូល សញ្ញាបាត់ និងដំណើរការមិនត្រឡប់មកវិញ។

## មុខងារសំខាន់ៗ

- ប្ដូរ Ctrl+Space ដោយផ្គូផ្គង modifier+key ពិតប្រាកដ; ការចុចឱ្យជាប់មិនលុបចោល ហើយ Space ធម្មតាមិនរងផលប៉ះពាល់
- សញ្ញាសំឡេងចាប់ផ្ដើម/ឈប់ដែលបង្កើតឡើងក្នុងកូដ (មិនចាំបាច់ឯកសារធនធាន); មិនបញ្ចូលភាពស្ងាត់ដែលមានតែសញ្ញាក្បៀសសរសេរ
- ប្ដូរម៉ាស៊ីនលំនាំដើមទៅ SenseVoice (លឿនជាង និងត្រឹមត្រូវជាងលើ CPU មានសញ្ញាក្បៀសសរសេរស្រាប់); ម៉ូដែល និងពិធីការមិនផ្លាស់ប្ដូរ
- អ្នកត្រួតពិនិត្យពិនិត្យរៀងរាល់ 4 s: សុខភាពដើមឈើដំណើរការ, BrokenPipe, ច្រក 6016, ស្ថានភាពតភ្ជាប់ ហើយចាប់ផ្ដើមផ្នែកខូចឡើងវិញ
- ដំណើរការកូនបើកដោយ CREATE_NO_WINDOW (គ្មានបង្អួចកុងសូលខ្មៅ); ការចាប់ផ្ដើម VBS លាក់ខ្លួន និងជម្រើសចាប់ផ្ដើមជាមួយប្រព័ន្ធ

## ចាប់ផ្តើមរហ័ស

ណែនាំ៖ ទាញយក [កញ្ចប់ពេញជាមួយម៉ូដែល 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ពន្សាយទុកក្រៅឌីសប្រព័ន្ធ ហើយដំណើរការ `启动语音输入.bat`។
ចុច **Ctrl+Space** ក្នុងប្រអប់បញ្ចូលអត្ថបទណាមួយដើម្បីចាប់ផ្ដើមថតសំឡេង ហើយចុចម្ដងទៀតដើម្បីបញ្ចូលអត្ថបទ។
បំណះដោយដៃ៖ ពន្សាយ client.zip / server.zip ផ្លូវការ v2.6 និងម៉ូដែល SenseVoice ដំណើរការ `git apply patch.diff` នៅឫស (ឬចម្លង `overlay/`) រួចចម្លង `scripts/` ទៅឫសនៃការដំឡើង។
ផ្លូវម៉ូដែល: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`។

## តម្រូវការប្រព័ន្ធ

Windows ដែលមាន client/server ផ្លូវការ v2.6 និងម៉ូដែល SenseVoice-Small-ONNX (~414 MB ទាញយកពីការចេញផ្សាយ upstream មិនបានបញ្ចូលទីនេះទេ)។

## កំណត់ចំណាំ

- ឃ្លាំងនេះមិនមានម៉ូដែល ឬឯកសារប្រតិបត្តិទេ — មានតែបំណះប្រភព និងស្គ្រីប (ប៉ុន្មានដប់ KB)។
- ការធ្វើបច្ចុប្បន្នភាព upstream នឹងសរសេរជាន់លើការផ្លាស់ប្ដូរ overlay ហើយត្រូវបំណះម្ដងទៀត។ Ctrl+Space ត្រូវបានបម្រុងទុក សូមកំណត់ផ្សេងក្នុង `config_client.py` (ឧ. F9, Alt+Q)។

## អាជ្ញាប័ណ្ណ និងការទទួលស្គាល់

upstream HaujetZhao/CapsWriter-Offline ជា MIT; បំណះ និងស្គ្រីបទីនេះក៏ជា MIT ដែរ — មើល README.md។

---

សម្រាប់ព័ត៌មានលម្អិត រូបភាពអេក្រង់ និងកំណត់ចំណាំបច្ចេកទេស សូមមើល [ឯកសារភាសាចិនពេញលេញ](README.md)

