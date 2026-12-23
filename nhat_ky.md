# Nhật ký: Bình Giọt Sương

Họ tên: Trịnh Nguyễn Vương Lâm | Lớp: CNTT2

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, d.2-6) | Giữ | Đúng quy tắc đầu tệp | Computed: `border-box`, rộng 320px |
| `body { ... }` (`css/style.css`, d.8-14) | Giữ | Đúng phông, cỡ, màu thiết kế | `kiem_tra.py` đạt; Computed: `16px` |
| `.site-header` (`css/style.css`, d.17-23) | Sửa | Thiếu `top: 0`, cuộn bị trôi | `kiem_tra.py` lỗi d.18; thêm `top: 0` đạt |
| `.product-list { position: relative; }` (`css/style.css`, d.70-72) | Loại bỏ | Nhãn SALE bay lên góc mục, đè nhau | Styles: `.badge` bám `.product-list` |
| `.product-card` (`css/style.css`, d.75-84) | Sửa | Thiếu `position: relative` cho nhãn | Computed: `position: relative` |
| `.product-card { height: 22rem; }` (`css/style.css`, d.77) | Loại bỏ | Thẻ 3 tràn giá bán ra ngoài | 390px/1280px: giá tràn; xóa thì gọn |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | W3C | DevTools | So yêu cầu 390/1280px |
|---|---|---|---|---|
| `.site-header` thiếu `top: 0` (`css/style.css`, d.18) | Có | Không | Có | Có (cuộn trôi) |
| Điểm tựa `.badge` sai (`css/style.css`, d.71, 75) | Không | Không | Có | Có (nhãn đè nhau) |
| `.product-card` `height: 22rem` (`css/style.css`, d.77) | Không | Không | Có | Có (thẻ 3 tràn chữ) |

## Việc dùng AI

- Đã hỏi: Lỗi `kiem_tra.py` d.18, nhãn lệch, thẻ 3 tràn chữ.
- Giữ & kiểm chứng: Thêm `top: 0`, `position: relative` ở `.product-card`, bỏ `height: 22rem`; `kiem_tra.py` đạt 37/37.
- Loại: Không đổi màu hay thêm CSS ngoài Session 07.
