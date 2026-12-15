# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ | cost, B40 |
| Giá sàn (3 ×) | 5.462đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ (12.600.000đ/tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 6.000đ | price, B6 |
| Biên lãi gộp | 69,7% | price, B21 |
| Ngưỡng sống còn | 53,1% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của trung tâm xử lý 900 ca chuyển người mỗi tháng, nên khoản 5.400.000đ chuyển người không nằm trong chi phí của startup và startup chỉ chịu 450.000đ QA nội bộ.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công là 9,0–12,6 triệu/tháng (50%–70% của 18 triệu tiền 2 tư vấn viên), thấp hơn nhiều so với trần theo giá trị 32,4–81,0 triệu/tháng (10%–25% của 324 triệu doanh thu học thử); chọn trần theo nhân công (12,6 triệu/tháng, tức 6.000đ/job) vì chủ trung tâm tự kiểm được ngay trên bảng lương và không tranh cãi ai chốt được khóa học.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn là containment 53,1% để giữ biên lãi gộp 60%, trong khi eval hiện tại đạt 70,0% — dư 16,9 điểm phần trăm vùng đệm an toàn.
