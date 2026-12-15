# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI trả lời tin nhắn tư vấn học phí, lịch khai giảng và đặt lịch học thử trên Zalo OA, fanpage cho trung tâm tiếng Anh. | Phần mềm | Quản lý marketing hoặc chủ trung tâm | Các phần mềm chatbot/CRM giá vài trăm nghìn đến 2 triệu/tháng |
| Câu B · nhận một phần việc đang có người làm | Dịch vụ trợ lý AI trực ca tối và cuối tuần trên Zalo OA, fanpage, tự trả lời câu hỏi chuẩn và đặt lịch học thử, chuyển ca khó cho tư vấn viên trung tâm. | Nhân sự | Chủ trung tâm / Giám đốc trung tâm | Chi phí 2 tư vấn viên ca tối (18.000.000đ/tháng theo Đề bài A) |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Trung tâm đang chi 18.000.000đ/tháng từ túi nhân sự cho 2 tư vấn viên ca tối/cuối tuần (Đề bài A). Đặt sản phẩm vào túi nhân sự giúp chủ trung tâm so trực tiếp với chi phí ca trực hiện có (ngưỡng chi 12,6 triệu/tháng dễ duyệt hơn nhiều so với túi phần mềm vốn chỉ quen mức 1–2 triệu/tháng).

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trực và trả lời tin nhắn tư vấn ngoài giờ (18h–23h và cuối tuần) về học phí, lịch khai giảng, kiểm tra trình độ và đặt lịch học thử. |
| 2. Hôm nay ai làm | Hai tư vấn viên ca tối và cuối tuần của trung tâm. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng (2 người × 9.000.000đ/tháng, Đề bài A) để xử lý 3.000 hội thoại/tháng (45% rơi vào 18h–23h và cuối tuần). |
| 4. Ai duyệt khoản đó | Chủ trung tâm hoặc Giám đốc trung tâm (người duyệt ngân sách nhân sự). |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi chuẩn về học phí, lịch khai giảng, quy trình kiểm tra trình độ | Sản phẩm nhận | Chỉ trả lời dựa trên bảng thông tin đã được trung tâm duyệt. |
| Thu thập thông tin cơ bản và đặt lịch học thử | Sản phẩm nhận | Ghi nhận khung giờ và thông tin liên hệ tối thiểu theo quy trình chuẩn. |
| Xử lý khiếu nại, tư vấn lộ trình học thuật sâu, ngoại lệ giảm giá hoặc khi phụ huynh yêu cầu gặp người | Vẫn để người | Chuyển ngay cho tư vấn viên trung tâm (biến thể HITL A). |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn trên Zalo OA hoặc fanpage mà trợ lý gửi câu trả lời cuối cùng trong phạm vi đã duyệt, không chuyển sang tư vấn viên và không phát sinh tin nhắn hỏi tiếp cần xử lý trong 24 giờ.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có; mỗi hội thoại tự giải quyết xong là một ca tư vấn mà trung tâm không phải trả công nhân viên xử lý. |
| Đếm tự động được không? Đếm bằng gì? | Có; đếm tự động bằng log phiên hội thoại (session ID, cờ chuyển người = false, khoảng lặng ≥ 24 giờ sau câu trả lời cuối). |
| Viết thành câu chặt được không? | Có; điều kiện rõ ràng (không chuyển người + im lặng 24 giờ), không phụ thuộc số lượt gọi mô hình bên trong. |
