[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# (Ctrl+تشه ونجول) CapsWriter- Offline چينايي زياتول شوی چاپ

د پیرودونکي سرچینې پیچ پلس د وینډوز مشر / اتومات پیل سکرېپټونه HaujetZhao / CapsWriter-Offline v2.6 لپاره. د Ctrl + Space توګ سره د وقفې -CapsLock-to-talk ځای نیسي، او بیا پیل کولو ناکامۍ، کنسول کړکۍ، ورک شوي کیسې او غیر ترلاسه شوي پروسې حل کوي.

## ځانګړتياوې

- د سمونګر+کيلې سره يوځای کولو لپاره فشار-د-ځنډولو Ctrl + تشه؛ کيلۍ نيول بندول نه کوي، او عادي تشه اغېزمنه ده
- په کوډ کې توليد شوي پېل/پاې غږيزه نغوتۍ (نه اړين توکي)؛ يوازې د نښانو خاموشي نه ده ورننويستل شوې
- د تل لپاره انجن ته SenseVoice بدل شو (په CPU کې ګړندی او ډیر دقیق، په جوړ شوي ټکي); ماډلونه او پروتوکول نه دي
- د څارنوال هر 4 s چکونه: د پروسې ونې روغتیا، BrokenPipe، بندر 6016، اړیکه حالت، او ناکامه برخه بیا پیل کړئ
- ماشومان د CREATE_NO_WINDOW سره پیل شوي (نه تور کنسول کړکۍ)؛ پټ VBS پیل او اختیاري بوت اتومات پیل

## چټک پېل

سپارښتنه: د [د ماډل سره بشپړ بسته، 553 MB] (https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ډاونلوډ کړئ، د سیسټم ډرایو څخه بهر استخراج او `启动语音输入.bat` چلول.
د ثبتولو لپاره په هر ننوتلي ډګر کې **Ctrl+SpaceZTPBz فشار ورکړئ، بیا بيا د ليکنې دننولو لپاره فشار ورکړﺉ.
لاسي پچ: د رسمي v2.6 client.zip / server.zip او SenseVoice ماډل استخراج کړئ، په ریښو کې `git apply patch.diff` چلوئ (یا `overlay/` کاپي)، بیا نصب کولو ریښې ته `scripts/` کپی وکړئ.
د ماډل لار: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## اړتياوې

د رسمي v2.6 پیرودونکي / سرور سره وینډوز او همدارنګه SenseVoice-Small-ONNX ماډل (~ 414 MB، له پورته څخه ډاونلوډ شوي، دلته شامل نه دي).

## يادښتونه

- ماډلونه او اجرائیه په دې repo کې نه دي - یوازې د سرچینې پیچونه او سکرېپټونه (ځینې لسګونه KB).
- د پورته جریان لوړولو بدلونونه بدلوي او بیا-پچ کولو ته اړتیا لري؛ Ctrl + Space ساتل کیږي، په `config_client.py` لنډمهاله کې یې رامپي کړئ (د بیلګې په توګه F9، Alt + Q).

## منښتليک او شکريه

د پورته جریان HaujetZhao / CapsWriter-Offline MIT دی؛ پچونه او سکرېپټونه دلته هم MIT دي - وګورئ README.md.

---

د نورو معلوماتو لپاره، screenshots او بشپړ اسناد، وګورئ [بشپړ ساده چينايي README](../../../README.md)

