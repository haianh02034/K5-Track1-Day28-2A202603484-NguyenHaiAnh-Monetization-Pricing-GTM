# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md).

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ được phép trả lời dựa trên bảng học phí, lịch khai giảng và quy trình kiểm tra trình độ đã được trung tâm phê duyệt. Khi câu hỏi thiếu dữ liệu, có mâu thuẫn hoặc nằm ngoài phạm vi (khiếu nại, xin giảm học phí, tư vấn học thuật sâu), hệ thống trả lời chưa có thông tin và chuyển ngay cho tư vấn viên trung tâm. Trung tâm có nút tắt bot bất cứ lúc nào; hiện 70% containment mới là số giả định Đề bài A, chưa có báo cáo eval thật đính kèm nên sẽ kiểm chứng trong 2 tuần pilot trước khi ký hợp đồng năm.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu thu thập gồm tin nhắn tư vấn, tên phụ huynh, số điện thoại và lịch học thử. Trước khi chạy pilot thật, sản phẩm cam kết chỉ thu trường thông tin tối thiểu để đặt lịch, ẩn danh dữ liệu nhận diện (PII) khỏi log QA, cấu hình API nhà cung cấp mô hình ở chế độ không dùng dữ liệu khách hàng để huấn luyện (zero-data-retention/opt-out) và ký thỏa thuận xử lý dữ liệu (DPA) với trung tâm.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử hội thoại và danh sách lịch học thử thuộc quyền sở hữu của trung tâm. Hệ thống cho phép trung tâm tự xuất dữ liệu định dạng CSV/JSON bất kỳ lúc nào; trường hợp ngừng cung cấp dịch vụ, startup thông báo trước và mở cửa sổ 30 ngày để trung tâm tải toàn bộ bản xuất trước khi xóa vĩnh viễn dữ liệu trên máy chủ và bản sao lưu.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Kỹ sư AI/QA lập bộ test 200 hội thoại mẫu và báo cáo containment/handoff thật trước 22/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder soạn ma trận rủi ro, quy trình xử lý sự cố và cơ chế nút dừng bot trước 23/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư backend viết runbook rollback và ngưỡng tự động chuyển người khi lỗi tăng trước 24/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File `3-cost-price.xlsx` đủ 4 lớp chi phí: 1.821đ/job hoàn thành, giá bán 6.000đ, biên gộp 69,7%, ngưỡng containment 53,1% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư vận hành dựng dashboard theo dõi containment, handoff, lịch học thử và cảnh báo lỗi trước 30/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 chỉ số (hội thoại tự xong, ca chuyển người, lịch học thử, chi phí so với ca tối) ngay bên dưới |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---:|---|
| Hội thoại AI tự xử lý xong | 2.100 / 3.000 (70%) | Cho thấy khối lượng tư vấn ngoài giờ được giải quyết mà không cần nhân viên trực |
| Ca chuyển tư vấn viên | 900 / 3.000 (30%) | Giúp trung tâm biết chính xác lượng ca khó cần bố trí nhân sự xử lý |
| Lịch học thử đặt qua trợ lý | 180 lịch | Gắn trực tiếp với đầu vào tuyển sinh của trung tâm |
| Phí dịch vụ tháng này | 12.600.000đ | So sánh trực tiếp với 18.000.000đ chi phí 2 tư vấn viên ca tối hiện tại |
