# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:* bùi quang đạt*
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [ ] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [ ] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 4: `height: 300px;` | Ở mọi bề rộng, ảnh có chiều cao bị ép cố định nên bị kéo dãn hoặc co méo, không giữ tỉ lệ gốc. | Đổi thành `max-width: 100%; height: auto;` để ảnh không tràn khung và giữ tỉ lệ. |
| 2 | Dòng 23: `@media (min-width: 768)` | Thiếu đơn vị `px` làm truy vấn không hợp lệ; từ 768px trở lên các quy tắc bên trong không chạy, nên `.hero` vẫn xếp dọc và ảnh vẫn rộng 100% thay vì cùng hàng với ảnh rộng 45%. | Sửa thành `@media (min-width: 768px)`. |
| 3 | Dòng 33: `flex-basis: 33.33%;` | Từ 768px trở lên, ba thẻ chiếm tổng 100% chiều ngang trước khi tính hai khoảng cách `gap`, nên không đủ chỗ trên một hàng và bị xuống dòng. | Đổi thành `flex-basis: 31%;` để chừa chỗ cho `gap` và hiển thị ba thẻ mỗi hàng. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 337.68 | Không |
| 768px | 1 | 677.51 | Không |
| 1280px | 1 | 1138.31 | Không |

Ở 768px và 1280px chỉ có 1 thẻ trên hàng đầu, chưa đạt yêu cầu 3 thẻ; phần PHA_2 trong `style.css` chưa được triển khai nên `.card` vẫn có `flex-basis: 100%`. Không phát hiện cuộn ngang ở ba kích thước đã kiểm tra.
