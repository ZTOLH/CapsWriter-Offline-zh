[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · **粵語** · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline 中文增強版（Ctrl+ Space 切換）

畀 HaujetZhao/CapsWriter-Offline v2.6 用嘅客戶端原始碼補丁，加 Windows 守護／開機啟動腳本。將「揸住 CapsLock 講嘢」換成 Ctrl+Space 切換，順手修好重啟失敗、控制台視窗、提示音缺失同殘留進程。

## 主要特色

- 真實修飾鍵+按鍵配對嘅 Ctrl+Space 一撳開／一撳關；揸住唔會取消，普通 Space 唔受影響
- 程式碼內合成開始／停止提示音（唔使額外素材）；得標點符號嘅靜默唔會插入
- 預設引擎轉用 SenseVoice（CPU 上更快更準，內置標點）；模型同協定無改動
- 守護進程每 4 s 檢查一次：進程樹健康、BrokenPipe、6016 埠、連線狀態，並重啟出事部分
- 子進程用 CREATE_NO_WINDOW 啟動（冇黑控制台視窗）；隱藏 VBS 啟動同可選開機自啟

## 快速開始

建議：下載[連模型完整包，553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip)，解壓去系統碟以外，執行 `启动语音输入.bat`。
喺任何輸入欄撳 **Ctrl+Space** 開始錄音，再撳一次插入文字。
手工打補丁：解壓官方 v2.6 client.zip / server.zip 同 SenseVoice 模型，喺根目錄行 `git apply patch.diff`（或複製 `overlay/`），再將 `scripts/` 複製去安裝根目錄。
模型路徑：`server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`。

## 系統要求

Windows，配官方 v2.6 client/server 同 SenseVoice-Small-ONNX 模型（約 414 MB，由上遊發行版下載，本庫唔包）。

## 注意事項

- 本庫唔包模型同執行檔——只有原始碼補丁同腳本（幾十 KB）。
- 上遊升級會覆蓋 overlay 改動，需要重新打補丁；Ctrl+Space 已保留，可喺 `config_client.py` 捷徑改（例如 F9、Alt+Q）。

## 授權同致謝

上遊 HaujetZhao/CapsWriter-Offline 係 MIT；呢度嘅補丁同腳本亦係 MIT——見 README.md。

---

更多詳情、截圖同技術說明，請睇 [完整中文文件](README.md)

