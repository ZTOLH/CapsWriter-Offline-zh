[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · **日本語** · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline 中国語強化版（Ctrl+Space 録音切替）

HaujetZhao/CapsWriter-Offline v2.6 のクライアントソースパッチ + Windows デーモン/自動起動スクリプトです。CapsLock 長押しを Ctrl+Space のワンタッチ切替に変更し、再起動後の無効化・黒いコンソール・通知音なし・プロセス自動復旧失敗を解消します。

## 主な機能

- Ctrl+Space ワンタッチ切替で修飾キー+主キー判定を実装。長押しでもキャンセルされず、Ctrl なしの Space 入力は通常どおり
- 開始/終了の通知音をコードで合成（音声素材不要）、無音時に句読点だけを挿入しない
- 既定エンジンを SenseVoice に変更（CPU で高速・高精度、句読点付き）、モデル・プロトコルは無変更
- デーモンが4秒ごとにプロセスツリー・BrokenPipe・6016番ポート・接続状態を検査し、該当部分だけ自動再起動
- CREATE_NO_WINDOW で子プロセスを起動（黒いコンソールなし）、VBS による隠し起動と電源投入時自動起動に対応

## クイックスタート

推奨：[モデル同梱の完全パッケージ(553 MB)](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip)をシステムドライブ以外に展開し `启动语音输入.bat` を実行します。
入力欄で **Ctrl+Space** を押して話し、もう一度押すと文字が入力されます。
手動パッチ: 公式 v2.6 の client.zip / server.zip と SenseVoice モデルを入手し、ルートで `git apply patch.diff`（または `overlay/` を上書き）、`scripts/` をインストールルートへコピーします。
モデルパス: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`。

## 動作環境

Windows、公式 v2.6 クライアント/サーバー + SenseVoice-Small-ONNX モデル（約414 MB、上流リリースから別途取得）。

## 注意事項

- モデルと exe は本リポジトリに含まれず、ソースパッチとスクリプト（数十 KB）のみです。
- 上流クライアントのアップグレードで overlay の変更が上書きされるため再パッチが必要です。Ctrl+Space が競合する場合は config_client.py の shortcuts で F9 / Alt+Q 等に変更してください。

## ライセンス・クレジット

上流 HaujetZhao/CapsWriter-Offline は MIT、本リポジトリのパッチとスクリプトも MIT — README.md 参照。

---

詳細・スクリーンショット・技術情報は [完全な中国語ドキュメント](README.md)
