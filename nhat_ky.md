# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Trịnh Nguyễn Vương Lâm
Lớp: CNTT2

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, d.2-6) | Giữ | Đúng quy tắc đầu tệp, thẻ rộng 20rem gồm đệm và viền | Computed thẻ: `box-sizing: border-box`, rộng 320px |
| `body { ... }` (`css/style.css`, d.8-14) | Giữ | Đúng phông Manrope, cỡ 1rem, màu `#1f2a30`, nền `#f4f8f9` | `kiem_tra.py` đạt mục phông/màu; Computed: `16px` |
| `.site-header` thiếu `top: 0` (`css/style.css`, d.17-23) | Sửa | Thiếu `top: 0` nên cuộn trang không dính mép trên | `kiem_tra.py` báo lỗi d.18; thêm `top: 0` đạt 37/37 |
| `.product-list { position: relative; }` (`css/style.css`, d.70-72) | Loại bỏ | Làm 2 nhãn "SALE 30%" bay lên góc mục Sản phẩm và đè nhau | DevTools Styles thấy `.badge` bám `.product-list`; lệch ở 390px, 1280px |
| `.product-card` thiếu `position: relative` (`css/style.css`, d.75-84) | Sửa | Làm điểm tựa để nhãn "SALE 30%" nằm góc trên phải thẻ | Computed thẻ: `position: relative`; nhãn cách viền 12px |
| `.product-card { height: 22rem; }` (`css/style.css`, d.77) | Loại bỏ | Chiều cao cứng 22rem làm thẻ 3 tràn giá bán ra ngoài | Ở 390px, 1280px giá `240.000 đồng` tràn thẻ; xóa đi thì gọn |
| Cấu trúc và nội dung (`index.html`, d.1-64) | Giữ | Đủ thẻ semantic, 3 sản phẩm, đúng tên lớp tiếng Anh | `kiem_tra.py` đạt mục HTML; W3C HTML: 0 lỗi, 0 cảnh báo |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | W3C | DevTools | So yêu cầu 390px & 1280px (cuộn) |
|---|---|---|---|---|
| `.site-header` thiếu `top: 0` (`css/style.css`, d.18) | Thấy | Không | Thấy | Thấy (cuộn bị trôi) |
| `.product-list` đặt `relative` thay `.product-card` (`css/style.css`, d.71, 75) | Không | Không | Thấy | Thấy (nhãn lệch, đè nhau) |
| `.product-card` có `height: 22rem` (`css/style.css`, d.77) | Không | Không | Thấy | Thấy (thẻ 3 tràn chữ) |

## Việc dùng AI

- Đã hỏi: Giải thích lỗi `kiem_tra.py` d.18 và lỗi lệch nhãn, tràn thẻ.
- Đề xuất giữ & kiểm chứng: Thêm `top: 0`, chuyển `position: relative` sang `.product-card`, bỏ `height: 22rem`. Chạy `kiem_tra.py` đạt 37/37, khớp `yeu_cau_gui_ai.md`.
- Đề xuất loại & lý do: Không đổi màu, không thêm CSS ngoài Session 07 để đúng thiết kế.
