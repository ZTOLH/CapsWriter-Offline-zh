[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (מתג Ctrl+Space)

תיקון לקוד המקור של הלקוח בתוספת סקריפטי פיקוח/הפעלה אוטומטית ל־Windows עבור HaujetZhao/CapsWriter-Offline v2.6. מחליף החזקת CapsLock לדיבור במתג Ctrl+Space ומתקן כשלי הפעלה מחדש, חלונות קונסולה, אותות חסרים ותהליכים שלא שוחזרו.

## תכונות עיקריות

- מעבר Ctrl+Space עם התאמת modifier+מקש אמיתית; החזקת המקש אינה מבטלת ורווח רגיל אינו מושפע
- אותות שמע סינתטיים להתחלה/עצירה שנוצרים בקוד (ללא קבצי משאב); אין הוספת שקט שמכיל רק סימני פיסוק
- מנוע ברירת המחדל הוחלף ל־SenseVoice (מהיר ומדויק יותר על CPU, פיסוק מובנה); המודלים והפרוטוקול ללא שינוי
- המפקח בודק כל 4 שנ׳: תקינות עץ התהליכים, BrokenPipe, פורט 6016, מצב החיבור ומפעיל מחדש את הרכיב הכושל
- תהליכי משנה מופעלים עם CREATE_NO_WINDOW (ללא חלונות קונסולה שחורים); הפעלה אוטומטית מוסתרת של VBS ואפשרות עלייה עם המערכת

## התחלה מהירה

מומלץ: הורידו את [החבילה המלאה עם מודל, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), חלצו מחוץ לכונן המערכת והפעילו את `启动语音输入.bat`.
לחצו **Ctrl+Space** בכל שדה קלט להתחלת הקלטה, ושוב להוספת הטקסט.
תיקון ידני: חלצו את client.zip / server.zip הרשמיים של v2.6 ואת מודל SenseVoice, הריצו `git apply patch.diff` בשורש (או העתיקו את `overlay/`), ואז העתיקו את `scripts/` לשורש ההתקנה.
נתיב המודל: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## דרישות מערכת

Windows עם לקוח/שרת רשמיים v2.6 ומודל SenseVoice-Small-ONNX (~414 MB, מורד ממהדורות upstream, אינו כלול כאן).

## הערות

- מודלים וקבצים רצים אינם נמצאים במאגר זה — רק תיקוני קוד מקור וסקריפטים (כמה עשרות KB).
- שדרוגים של upstream דורסים את שינויי overlay ודורשים תיקון חוזר; Ctrl+Space שמור, הקצו מחדש בקיצורים של `config_client.py` (למשל F9, Alt+Q).

## רישיון וקרדיטים

ה־upstream HaujetZhao/CapsWriter-Offline הוא MIT; התיקונים והסקריפטים כאן גם כן MIT — ראו README.md.

---

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](../../../README.md)

