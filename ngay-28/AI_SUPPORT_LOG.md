# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Phản biện Trạm 1–2: nên bán theo số học viên đăng ký khóa (outcome) hay theo hội thoại hoàn thành (usage)? | AI gợi ý bán theo % doanh thu khóa học (outcome) vì giá trần theo giá trị lên tới 32,4–81 triệu/tháng, cao hơn nhiều so với 12,6 triệu/tháng. | Từ chối | Attribution chỉ ở mức trung bình: không chứng minh được AI trực tiếp chốt đăng ký khóa học (còn phụ thuộc giáo viên dạy thử và tư vấn viên). Chọn hội thoại hoàn thành (6.000đ/job) để đo minh bạch trên log. |
| Phản biện Trạm 3: kiểm tra công thức chi phí 4 lớp và ngưỡng sống còn trong `3-cost-price.xlsx`. | AI chỉ ra phải chia tổng chi phí 3.823.392đ cho 2.100 job hoàn thành (1.821đ/job) thay vì 3.000 job thử (1.274đ/job), và đề xuất công thức ngưỡng containment 53,1% ở biến thể HITL A. | Chấp nhận | Đã kiểm chứng lại bằng công thức trong tab `cost` và `price`; mọi ô tự kiểm (xanh lá) đều báo Đạt. |
| Phản biện Trạm 4: nên chọn Sales-led hay Partner-led qua EduManager (chia 30% doanh thu)? | AI gợi ý chạy song song cả Sales-led và Partner-led ngay trong 90 ngày đầu để tăng tốc độ phủ thị trường. | Một phần | Từ chối việc chạy 2 kênh cùng lúc (vi phạm nguyên tắc đúng 1 kênh cho 90 ngày đầu và chia 30% kéo biên gộp xuống 56,7% < 60%); chấp nhận giữ Sales-led làm kênh duy nhất vì ngân sách CAC 105,3 triệu gấp 4,2 lần chi phí thật 25 triệu. |
| Phản biện Trạm 5–6: rà soát độ ngắn gọn và tính trung thực của `5-trust.md` và `ONE-PAGER.md`. | AI chỉ ra cần nói rõ 70% containment mới là số giả định Đề bài A, chưa có báo cáo eval thật, và rút gọn One-Pager xuống dưới 450 chữ. | Chấp nhận | Thành thật về khoảng trống kèm deadline cụ thể (22–30/12/2026) giúp người duyệt mua tin cậy hơn và đúng yêu cầu RUBRIC. |
