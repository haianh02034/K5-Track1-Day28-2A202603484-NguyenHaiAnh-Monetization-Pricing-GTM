# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md).

## Chấm hai trục

Theo tình huống giả định của Đề bài A.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Đề bài A cho containment 70% đo bằng eval/chạy thử; log phân biệt được phiên tự xong và phiên chuyển người. Tuy nhiên chưa chứng minh được AI trực tiếp chốt đăng ký khóa học (còn phụ thuộc giáo viên dạy thử và tư vấn viên). |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | AI tự xử lý xong 70% hội thoại (2.100/3.000 cuộc/tháng theo Đề bài A), nhưng vẫn còn 30% (900 cuộc) phải chuyển tư vấn viên trung tâm xử lý. |

## Hai sản phẩm thật để so

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin | Trợ lý AI tự trả lời hội thoại hỗ trợ khách hàng và chuyển ca khó cho nhân viên | Hội thoại được AI giải quyết xong (per resolution) | 0,99 USD / resolution | https://www.intercom.com/pricing | 15/12/2026 |
| Zendesk AI Agents | Tự động hóa trả lời yêu cầu khách hàng trên kênh nhắn tin | Yêu cầu được AI giải quyết xong (automated resolution) | 1,50–2,00 USD / automated resolution (mua thêm ngoài gói nền) | https://www.zendesk.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage theo job (hội thoại hoàn thành — hội thoại AI tự xử lý xong, không chuyển người và không hỏi thêm trong 24 giờ).
2. Attribution và autonomy, bằng chứng: Cả hai trục ở mức Trung bình theo Đề bài A (containment 70% đo qua eval/chạy thử, 30% vẫn chuyển người; đo được hội thoại xong nhưng không quy được doanh thu chốt khóa học cho riêng AI).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch — ở mức Attribution Trung bình và Autonomy Trung bình, tính tiền theo hội thoại hoàn thành vừa đo được minh bạch trên log (tương tự Intercom Fin), vừa tránh tranh cãi khi tính theo doanh thu đăng ký khóa học.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid (giai đoạn đầu tính thuần theo hội thoại hoàn thành để trung tâm dễ đối chiếu trực tiếp với chi phí ca tối).
