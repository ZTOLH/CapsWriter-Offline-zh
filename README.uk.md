[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · **Українська** · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (перемикач Ctrl+Space)

Патч вихідного коду клієнта та скрипти наглядача/автозапуску для Windows для HaujetZhao/CapsWriter-Offline v2.6. Замінює утримання CapsLock на перемикач Ctrl+Space і виправляє помилки перезапуску, консольні вікна, відсутні сигнали та невідновлені процеси.

## Ключові можливості

- Перемикання Ctrl+Space з справжнім зіставленням модифікатор+клавіша; утримання не скасовує дію, а звичайний пробіл не зачіпається
- Синтезовані звукові сигнали початку/зупинки генеруються в коді (без файлів ресурсів); не вставляється тиша лише з розділовими знаками
- Типовий рушій змінено на SenseVoice (швидший і точніший на CPU, вбудована пунктуація); моделі та протокол не змінено
- Наглядач перевіряє кожні 4 с: стан дерева процесів, BrokenPipe, порт 6016, стан з'єднання та перезапускає пошкоджену частину
- Дочірні процеси запускаються з CREATE_NO_WINDOW (без чорних консольних вікон); прихований VBS-автозапуск і необов'язковий старт із системою

## Швидкий старт

Рекомендовано: завантажте [повний пакет із моделлю, 553 МБ](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), розпакуйте поза системним диском і запустіть `启动语音输入.bat`.
У будь-якому полі вводу натисніть **Ctrl+Space**, щоб почати запис, і ще раз, щоб вставити текст.
Ручнеpatched: розпакуйте офіційні client.zip / server.zip v2.6 і модель SenseVoice, виконайте `git apply patch.diff` у корені (або скопіюйте `overlay/`), потім скопіюйте `scripts/` у корінь встановлення.
Шлях до моделі: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Системні вимоги

Windows з офіційними клієнтом/сервером v2.6 і моделлю SenseVoice-Small-ONNX (~414 МБ, завантажується з релізів upstream, не входить до репозиторію).

## Примітки

- Моделі та виконувані файли відсутні в цьому репозиторії — лише патчі джерел і скрипти (кілька десятків КБ).
- Оновлення upstream перезаписують зміни overlay і вимагають повторного патчування; Ctrl+Space зарезервовано, переназначте його в `config_client.py` (напр. F9, Alt+Q).

## Ліцензія та авторство

Upstream HaujetZhao/CapsWriter-Offline — MIT; патчі й скрипти тут також MIT — див. README.md.

---

Усі деталі, скріншоти та технічні примітки див. у [Повна документація китайською](README.md)

