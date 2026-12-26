[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · **ಕನ್ನಡ** · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline ಚೀನೀ ಸುಧಾರಿತ ಆವೃತ್ತಿ (Ctrl+Space ಬದಲಾವಣೆ)

HaujetZhao/CapsWriter-Offline v2.6 ಗಾಗಿ ಕ್ಲೈಂಟ್ ಮೂಲ ಪ್ಯಾಚ್ ಮತ್ತು Windows ಮೇಲ್ವಿಚಾರಕ/ಸ್ವಯಂ-ಪ್ರಾರಂಭ ಸ್ಕ್ರಿಪ್ಟ್. CapsLock ಹಿಡಿದು ಮಾತನಾಡುವುದರ ಬದಲು Ctrl+Space ಬದಲಾವಣೆ ತರುತ್ತದೆ ಮತ್ತು ಮರುಪ್ರಾರಂಭ ವಿಫಲತೆ, ಕನ್ಸೋಲ್ ಗಿಡುಗಳು, ಸಂಕೇತಗಳ ಕೊರತೆ ಮತ್ತು ಮರಳಿ ಪಡೆಯದ ಪ್ರಕ್ರಿಯೆಗಳನ್ನು ಸರಿಪಡಿಸುತ್ತದೆ.

## ಪ್ರಮುಖ ವೈಶಿಷ್ಟ್ಯಗಳು

- ನಿಜವಾದ modifier+ಕೀ ಹೊಂದಾಣಿಕೆಯೊಂದಿಗೆ Ctrl+Space ಒತ್ತಿ ಬದಲಾಯಿಸುವುದು; ಕೀ ಹಿಡಿದಿದ್ದರೆ ರದ್ದಾಗುವುದಿಲ್ಲ ಮತ್ತು ಸಾಮಾನ್ಯ Space ಪ್ರಭಾವಿತವಾಗುವುದಿಲ್ಲ
- ಕೋಡ್‌ನಲ್ಲೇ ಸೃಷ್ಟಿಸಿದ ಪ್ರಾರಂಭ/ನಿಲ್ಲಿಸುವ ಧ್ವನಿ ಸಂಕೇತಗಳು (ಆಸ್ತಿ ಫೈಲ್ ಅಗತ್ಯವಿಲ್ಲ); ಕೇವಲ ವಿರಾಮಚಿಹ್ನೆಗಳಿರುವ ಮೌನ ಸೇರಿಸಲಾಗುವುದಿಲ್ಲ
- ಡಿಫಾಲ್ಟ್ ಎಂಜಿನ್ SenseVoice ಗೆ ಬದಲಾಯಿಸಲಾಗಿದೆ (CPU ನಲ್ಲಿ ವೇಗವಾಗಿ ಮತ್ತು ನಿಖರವಾಗಿ, ವಿರಾಮಚಿಹ್ನೆಗಳು ಅಂತರ್ನಿರ್ಮಿತ); ಮಾದರಿ ಮತ್ತು ಪ್ರೋಟೋಕಾಲ್ ಬದಲಾಗಿಲ್ಲ
- ಮೇಲ್ವಿಚಾರಕ ಪ್ರತಿ 4 s ಗೆ ಪರಿಶೀಲಿಸುತ್ತದೆ: ಪ್ರಕ್ರಿಯೆ ಮರದ ಆರೋಗ್ಯ, BrokenPipe, ಪೋರ್ಟ್ 6016, ಸಂಪರ್ಕ ಸ್ಥಿತಿ, ಮತ್ತು ವಿಫಲ ಭಾಗವನ್ನು ಮರುಪ್ರಾರಂಭಿಸುತ್ತದೆ
- ಮಕ್ಕಳ ಪ್ರಕ್ರಿಯೆಗಳು CREATE_NO_WINDOW ನಿಂದ ಪ್ರಾರಂಭವಾಗುತ್ತವೆ (ಕಪ್ಪು ಕನ್ಸೋಲ್ ಗಿಡು ಇಲ್ಲ); ಮರೆಮಾಡಿದ VBS ಪ್ರಾರಂಭ ಮತ್ತು ಐಚ್ಛಿಕ ಬೂಟ್ ಸ್ವಯಂ-ಪ್ರಾರಂಭ

## ತ್ವರಿತ ಪ್ರಾರಂಭ

ಶಿಫಾರಸು: [ಮಾದರಿಯೊಂದಿಗೆ ಸಂಪೂರ್ಣ ಪ್ಯಾಕ್, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ಡೌನ್‌ಲೋಡ್ ಮಾಡಿ, ಸಿಸ್ಟಮ್ ಡ್ರೈವ್ ಹೊರಗೆ ತೆಗೆದು `启动语音输入.bat` ಚಲಾಯಿಸಿ.
ಯಾವುದೇ ಒಳಿನೆ ಕ್ಷೇತ್ರದಲ್ಲಿ **Ctrl+Space** ಒತ್ತಿ ಧ್ವನಿಮುದ್ರಣ ಪ್ರಾರಂಭಿಸಿ, ಪಠ್ಯ ಸೇರಿಸಲು ಮತ್ತೆ ಒತ್ತಿ.
ಕೈಯಾರೆ ಪ್ಯಾಚ್: ಅಧಿಕೃತ v2.6 client.zip / server.zip ಮತ್ತು SenseVoice ಮಾದರಿ ತೆಗೆದು, ಮೂಲದಲ್ಲಿ `git apply patch.diff` ಚಲಾಯಿಸಿ (ಅಥವಾ `overlay/` ನಕಲಿಸಿ), ನಂತರ `scripts/` ಸ್ಥಾಪನೆ ಮೂಲಕ್ಕೆ ನಕಲಿಸಿ.
ಮಾದರಿ ಪಥ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## ಸಿಸ್ಟಮ್ ಅವಶ್ಯಕತೆಗಳು

ಅಧಿಕೃತ v2.6 client/server ಮತ್ತು SenseVoice-Small-ONNX ಮಾದರಿ (~414 MB, ಮೇಲ್ದರ್ಜೆಯ ಬಿಡುಗಡೆಯಿಂದ ಡೌನ್‌ಲೋಡ್, ಇಲ್ಲಿ ಸೇರಿಸಲಾಗಿಲ್ಲ) ಇರುವ Windows.

## ಟಿಪ್ಪಣಿಗಳು

- ಈ ರೆಪೋದಲ್ಲಿ ಮಾದರಿಗಳು ಮತ್ತು ಕಾರ್ಯಗತ ಫೈಲ್‌ಗಳಿಲ್ಲ — ಮೂಲ ಪ್ಯಾಚ್ ಮತ್ತು ಸ್ಕ್ರಿಪ್ಟ್ ಮಾತ್ರ (ಕೆಲವು ಡಜನ್ KB).
- ಮೇಲ್ದರ್ಜೆಯ ನವೀಕರಣ overlay ಬದಲಾವಣೆಗಳನ್ನು ಮೀರಿಸುತ್ತದೆ ಮತ್ತು ಮತ್ತೆ ಪ್ಯಾಚ್ ಅಗತ್ಯ; Ctrl+Space ಮೀಸಲಿಡಲಾಗಿದೆ, `config_client.py` ಶಾರ್ಟ್‌ಕಟ್‌ನಲ್ಲಿ ಬದಲಾಯಿಸಿ (ಉದಾ. F9, Alt+Q).

## ಪರವಾನಗಿ ಮತ್ತು ಕೃತಜ್ಞತೆ

ಮೇಲ್ದರ್ಜೆಯ HaujetZhao/CapsWriter-Offline MIT; ಇಲ್ಲಿನ ಪ್ಯಾಚ್ ಮತ್ತು ಸ್ಕ್ರಿಪ್ಟ್ ಸಹ MIT — ನೋಡಿ README.md.

---

ಸಂಪೂರ್ಣ ವಿವರ, ಸ್ಕ್ರೀನ್‌ಶಾಟ್ ಮತ್ತು ತಾಂತ್ರಿಕ ಟಿಪ್ಪಣಿಗಳಿಗಾಗಿ ನೋಡಿ [ಸಂಪೂರ್ಣ ಚೀನೀ ದಸ್ತಾವೇಜು](README.md)

