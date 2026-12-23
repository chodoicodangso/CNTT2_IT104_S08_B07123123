# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Trịnh Nguyễn Vương Lâm
Lớp: CNTT2

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6) | Giữ | Quy tắc khởi tạo đúng yêu cầu; thẻ rộng 20rem tính cả đệm và viền | Ngăn Computed của thẻ: `box-sizing: border-box`, hình hộp ghi bề rộng 320 |
| `body { font-family: Manrope, Arial, sans-serif; ... }` (`css/style.css`, dòng 8 đến 14) | Giữ | Đúng phông Manrope, cỡ 1rem, dòng cao 1.6, màu chữ `#1f2a30`, nền `#f4f8f9` | Script báo Đạt mục phông và màu; Computed của `body`: `font-size: 16px`, `line-height: 25.6px` |
| `.site-header` thiếu `top: 0` (`css/style.css`, dòng 17 đến 23) | Sửa | Thiếu `top: 0` nên khi cuộn trang đầu trang bị trôi đi, không dính ở mép trên | `kiem_tra.py` báo Chưa đạt dòng 18 (`sticky` chưa có tọa độ); thêm `top: 0` thì đạt 37/37, cuộn vẫn dính mép trên |
| `.product-list { position: relative; }` (`css/style.css`, dòng 70 đến 72) | Loại bỏ | Đặt điểm tựa ở danh sách làm 2 nhãn "SALE 30%" bay lên góc mục Sản phẩm và đè nhau | DevTools Styles thấy `.badge` bám theo `.product-list`; ở 390 px và 1280 px nhãn lệch lên cạnh chữ "Sản phẩm" |
| `.product-card` thiếu `position: relative` (`css/style.css`, dòng 75 đến 84) | Sửa | Thêm `position: relative` vào `.product-card` để nhãn "SALE 30%" nằm đúng góc trên phải của từng thẻ giảm giá | Computed của `.product-card`: `position: relative`; hai nhãn `.badge` nằm gọn trong 2 thẻ bình (cách trên và phải 12px) |
| `.product-card { height: 22rem; }` (`css/style.css`, dòng 77) | Loại bỏ | Cố định cao 22rem làm chữ của thẻ thứ 3 (Cốc giữ nhiệt) bị tràn ra ngoài viền dưới thẻ | Ở 390 px và 1280 px dòng giá `240.000 đồng` tràn khỏi thẻ; xóa `height: 22rem` thì chữ nằm gọn trong thẻ, không cuộn ngang |
| Toàn bộ cấu trúc thẻ và nội dung (`index.html`, dòng 1 đến 64) | Giữ | Đúng thẻ semantic, đủ 3 sản phẩm, đúng tên lớp tiếng Anh và không mất câu nào | `kiem_tra.py` báo Đạt toàn bộ mục HTML; W3C HTML: 0 lỗi, 0 cảnh báo |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| `.site-header` thiếu `top: 0` (`css/style.css`, dòng 18) | Thấy | Không | Thấy | Thấy (cuộn trang bị trôi) |
| `.product-list` đặt `position: relative` thay vì `.product-card` (`css/style.css`, dòng 71, 75) | Không | Không | Thấy | Thấy (2 nhãn lệch góc và đè nhau) |
| `.product-card` cố định `height: 22rem` (`css/style.css`, dòng 77) | Không | Không | Thấy | Thấy (thẻ 3 tràn chữ ra ngoài) |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Giải thích lỗi `kiem_tra.py` ở dòng 18 và kiểm tra lý do nhãn SALE 30% bị lệch, thẻ thứ 3 bị tràn chữ.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Thêm `top: 0` cho `.site-header`, chuyển `position: relative` từ `.product-list` sang `.product-card`, xóa `height: 22rem` ở `.product-card`. Kiểm chứng bằng `python kiem_tra.py` (đạt 37/37) và đối chiếu từng mục trong `yeu_cau_gui_ai.md`.
- Đề xuất tôi loại, và vì sao: Không thêm thuộc tính ngoài Session 07 (như `scroll-margin-top`) và không đổi màu/cỡ chữ để giữ đúng bản thiết kế của Thảo.
