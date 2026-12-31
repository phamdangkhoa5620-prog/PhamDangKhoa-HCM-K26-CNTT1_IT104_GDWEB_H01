# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:Phạm Đăng Khoa**
- **Lớp:CNTT1**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Claude**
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
| 1 |- **Dòng gây lỗi:** `width: 100%;` và `height: 300px;` trong quy tắc `img`| Ở mọi bề rộng, ảnh bị kéo rộng hết khung nhưng luôn cao 300px nên không giữ tỉ lệ, dễ bị méo (trên điện thoại trông bị kéo cao, trên màn hình rộng trông bị bè ngang). Ảnh nhỏ hơn khung cũng bị phóng to. |```css
  img {
    max-width: 100%;
    height: auto;
  }
  ``` |
| 2 |`@media (min-width: 768)`|Truy vấn không hợp lệ nên cả khối bị bỏ qua. Từ 768px trở lên, header và 3 ô thống kê vẫn xếp dọc. Ở 768–1023px, mỗi hàng vẫn chỉ có 1 thẻ thay vì 2. | `@media (min-width: 768px)` |
| 3 |`@media (min-width: 1024px)` đặt trước khối 768px|Sau khi sửa lỗi 2, từ 1024px cả hai truy vấn cùng đúng. `flex-basis: 48%` viết sau sẽ ghi đè `23%`, nên mỗi hàng chỉ có 2 thẻ thay vì 4. | Đưa khối `768px` lên trước khối `1024px`.|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1|khoảng 358,8px |Không |
| 768px |2|khoảng 339,15px | KHông|
| 1280px |4|khoảng 270,85px |Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
