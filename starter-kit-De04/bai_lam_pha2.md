# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:**lê gia hưng
- **Lớp:**cntt3
- **Link repository:**https://github.com/huglee1411/hakathon-1-legiahung-cntt-3
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2-4) | Mọi bề rộng (320px–1400px): ảnh bị ép/kéo giãn cố định cao 300px, mất tỉ lệ hoặc méo hình | Đổi thành `max-width: 100%; height: auto;` (và `display: block;` nếu cần) |
| 2 | `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` (dòng 16-35) | Từ 1024px trở lên (ví dụ 1280px): quy tắc `768px` ghi đè làm `.card` nhận `flex-basis: 48%` (2 thẻ/hàng thay vì 4 thẻ/hàng) | Đưa `@media (min-width: 768px)` lên trước `@media (min-width: 1024px)` |
| 3 | `.header-inner` / `.stats` thiếu `display: flex` (dòng 7-14, 22-30) | Mọi bề rộng (nếu chưa có flex từ quy tắc khác): `flex-direction` và `align-items` không có tác dụng, bố cục không xếp dọc/ngang như yêu cầu | Thêm `display: flex;` (và `flex-wrap: wrap;` cho khối thẻ nếu cần) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358px | Không |
| 768px | 2 | 353px | Không |
| 1280px | 4 | 271px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo đúng với yêu cầu Mục 4.7 (1 thẻ dưới 768px, 2 thẻ từ 768px, 4 thẻ từ 1024px và không có cuộn ngang).