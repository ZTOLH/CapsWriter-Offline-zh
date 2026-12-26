[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# CapsWriter-Offline 中文化增強版（Ctrl+空格切換錄音）

基於 HaujetZhao/CapsWriter-Offline v2.6 的客戶端原始碼補丁 + Windows 守護/自啟動指令碼。把「按住 CapsLock 说话」改成「按一下 Ctrl+空格开始、再按一下结束」，並解決重啟失效、黑窗、無提示音、程序損壞不自愈等問題。

## 核心功能

- Ctrl+空格單擊切換錄音，真正實現修飾鍵+主鍵匹配；按住不松不誤取消，不按 Ctrl 時空格不受影響
- 開始/結束純程式碼合成提示音（叮聲），無需音訊素材；靜音時不插入標點
- 預設引擎改為 SenseVoice（CPU 更快更準、自帶標點）；不改模型與協議
- 守護程序每 4 秒自檢程序樹、BrokenPipe、6016 埠與連線狀態，異常自動重啟對應部分
- 子程序以 CREATE_NO_WINDOW 啟動，無控制檯黑窗；vbs 隱藏啟動 + 可選開機自啟

## 快速開始

推薦直接下載[完整整合包（含模型，553 MB）](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip)，解壓到非系統盤後雙擊 `启动语音输入.bat`。
在任意輸入框按 **Ctrl+空格** 開始說話，再按一下結束即可上屏。
手動打補丁：下載官方 v2.6 的 client.zip / server.zip 與 SenseVoice 模型，把 `patch.diff` 放到根目錄執行 `git apply patch.diff`（或用 `overlay/` 覆蓋），再把 `scripts/` 複製到安裝根目錄。
模型路徑：`server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`。

## 系統需求

Windows；官方 v2.6 客戶端與服務端 + SenseVoice-Small-ONNX 模型（約 414 MB，從上游 release 下載，不在本倉庫）。

## 注意事項

- 模型與 exe 不在本倉庫，僅包含原始碼補丁與指令碼（幾十 KB）。
- 升級上游客戶端會覆蓋 overlay 改動，升級後需重新打補丁；Ctrl+空格被佔用，可在 config_client.py 的 shortcuts 中改成 F9、Alt+Q 等。

## 授權與致謝

上游 HaujetZhao/CapsWriter-Offline 為 MIT；本倉庫補丁與指令碼同樣以 MIT 釋出，詳見 README.md。

---

更多細節、螢幕截圖與完整說明請見 [完整簡體中文文件](../../../README.md)

