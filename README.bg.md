[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · **Български** · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (превключвател Ctrl+Space)

Патч на изходния код на клиента плюс скриптове за наблюдение/автостарт за Windows към HaujetZhao/CapsWriter-Offline v2.6. Заменя задържането на CapsLock с превключвател Ctrl+Space и поправя грешки при рестарт, конзолни прозорци, липсващи сигнали и невъзстановени процеси.

## Основни функции

- Превключване с Ctrl+Space с реално съвпадение на модификатор+клавиш; задържането не отменя, а обикновеният интервал не се засяга
- Синтезирани звукови сигнали за старт/стоп, генерирани в кода (без ресурсни файлове); не се вмъква тишина само с препинателни знаци
- Подразбиращият се двигател е сменен на SenseVoice (по-бърз и точен на CPU, вградена пунктуация); моделите и протоколът са непроменени
- Наблюдателят проверява на всеки 4 s: състоянието на дървото от процеси, BrokenPipe, порт 6016, състоянието на връзката и рестартира дефектната част
- Дъщерните процеси се стартират с CREATE_NO_WINDOW (без черни конзолни прозорци); скрит VBS автостарт и опционално стартиране със системата

## Бърз старт

Препоръчително: изтеглете [пълния пакет с модел, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), распаковайте извън системния диск и стартирайте `启动语音输入.bat`.
Натиснете **Ctrl+Space** в произволно поле за въвеждане, за да започнете запис, и отново за вмъкване на текста.
Ръчен патч: распаковайте официалните client.zip / server.zip v2.6 и модела SenseVoice, изпълнете `git apply patch.diff` в корена (или копирайте `overlay/`), след това копирайте `scripts/` в корена на инсталацията.
Път към модела: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Системни изисквания

Windows с официален клиент/сървър v2.6 и модел SenseVoice-Small-ONNX (~414 MB, изтеглен от upstream изданията, не е включен тук).

## Бележки

- Модели и изпълними файлове няма в това хранилище — само патчове на изходния код и скриптове (няколко десетки KB).
- Ъпгрейдите на upstream презаписват промените в overlay и изискват повторно патчване; Ctrl+Space е запазен, преназначете го в `config_client.py` (напр. F9, Alt+Q).

## Лиценз и признание

Upstream HaujetZhao/CapsWriter-Offline е MIT; патчовете и скриптовете тук също са MIT — вижте README.md.

---

За всички подробности, екранни снимки и технически бележки вижте [Пълна документация на китайски](README.md)

