[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **Русский** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline — расширенная китайская сборка (Ctrl+Space)

Патч клиентского кода и скрипты Windows-супервизора/автозапуска для HaujetZhao/CapsWriter-Offline v2.6. Замена удержания CapsLock на переключение Ctrl+Space, а также исправление сбоев после перезапуска, чёрных окон, отсутствия звуковых подсказок и невосстанавливающихся процессов.

## Ключевые возможности

- Переключение записи по Ctrl+Space с настоящей проверкой модификатора; удержание не отменяет запись, обычный пробел не затрагивается
- Звуковые подсказки начала/окончания синтезируются в коде без аудиофайлов; тишина не вставляет только знак препинания
- Движок по умолчанию переключён на SenseVoice (быстрее и точнее на CPU, пунктуация встроена); модели и протокол не менялись
- Супервизор каждые 4 с проверяет дерево процессов, BrokenPipe, порт 6016 и соединение, перезапуская только сломанную часть
- Дочерние процессы запускаются с CREATE_NO_WINDOW (без чёрных консолей); скрытый запуск через VBS и опциональный автозапуск

## Быстрый старт

Рекомендуется скачать [полный пакет с моделью, 553 МБ](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), распаковать вне системного диска и запустить `启动语音输入.bat`.
Нажмите **Ctrl+Space** в любом поле ввода, чтобы начать, и ещё раз, чтобы вставить распознанный текст.
Ручная установка: распакуйте официальные v2.6 client.zip / server.zip и модель SenseVoice, выполните `git apply patch.diff` в корне (или скопируйте `overlay/`), затем `scripts/` в корень установки.
Путь к модели: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Требования

Windows, официальные клиент/сервер v2.6 и модель SenseVoice-Small-ONNX (~414 МБ, скачивается из апстрима, не входит в репозиторий).

## Примечания

- Модели и exe не входят в репозиторий — только патчи исходников и скрипты (десятки КБ).
- Обновление апстрима перезаписывает overlay и требует повторного патча; Ctrl+Space занят, переназначьте его в shortcuts файла config_client.py (например F9, Alt+Q).

## Лицензия и авторство

Апстрим HaujetZhao/CapsWriter-Offline — MIT; патчи и скрипты здесь также MIT, см. README.md.

---

Полные детали, скриншоты и технические заметки см. в [Полная документация на китайском](README.md)
