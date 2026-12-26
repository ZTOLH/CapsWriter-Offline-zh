[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Shiinaha Daabacaadda La Kordhiyay (Ctrl+Space toggle)

Macmiilka root patch plus Windows kormeeraha / auto-start qoraallada for HaujetZhao/CapsWriter-Offline v2.6. beddelaa hold-CapsLock-to-talk la Ctrl + Space toggle, iyo hagaajinta qaladka dib u bilowga, daaqadaha console, calaamadaha maqan iyo geedi socodka aan soo kabsaday.

## Muuqaalada

- Ctrl+Space press-to-toggle oo leh modifier-ka dhabta ah + isku midka furayaasha; haynta furitaanka ma joojiso, iyo Space fudud lama saameynayo
- Calaamadaha codka ee bilaabashada / joojinta oo la isku daray oo lagu soo saaray koodh (ma loo baahna wax hanti ah); ma geliyo aamusnaan kaliya oo leh calaamad
- Mashiinka caadiga ah ee loo beddelay SenseVoice (si dhakhso leh oo sax ah CPU, calaamadeynta ku jirta); moodooyinka iyo borotokoolka aan la taaban
- Kormeeraha ayaa hubiya 4kii sekanadoodba mar: xaaladda geedka nidaamka, BrokenPipe, dekedda 6016, xaalada isku xirka, iyo dib u bilaabida qaybta guuldareysatay
- Carruurta la bilaabay CREATE_NO_WINDOW (laakin daaqadaha qalabka madow); VBS-ka qarsoon ee bilowga iyo boot-ka otomaatiga ah ee ikhtiyaarka ah

## Bilowga degdegga ah

Waxaa lagugula talinayaa: soo dejiso [buundada buuxa ee leh qaabka, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), ka saar meel ka baxsan nidaamka drive iyo ku shaqeeya `启动语音输入.bat`.
Riix **Ctrl+Space** oo ku jira goob kasta oo wax lagu galo si aad u bilowdo diiwaangelinta, ka dibna riix mar kale si aad u geliso qoraalka.
Xalka gacanta: ka saar v2.6 rasmiga ah client.zip / server.zip iyo model SenseVoice, ku ordi `git apply patch.diff` xididka (ama nuqul `overlay/`), ka dibna nuqul ZTF2Z si aad u rakibto xididka.
Wadada qaabka: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Shuruudaha

Windows oo leh macmiil / server rasmi ah v2.6 iyo model SenseVoice-Small-ONNX (~ 414 MB, laga soo dejiyey sii deynta horreysa, halkan lagama darin).

## Xogta

- Models iyo executables ma aha in repo this ⁇ kaliya source patches iyo qoraalada (a dhowr doqonnada KB).
- Cusboonaysiinta horudhaca ah waxay ku dhejinayaan isbeddelada overlay waxayna u baahan yihiin dib-u-xidh; Ctrl+Space waa la hayaa, dib ugu soo bandhigista gaabisyada `config_client.py` (tusaale ahaan F9, Alt + Q).

## Liisanka & Lacagta

Upstream HaujetZhao/CapsWriter-Offline waa MIT; baakadaha iyo qoraallada halkan sidoo kale waa MIT ⁇ arag README.md.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

