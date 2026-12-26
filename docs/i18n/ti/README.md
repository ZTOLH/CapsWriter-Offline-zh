[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline ናይ ቻይና ተወሰኸት ሕታም (Ctrl+Space toggle)

ናይ ክሊየንት ምንጪ ፓች ምስ Windows supervisor/autostart scripts for HaujetZhao/CapsWriter-Offline v2.6። ነቲ ናይ መኽፈቲ ካፕስሎክ-to-talk ብ Ctrl+Space ትብል ተኪኡ፡ ዳግም ምጅማር ዕንቅፋት፣ መስኮታት ኮንሶል፣ ዝጠፍኡ ምልክታትን ዘይተመልሱ መስርሕታትን ይፍታሕ።

## ባህርያት

- Ctrl+Space ምስ ናይ ሓቂ ተሃድሶ + ቁልፍ ምትእስሳር ምጭባጥ; እቲ ቁልፍ ብምሓዝ ኣይሰርሕን፣ ንጹህ ቦታ ድማ ኣይትንክፍ
- ብኮድ ዝተፈጥረ ውህደት ናይ ምጅማር/ማእለያ ድምጺ ምልክታት (ብዘይ ኣድላይነት ኣታዊታት) ፤ ስቕታ ናይ ጠቐመተ ነጥቢ ጥራይ ኣይኣቱን።
- ነባሪ ሞተር ናብ SenseVoice ተቐዪሩ (ብሲፒዩ ዝቐልጠፈን ቅኑዕ ዝኾነን፣ ኣብ ውሽጢ ዝተሰርሐ መቐመጢ) ፡ ሞዴላትን ፕሮቶኮልን ዘይተነከሱ
- ሓላፊ፡ ኣብ ነፍሲ ወከፍ 4 ሰከንድ: ጥዕና ናይ ኦም መስርሕ ይመርምሮ፣ ብሮክየንፒፕ፣ ፖርት 6016፣ ኩነታት ምትእስሳር፣ ነቲ ዝወደቐ ክፋል ድማ ዳግም ይጅምር
- ቆልዑ ብ CREATE_NO_WINDOW (ብጸሊም ኮንሶል መስኮት) ተጀሚሩ; ዝተደበቀ VBS ምጅማር ከምኡ'ውን ናይ ምምዝጋብ ኣውቶ-ማጅማራት

## ቀልጢፍካ ምጅማር

ምክክር፦ [ሙሉእ ባንድ ምስ ሞዴል፡ 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip] Download፣ ካብ ናይ ስርዓት ድራይቭ ወጺኡ `启动语音输入.bat` ንክትሰርሕ።
ንምስኣል ንምጅማር ኣብ ዝኾነ ናይ መእተዊ ሜዳ **Ctrl+Space** ጸቕጢ ግበር፡ ድሕሪኡ ድማ ነቲ ጽሑፍ ንምእታው ዳግም ጸቕጢ።
ናይ ኢድ ምትዕርራይ: ወግዓዊ v2.6 client.zip / server.zipን ሞዴል SenseVoiceን ኣውጺእካ፣ `git apply patch.diff` ኣብ ሱር (ወይ `overlay/` ኮፒ) ብምስራሕ፡ ድሕሪኡ `scripts/` ናብ መትከል ሱር ክትኮፕይ።
ናይ ሞዴል መገዲ: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`

## ብቕዓታት

Windows ምስ ወግዓዊ v2.6 ክሊየን/ሰርቨር + SenseVoice-Small-ONNX ሞዴል (~414 MB፡ ካብ ቅድሚት ዝወጸ ወጽዓታት ዝተወከበ፡ ኣብዚ ኣይተካተተ)

## ትሕዝቶ

- ሞዴላትን ተኻይዳትን ኣብዚ repo ⁇ ናይ ምንጪ ፓችታትን ስክሪፕትታትን ጥራይ (ገለ ደርዘን KB) ኣይኮኑን።
- ንቅድሚት ዝካየድ ዘሎ ምዕባለታት ናይ ምትዕርራይ ለውጢታት ይጽሓፍን ዳግም ክጥመቕን የድልዮ፣ Ctrl+Space ተዳልዩ፡ ኣብ `config_client.py` ቅጽበታዊ መገዲ (ለምሳሌ F9, Alt+Q) እንደገና ይቐይሮ።

## ፍቃድ & ክሬዲት

Upstream HaujetZhao/CapsWriter-Offline MIT እዩ፤ ኣብዚ ድማ ፓችታትን ስክሪፕትን MIT እዮም ⁇ README.md ርአ

---

ንዝያዳ ዝርዝር ሓበሬታ፡ ስክሪን ምስረታትን ምሉእ ሰነድን፡ ኣብ [ምሉእ ቀሊል ቻይንኛ README](../../../README.md)

