# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---:|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.820,66đ | cost, B40 |
| Giá sàn (3 ×) | 5.461,99đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 81.000.000đ/tháng | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 8.000đ/hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 77,24% | price, B21 |
| Ngưỡng sống còn | 39,83% containment | price, B34 |
| Eval hiện tại | 70% containment theo đề A | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---:|---|
| Chi phí AI một job, không cache (USD) | 0,05 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274,46đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm tự tiếp nhận 900 hội thoại không được AI xử lý hoàn tất; startup chỉ cung cấp công cụ và chuyển tiếp đúng người, không nhận trách nhiệm tư vấn thay trung tâm nên không cộng chi phí 6 phút xử lý mỗi ca vào giá vốn của startup.

## Giá trần: chọn cách nào

- Lý do chọn: Chọn cách tính theo giá trị tạo ra. Theo đề A, 180 lịch học thử × 30% tỷ lệ đăng ký × 6.000.000đ học phí tạo ra giá trị doanh thu khóa học giả định 324.000.000đ/tháng; mức trần 25% là 81.000.000đ/tháng. Cách tính theo nhân công chỉ cho mức cao 12.600.000đ/tháng (70% × 18.000.000đ), nhưng chưa phản ánh giá trị tuyển sinh; giá đề xuất 16.800.000đ/tháng vẫn thấp hơn nhiều so với giá trị tạo ra. Đây là trần tham chiếu, không phải doanh thu được đảm bảo.

## Ngưỡng sống còn

- Một câu: Với giá 8.000đ/hội thoại và mục tiêu biên lãi gộp 60%, containment tối thiểu khoảng 39,83%; mức hiện tại theo đề A là 70%, cao hơn ngưỡng khoảng 30,17 điểm phần trăm. Nếu containment giảm dưới ngưỡng, cần cải thiện chất lượng trả lời hoặc điều chỉnh giá/giới hạn phạm vi trước khi mở rộng.
