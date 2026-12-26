[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · **Tiếng Việt** · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# CapsWriter-Offline Phiên bản Tiếng Trung nâng cao (chuyển bằng Ctrl+Space)

Bản vá mã nguồn khách hàng kèm script giám sát/tự khởi động Windows cho HaujetZhao/CapsWriter-Offline v2.6. Thay cách giữ CapsLock để nói bằng chuyển đổi Ctrl+Space, đồng thời sửa lỗi khởi động lại, cửa sổ console, thiếu tín hiệu và tiến trình không hồi phục.

## Tính năng chính

- Nhấn Ctrl+Space để bật/tắt với khớp phím modifier+phím thực thụ; giữ phím không hủy và phím Space thường không bị ảnh hưởng
- Tín hiệu âm thanh bắt đầu/dừng được tổng hợp trong mã (không cần tệp tài nguyên); không chèn khoảng lặng chỉ có dấu câu
- Động cơ mặc định đổi sang SenseVoice (nhanh và chính xác hơn trên CPU, có dấu câu sẵn); không đổi mô hình hay giao thức
- Trình giám sát kiểm tra mỗi 4 s: sức khỏe cây tiến trình, BrokenPipe, cổng 6016, trạng thái kết nối, và khởi động lại phần lỗi
- Tiến trình con khởi chạy với CREATE_NO_WINDOW (không có cửa sổ console đen); khởi động VBS ẩn và tự khởi động khi bật máy tùy chọn

## Bắt đầu nhanh

Khuyên dùng: tải [gói đầy đủ kèm mô hình, 553 MB](https://github.com/ZTOLH/CapsWriter-Offline-zh/releases/download/v2.6.1-zh/CapsWriter-Offline-zh-win64-full-v2.6.1.zip), giải nén ngoài ổ hệ thống và chạy `启动语音输入.bat`.
Nhấn **Ctrl+Space** trong bất kỳ ô nhập nào để bắt đầu ghi âm, nhấn lại để chèn văn bản.
Vá thủ công: giải nén client.zip / server.zip v2.6 chính thức và mô hình SenseVoice, chạy `git apply patch.diff` ở thư mục gốc (hoặc chép `overlay/`), rồi chép `scripts/` vào thư mục cài đặt.
Đường dẫn mô hình: `server/CapsWriter-Offline/models/SenseVoice-Small/Sensevoice-Small-ONNX/`.

## Yêu cầu hệ thống

Windows với client/server v2.6 chính thức và mô hình SenseVoice-Small-ONNX (~414 MB, tải từ bản phát hành nguồn, không kèm ở đây).

## Lưu ý

- Kho lưu trữ không chứa mô hình và tệp thực thi — chỉ bản vá mã nguồn và script (vài chục KB).
- Nâng cấp nguồn sẽ ghi đè thay đổi overlay và cần vá lại; Ctrl+Space được dành riêng, đổi trong phím tắt `config_client.py` (vd. F9, Alt+Q).

## Giấy phép & Ghi công

Nguồn HaujetZhao/CapsWriter-Offline theo MIT; bản vá và script tại đây cũng MIT — xem README.md.

---

Để xem chi tiết, ảnh chụp màn hình và ghi chú kỹ thuật, hãy xem [Tài liệu đầy đủ bằng tiếng Trung](README.md)

