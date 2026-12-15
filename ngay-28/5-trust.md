# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md).

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

AI chỉ được trả lời dựa trên bộ dữ liệu đã được trung tâm duyệt như học phí, lịch khai giảng, chương trình học và quy trình đăng ký. Với câu hỏi ngoài phạm vi, dữ liệu thiếu hoặc độ tin cậy thấp, trợ lý phải thông báo cần nhân viên xác nhận và chuyển hội thoại cho tư vấn viên; không tự tạo học phí, cam kết đầu ra hoặc chính sách ưu đãi. Trung tâm có quyền tắt AI hoặc chuyển toàn bộ hội thoại sang người khi phát hiện câu trả lời sai. Trước khi triển khai rộng, cần chạy bộ eval theo từng nhóm câu hỏi và lưu log để kiểm tra.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu có thể gồm nội dung tin nhắn của phụ huynh/học viên, tên, thông tin liên hệ, nhu cầu học tập và lịch học thử. Theo thiết kế đề xuất, dữ liệu hội thoại chỉ được xử lý để cung cấp dịch vụ cho trung tâm, không được dùng để huấn luyện mô hình nếu chưa có sự đồng ý riêng bằng văn bản. Cần ký thỏa thuận xử lý dữ liệu, giới hạn quyền truy cập theo vai trò, mã hóa khi truyền/lưu và quy định thời hạn lưu/xóa. Đây là cam kết cần được xác nhận trong hợp đồng và cấu hình nhà cung cấp mô hình trước khi đưa vào vận hành, không khẳng định thay cho chính sách mặc định của nhà cung cấp.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Dữ liệu hội thoại và cấu hình thuộc quyền kiểm soát của trung tâm; hệ thống cần cung cấp chức năng xuất lịch sử hội thoại, thông tin lead và lịch học thử ở định dạng CSV/JSON trước khi kết thúc dịch vụ. Hợp đồng phải quy định thời hạn thông báo ngừng dịch vụ, thời gian để khách xuất dữ liệu, thời hạn xóa bản lưu sau khi bàn giao và đầu mối hỗ trợ. Đây là yêu cầu vận hành cần hoàn thiện trước hợp đồng thương mại; không tuyên bố đã có tính năng nếu chưa triển khai và kiểm thử.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Người phụ trách AI lập bộ eval cho FAQ tuyển sinh, đo containment và nhóm câu hỏi phải handoff; deadline 22/12/2026. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Product owner và đại diện trung tâm lập ma trận rủi ro, quy định trách nhiệm duyệt nội dung và quyền tắt AI; deadline 23/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư triển khai định nghĩa ngưỡng confidence, luật chuyển người, cảnh báo và rollback; deadline 24/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Mô hình chi phí theo đề A: tổng 3.823.392đ/tháng, 1.820,66đ/hội thoại hoàn thành; giá 8.000đ, biên lãi gộp 77,24% trước chia đối tác. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Product owner thiết kế dashboard containment, handoff, lỗi trả lời, lịch học thử, chi phí/job và doanh thu; deadline 26/12/2026. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản nháp báo cáo tháng ở bảng bên dưới, gồm số hội thoại tự xử lý, lịch học thử và doanh thu khóa học ước tính theo giả định đề A. |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---:|---|
| Hội thoại AI tự xử lý hoàn tất | 2.100/3.000 hội thoại | Cho biết khối lượng yêu cầu thường gặp được xử lý mà không cần nhân viên trực tiếp trả lời. |
| Lịch học thử được đặt qua trợ lý | 180 lịch | Là đầu ra tuyển sinh có thể theo dõi và đối chiếu với lịch tư vấn. |
| Đăng ký khóa học ước tính từ lịch học thử | 54 học viên (180 × 30%) | Giúp người duyệt hình dung lượng đăng ký tiềm năng; cần đối chiếu đăng ký thực tế, không coi toàn bộ là do AI tạo ra. |
| Doanh thu khóa học ước tính | 324.000.000đ (54 × 6.000.000đ) | Cho thấy quy mô giá trị kinh doanh liên quan đến phễu học thử; đây là ước tính theo giả định đề, không phải doanh thu được bảo đảm. |
