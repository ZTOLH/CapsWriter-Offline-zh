[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · **Ελληνικά** · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Chinese Enhanced Edition (διακόπτης Ctrl+Space)

Επίθεμα πηγαίου κώδικα πελάτη συν σενάρια επίβλεψης/αυτόματης εκκίνησης για Windows στο HaujetZhao/CapsWriter-Offline v2.6. Αντικαθιστά την κράτηση CapsLock για ομιλία με διακόπτη Ctrl+Space και διορθώνει αποτυχίες επανεκκίνησης, παράθυρα κονσόλας, ελλείποντα σήματα και μη ανακτημένες διεργασίες.

## Κύρια χαρακτηριστικά

- Εναλλαγή Ctrl+Space με πραγματική αντιστοίχιση τροποποιητή+πλήκτρου· η κράτηση δεν ακυρώνει και το απλό διάστημα δεν επηρεάζεται
- Συνθετικά ηχητικά σήματα έναρξης/λήξης παραγόμενα στον κώδικα (χωρίς πόρους)· δεν εισάγεται σιωπή μόνο με σημεία στίξης
- Προεπιλεγμένη μηχανή άλλαξε σε SenseVoice (ταχύτερη και ακριβέστερη σε CPU, ενσωματωμένη στίξη)· μοντέλα και πρωτόκολλο αμετάβλητα
- Ο επόπτης ελέγχει κάθε 4 s: υγεία δέντρου διεργασιών, BrokenPipe, θύρα 6016, κατάσταση σύνδεσης και επανεκκινεί το ελαττωματικό τμήμα
- Θυγατρικές διεργασίες με CREATE_NO_WINDOW (χωρίς μαύρα παράθυρα κονσόλας)· κρυφή αυτόματη εκκίνηση VBS και προαιρετική εκκίνηση με το σύστημα

## Γρήγορη εκκίνηση

Συνιστάται: κατεβάστε το [πλήρες πακέτο με μοντέλο, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), αποσυμπιέστε εκτός της μονάδας συστήματος και εκτελέστε `启动语音输入.bat`.
Πατήστε **Ctrl+Space** σε οποιοδήποτε πεδίο εισαγωγής για έναρξη ηχογράφησης και ξανά για εισαγωγή του κειμένου.
Χειροκίνητο επίθεμα: αποσυμπιέστε τα επίσημα client.zip / server.zip v2.6 και το μοντέλο SenseVoice, εκτελέστε `git apply patch.diff` στη ρίζα (ή αντιγράψτε το `overlay/`), μετά αντιγράψτε το `scripts/` στη ρίζα εγκατάστασης.
Διαδρομή μοντέλου: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Απαιτήσεις συστήματος

Windows με επίσημο client/server v2.6 και το μοντέλο SenseVoice-Small-ONNX (~414 MB, από τις εκδόσεις upstream, δεν περιλαμβάνεται).

## Σημειώσεις

- Μοντέλα και εκτελέσιμα δεν υπάρχουν σε αυτό το repo — μόνο επιθέματα πηγαίου κώδικα και σενάρια (λίγες δεκάδες KB).
- Οι αναβαθμίσεις upstream αντικαθιστούν τις αλλαγές overlay και απαιτούν νέο επίθεμα· το Ctrl+Space είναι δεσμευμένο, αλλάξτε το στις συντομεύσεις `config_client.py` (π.χ. F9, Alt+Q).

## Άδεια και ευχαριστίες

Το upstream HaujetZhao/CapsWriter-Offline είναι MIT· τα επιθέματα και σενάρια εδώ επίσης MIT — δείτε README.md.

---

Για όλες τις λεπτομέρειες, στιγμιότυπα και τεχνικές σημειώσεις, δείτε [Πλήρης τεκμηρίωση στα κινεζικά](README.md)

