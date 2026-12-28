[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Space toggle) Waxaa loo isticmaalaa in lagu qoro qoraalka.

Daboolka macmiilka iyo qoraallada kormeeraha / otomaatiga ee Windows ee HaujetZhao/CapsWriter-Offline v2.6. Wuxuu ku beddelaa qabashada-CapsLock-to-talk oo leh Ctrl+Space toggle, wuxuuna hagaajiyaa dib u bilaabida qaladka, daaqadaha console, tilmaamaha maqan iyo geedi socodka aan la soo celin.

## Muuqaalada

- Ctrl+Space riix-to-toggle oo leh iswaafajinta dhabta ah ee wax ka beddelaadda + furaha; haysashada furaha ma baajineyso, iyo booska caadiga ah saameyn kuma yeelanayo
- Calaamadaha codka ee la soo saaray ee bilaabida/joojinta (looma baahna hanti); aamusnaan aan calaamad lahayn oo keliya lama gelin
- Mashiinka asalka ah waxaa loo beddelay SenseVoice (si dhakhso badan oo sax ahna loogu isticmaalo CPU, xarig-goyn); moodooyinka iyo borotokoolka aan la taaban
- Kormeeraha hubiyaa 4 s kasta: geed nidaamka caafimaadka, BrokenPipe, dekedda 6016, xaaladda la xidhiidha, iyo dib u bilaabo qaybtii ku guuldareystay
- Carruurta la bilaabay CREATE_NO_WINDOW (aan lahayn daaqadaha console madow); qarsoon VBS bilowga iyo ikhtiyaar ah boot autostart

## Bilowga degdegga ah

Waxaa lagugula talinayaa: soo degso [buuxinta oo dhamaystiran oo leh nooca, 553 MB] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ka soo saar drive-ka nidaamka dibaddiisa kuna ordo `启动语音输入.bat`.
Riix **Ctrl+Space** si aad u bilowdo duubista, kadibna riix mar kale si aad qoraalka u geliso.
Daboolida gacanta: soo saar rasmiga ah v2.6 client.zip / server.zip iyo nooca SenseVoice, ku ordo `git apply patch.diff` xididka (ama nuqul ka samee `overlay/`), ka dibna nuqul ka sameyso `scripts/` si aad u rakibto xididka.
Wadada tusaalaha ah: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Shuruudaha

Windows oo leh rasmi v2.6 macmiil / server oo lagu daray SenseVoice-Small-ONNX model (~ 414 MB, laga soo dejiyey sii deynta kor u kaca, halkan kuma jiraan).

## Xogta

- Moodooyinka iyo waxyaabaha la fulin karo kuma jiraan keydkan ⁇ kaliya ilaha isha iyo qoraallada (toban daraasiin KB).
- Cusbooneysiinta kor ku xusan waxay beddeleysaa isbeddelada dulsaarka waxayna u baahan tahay dib-u-habeyn; Ctrl + Space waa la hayaa, dib ugu hagaaji gaagaaban `config_client.py` (tusaale ahaan F9, Alt + Q).

## Liisanka & Lacagta

Upstream HaujetZhao/CapsWriter-Offline waa MIT; balastarrada iyo qoraallada halkan sidoo kale waa MIT ⁇ fiiri README.md.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

