[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · **Italiano** · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Edizione Cinese Potenziata (Ctrl+Spazio)

Patch del codice client e script di supervisore/autostart Windows per HaujetZhao/CapsWriter-Offline v2.6. Sostituisce il mantenimento di CapsLock con il toggle Ctrl+Spazio e risolve riavvii non funzionanti, finestre nere, mancanza di segnali acustici e processi che non si ripristinano.

## Funzionalità principali

- Toggle Ctrl+Spazio con rilevamento reale modificatore+tasto; tenere premuto non annulla e Spazio senza Ctrl resta normale
- Segnali di inizio/fine sintetizzati nel codice (nessun file audio); il silenzio non inserisce solo punteggiatura
- Motore predefinito passato a SenseVoice (più rapido e preciso su CPU, punteggiatura integrata); modelli e protocollo invariati
- Supervisore ogni 4 s controlla albero dei processi, BrokenPipe, porta 6016 e connessioni, riavviando solo la parte guasta
- Processi figli con CREATE_NO_WINDOW (nessuna console nera); avvio nascosto via VBS e autostart opzionale

## Avvio rapido

Consigliato: scaricare il [pacchetto completo con modello, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), estrarre fuori dall'unità di sistema e avviare `启动语音输入.bat`.
Premi **Ctrl+Spazio** in un campo di testo per iniziare e di nuovo per inserire il testo.
Installazione manuale: estrai client.zip / server.zip v2.6 e il modello SenseVoice, esegui `git apply patch.diff` nella root (o copia `overlay/`), poi copia `scripts/` nella root di installazione.
Percorso modello: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Requisiti

Windows con client/server ufficiali v2.6 e modello SenseVoice-Small-ONNX (~414 MB, scaricato dall'upstream, non incluso).

## Note

- Modelli ed exe non sono in questo repo — solo patch sorgente e script (poche decine di KB).
- Aggiornare il client upstream sovrascrive overlay e richiede una nuova patch; Ctrl+Spazio è riservato, rimappalo in shortcuts di config_client.py (es. F9, Alt+Q).

## Licenza e crediti

Upstream HaujetZhao/CapsWriter-Offline è MIT; patch e script qui sono parimenti MIT, vedi README.md.

---

Per dettagli completi, screenshot e note tecniche, consultare [Documentazione completa in cinese](README.md)
