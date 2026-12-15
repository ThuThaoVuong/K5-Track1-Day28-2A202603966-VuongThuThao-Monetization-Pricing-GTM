# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI hỗ trợ trung tâm tiếng Anh trả lời câu hỏi tuyển sinh trên Zalo OA và Facebook Messenger 24/7. | phần mềm | Giám đốc hoặc chủ trung tâm, phối hợp quản lý tuyển sinh. | Phần mềm chatbot, CRM và công cụ tự động hóa chăm sóc khách hàng. |
| Câu B · nhận một phần việc đang có người làm | Dịch vụ tư vấn viên AI trực tin nhắn buổi tối, trả lời câu hỏi thường gặp và đặt lịch học thử; ca khó chuyển cho tư vấn viên của trung tâm. | nhân sự | Giám đốc hoặc chủ trung tâm, người duyệt ngân sách nhân sự và vận hành tuyển sinh. | Chi phí bố trí tư vấn viên trực tối/cuối tuần và chi phí bỏ lỡ khách tiềm năng. |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B gắn trực tiếp với túi tiền nhân sự và vận hành, nơi trung tâm đang chi 18.000.000đ/tháng cho hai tư vấn viên trực buổi tối và cuối tuần. Người duyệt có thể so sánh khoản phí AI với chi phí trực ca hiện tại và giá trị lịch học thử tạo ra, thay vì phải đánh giá một nền tảng phần mềm chung chung.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Tiếp nhận tin nhắn tư vấn tuyển sinh, giải đáp học phí/lịch khai giảng, hướng dẫn kiểm tra trình độ và đặt lịch học thử ngoài giờ. |
| 2. Hôm nay ai làm | Hai tư vấn viên của trung tâm thay phiên trực buổi tối và cuối tuần; ban ngày vẫn có đội tư vấn phụ trách. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Đề bài A giả định trung tâm trả 9.000.000đ/người/tháng cho 2 tư vấn viên, tổng 18.000.000đ/tháng. 45% trong 3.000 hội thoại, tương đương 1.350 hội thoại, đến trong khung 18h–23h và cuối tuần. |
| 4. Ai duyệt khoản đó | Giám đốc hoặc chủ trung tâm, người phê duyệt ngân sách nhân sự và chi phí vận hành tuyển sinh. |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi lặp lại về học phí, lịch khai giảng, khóa học và thông tin trung tâm. | Sản phẩm nhận | AI trả lời dựa trên bộ thông tin đã được trung tâm cung cấp và duyệt. |
| Hướng dẫn phụ huynh/học viên đăng ký kiểm tra trình độ và đặt lịch học thử. | Sản phẩm nhận | AI thu thập thông tin cần thiết và ghi nhận lịch hẹn; trung tâm cần xác nhận lịch còn chỗ. |
| Xử lý khiếu nại, tư vấn trường hợp đặc biệt, thương lượng học phí hoặc câu hỏi ngoài dữ liệu. | Vẫn để người | Chuyển hội thoại cho tư vấn viên, không tự suy đoán chính sách. |
| Tư vấn chuyên sâu và chốt đăng ký khóa học. | Vẫn để người | Tư vấn viên chịu trách nhiệm xác nhận nhu cầu, lộ trình và hợp đồng học tập. |

## Định nghĩa một job

- Một job là: Một hội thoại tư vấn được tính là hoàn thành khi AI gửi câu trả lời cuối cùng cho nhu cầu thuộc phạm vi đã duyệt, không cần tư vấn viên tiếp nhận hoặc can thiệp trong cùng hội thoại; một hội thoại chỉ được tính một lần.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Trung tâm nhận được một nhu cầu tư vấn phổ biến đã được giải đáp mà không cần nhân viên trực tiếp xử lý. |
| Đếm tự động được không? Đếm bằng gì? | Có. Đếm mã hội thoại duy nhất có trạng thái `completed_by_ai`, không có sự kiện handoff trong cùng phiên; lấy từ log hội thoại. |
| Viết thành câu chặt được không? | Có. Chỉ tính một lần khi hội thoại đạt trạng thái hoàn thành bởi AI theo định nghĩa trên; hội thoại chuyển người, lỗi hoặc chưa có câu trả lời cuối không được tính. |
