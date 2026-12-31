# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:** Lâm Hữu Nghị
- **Lớp:** HCM_CNTT1_KS26
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/b7d272bb-5861-4b65-b681-99d2a6d374e2

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | height: 300px; (trong img)| Hậu quả: ở mọi bề rộng, ảnh luôn cao 300px nên bị méo, rõ nhất trên điện thoại hoặc khi thẻ hẹp.|Cách sửa: max-width: 100%; height: auto; |
| 2 | Dòng gây lỗi: @media (min-width: 768)|Hậu quả: thiếu đơn vị px nên cả khối bị bỏ qua. Từ 768px header vẫn xếp dọc, và từ 768px đến 1023px vẫn chỉ 1 thẻ mỗi hàng.  |Cách sửa: @media (min-width: 768px) |
| 3 |Dòng gây lỗi: @media (min-width: 1024px) đặt trước khối 768px |Hậu quả: sau khi sửa lỗi 2, từ 1024px cả hai truy vấn đều đúng, khối viết sau thắng nên thẻ lấy 48%. Màn 1280px chỉ có 2 thẻ mỗi hàng thay vì 3. |Cách sửa: đưa khối 768px lên trước khối 1024px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 thẻ| 351px | Không |
| 768px | 2 thẻ| 332px| Không|
| 1280px | 3 thẻ | 357px| Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
