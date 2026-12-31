[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline Chinese Enhanced Edition (Ctrl+Spaces toggle) ናይ ቻይንኛ ዝተመሓየሸ ሕታም

ናይ ደንበኛ ምንጪ ምትዕርራይ ምስ ናይ ዊንዶውስ ሓላዊ/ኣውቶስታርት ስክሪፕት ን HaujetZhao/CapsWriter-Offline v2.6. ናይ Ctrl+Space ምቅይያር ብምጥቃም ናይ Hold-CapsLock-to-talk ይትካእ፡ ከምኡ'ውን ናይ ዳግመ ምጅማር ውድቀታት፣ ናይ ኮንሶል መስኮት፣ ዝጎደሉ መረዳእታታትን ዘይተመለሱ ስርሓትን የዐርይ።

## ባህርያት

- Ctrl+Space-press-to-toggle with real modifier+key matching; ነቲ ቁልፊ ምሓዝ ኣይሰርዝን፣ ከምኡ'ውን ስፕሊን ስፓይስ ኣይትንከፍን
- ኣብ ኮድ ዝተፈጥሩ ናይ ድምጺ ምልክታት ምጅማር/ምቁራጽ (ኣታዊታት ኣየድልዩን) ፡ ናይ ምልክት-ነገር ጥራይ ዝምታ ኣይክተኣታቶን እዩ
- ናይ ነባሪ ሞተር ናብ SenseVoice ተቐይሩ (ዝቐልጠፈን ኣብ ሲፒዩ ዝሓየለን፣ ዝተተኽለ ምልክታት ነጥቢ) ፡ ሞዴላትን ፕሮቶኮልን ዘይተተንከፉ
- ሓላፊ ኣብ ነፍሲ ወከፍ 4 ሰከንድ ይምርምሮ: ናይ መስርሕ ኦም ጥዕና፡ BrokenPipe፡ ወደብ 6016፡ ኩነታት ምትእስሳር፡ ከምኡ'ውን እቲ ዝፈሸለ ክፋል ዳግም ይጅምር
- ቆልዑት ብ CREATE_NO_WINDOW ተጀሚሮም (ጸሊም ኮንሶል መስኮት የብሉን) ፡ ዝተሓብአ VBS ምጅማር ከምኡ'ውን ብምርጫ ናይ ቡት ኣውቶስታርት

## ቀልጢፍካ ምጅማር

ዝፍቀደሉ፦ ነቲ [ሙሉእ ቅጥዒ ምስ ሞዴል፡ 553 ሜጋባይት] ((https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip) ፡ ካብቲ ናይ ስርዓት ድራይቭ ኣውጺእካ `启动语音输入.bat` ኣካይድ።
ምዝገባ ንምጅማር ኣብ ዝኾነ ናይ ምእታው ሜዳ **Ctrl+Space** ጸዓኑ፡ ነቲ ጽሑፍ ንምእታው ድማ ደጊምኩም ጸዓኑ።
ናይ ኢድ ምትዕርራይ: ወግዓዊ v2.6 client.zip / server.zip ን SenseVoice ሞዴል ኣውጺእካ `git apply patch.diff` ኣብ ሱር (ወይ `overlay/` ቅዳሕ) ኣካይድ፡ ድሕሪኡ `scripts/` ናብ ሱር መትከል ቅዳሕ ግበር።
ናይ ሞዴል መንገዲ፡ `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`

## ብቕዓታት

ዊንዶውስ ምስ ወግዓዊ v2.6 ክላይንት/ሰርቨር ብ SenseVoice-Small-ONNX ሞዴል (~414 ሜጋባይት፣ ካብ ናይ ቅድሚት ዝወጽኡ ሕታማት ዝተወረደ፣ ኣብዚ ኣይካተተን) ።

## ትሕዝቶ

- ሞዴላትን ዝፍፀሙ ሰነዳትን ኣብዚ ሪፖ ኣይርከቡን ⁇ ናይ ምንጪ ቅጥዕታትን ስክሪፕት (ውሑዳት ዓሰርተታት ኪ.ባ) ጥራይ እዮም።
- ኣብ ላዕሊ ዘሎ ምምሕያሻት ንለውጢታት ልዕል ይጽሕፎን ዳግማይ ምትዕርራይ የድልዮን። Ctrl+Space ዝተሓለወ እዩ፡ ኣብ `config_client.py` shortcuts (ለምሳሌ F9, Alt+Q) ዳግመ-ምጥቃም።

## ፍቃድ & ክሬዲት

Upstream HaujetZhao/CapsWriter-Offline ናይ MIT እዩ፤ ኣብ'ዚ ዝርከቡ ፓችታትን ስክሪፕትታትን እውን ናይ MIT እዮም ⁇ README.md ተመልከት።

---

ንዝያዳ ዝርዝር ሓበሬታ፡ ስክሪን ምስረታትን ምሉእ ሰነድን፡ ኣብ [ምሉእ ቀሊል ቻይንኛ README](../../../README.md)

