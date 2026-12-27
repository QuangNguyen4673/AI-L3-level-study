# AI Study: Lập kế hoạch du lịch Đà Lạt bằng 3 mức prompt

---

## Session 1: Basic Prompt

### Prompt

```text
Plan a trip to Da Lat.
```

### Output

**3-day Da Lat itinerary**

- **Day 1: City center.** Xuan Huong Lake, Lam Vien Square, Da Lat Railway Station, night market.
- **Day 2: Nature.** Tuyen Lam Lake, Truc Lam Monastery, Datanla Waterfall, a lakeside cafe.
- **Day 3: Countryside.** Cau Dat tea hills, Linh Phuoc Pagoda, buy local specialties.

**Tips:** Bring a light jacket, book accommodation early, and try banh can and hot soy milk.

### Nhận xét

AI phải tự đoán số ngày, số người, ngân sách, phương tiện và sở thích, nhưng không nói rõ là mình đang đoán. Lịch trình dùng được để tham khảo, chưa sát nhu cầu.

---

## Session 2: Instruction

### Prompt

```text
Plan a trip to Da Lat.

Yêu cầu:
- Trình bày lịch trình dạng bảng, chia Sáng / Chiều / Tối.
- Nêu rõ các giả định (assumptions) trước khi lập lịch.
- Không tự bịa giá. Nếu không có giá đã xác minh, ghi "Cần kiểm tra".
```

### Output

**Giả định**

- Chuyến đi 3 ngày 2 đêm, khởi hành và kết thúc tại Đà Lạt.
- Đi 2 người lớn, sức khỏe bình thường.
- Di chuyển bằng taxi hoặc xe công nghệ.
- Sở thích phổ thông: tham quan, ăn uống, chụp ảnh.
- Chưa biết ngân sách và nơi lưu trú.

| Ngày | Sáng | Chiều | Tối | Chi phí |
|---|---|---|---|---|
| 1 | Hồ Xuân Hương, Quảng trường Lâm Viên | Ga Đà Lạt | Chợ đêm Đà Lạt | Cần kiểm tra |
| 2 | Hồ Tuyền Lâm, Thiền viện Trúc Lâm | Thác Datanla | Ăn lẩu gà lá é | Cần kiểm tra |
| 3 | Đồi chè Cầu Đất | Chùa Linh Phước, mua đặc sản | Kết thúc chuyến đi | Cần kiểm tra |

**Cần kiểm tra trước khi đi:** giá vé, giờ mở cửa, thời tiết và tình trạng đường đèo.

### Nhận xét

Kết quả dễ đọc, các giả định được nói rõ và không có giá bịa đặt. Tuy vậy lịch trình vẫn chung chung vì AI chưa biết hoàn cảnh thật.

---

## Session 3: Instruction + Context

### Prompt

```text
Plan a trip to Da Lat.

Yêu cầu:
- Trình bày lịch trình dạng bảng, chia Sáng / Chiều / Tối.
- Nêu rõ các giả định (assumptions) trước khi lập lịch.
- Không tự bịa giá. Nếu không có giá đã xác minh, ghi "Cần kiểm tra".

Bối cảnh:
- Đi 2 ngày, 2 người.
- Ngân sách 3 triệu đồng.
- Đi xe máy.
- Thích thiên nhiên và cà phê.
- Đã đặt phòng.
```

### Output

**Giả định**

- 3 triệu là tổng cho cả 2 người, không gồm tiền phòng đã đặt và vé xe đến/về Đà Lạt.
- Chuyến đi 2 ngày trọn vẹn.
- Phòng ở gần trung tâm.
- Dùng 1 xe máy (xe riêng hoặc thuê), người lái có giấy phép phù hợp.

| Ngày | Sáng | Chiều | Tối |
|---|---|---|---|
| 1: Đồi chè và ngoại ô | Chạy xe đến Cầu Đất, ngắm đồi chè, uống cà phê view đồi | Về qua Trại Mát, ghé chùa Linh Phước, nghỉ ở một quán cà phê vườn | Ăn tối, dạo chợ đêm Đà Lạt |
| 2: Hồ và rừng thông | Hồ Tuyền Lâm, Thiền viện Trúc Lâm | Cà phê ven hồ; thác Datanla nếu đường thông và còn thời gian | Dạo hồ Xuân Hương, ăn nhẹ |

**Phân bổ ngân sách**

Đây là **mức chi tối đa tự đặt ra**, không phải giá dịch vụ.

| Khoản | Mức tối đa (2 người) |
|---|---|
| Ăn uống | 1.200.000đ |
| Cà phê | 400.000đ |
| Xăng và thuê xe | 500.000đ |
| Vé tham quan, gửi xe | 500.000đ |
| Dự phòng | 400.000đ |
| **Tổng** | **3.000.000đ** |

**Lưu ý khi đi xe máy**

- Kiểm tra phanh, lốp, đèn; mang áo ấm và áo mưa.
- Kiểm tra tình trạng đèo Prenn trước khi đi Datanla vì tuyến này từng sạt lở và phải sửa chữa trong năm 2026.
- Hạn chế chạy đường đèo khi trời tối hoặc nhiều sương.

**Cần kiểm tra:** giá vé, giá thuê xe, giờ mở cửa và quán cà phê cụ thể.

### Nhận xét

Lịch trình sát nhu cầu nhất: đúng 2 ngày, ưu tiên thiên nhiên và cà phê, tính đến xe máy, có giới hạn ngân sách và không gợi ý đặt phòng nữa.

---

## So sánh và kết luận

| Tiêu chí | Session 1 | Session 2 | Session 3 |
|---|---|---|---|
| Định dạng | Gạch đầu dòng | Bảng Sáng/Chiều/Tối | Bảng Sáng/Chiều/Tối |
| Nêu giả định | Không | Có | Có, ít phải đoán hơn |
| Xử lý giá | Không đề cập | Ghi "Cần kiểm tra" | Ghi "Cần kiểm tra", đặt mức chi tối đa |
| Phù hợp người dùng | Thấp | Trung bình | Cao |

**Kết luận:** *Instruction* quyết định cách AI trả lời (định dạng, quy tắc trung thực). *Context* quyết định nội dung có phù hợp với người hỏi hay không. Prompt tốt cần cả hai. Người dùng vẫn phải tự kiểm chứng thông tin thực tế trước khi đi.
