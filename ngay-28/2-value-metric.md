# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Log hệ thống xác nhận AI tạo ra biên bản và đo được 85% biên bản được mở hoặc chia sẻ, nhưng chưa chứng minh quy kết 100% giá trị tiền tiết kiệm hay doanh thu cuối do tác động của AI. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Cao | AI tự động chuyển giọng nói thành chữ sau họp, tổng hợp biên bản và gửi người tham dự mà không cần nhân sự của Harbor Docs ngồi làm thay (chỉ cần QA nội bộ gián tiếp). |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Otter.ai | Ghi âm, chuyển giọng nói thành chữ và tóm tắt biên bản cuộc họp cho cá nhân và nhóm | Seat kèm trần phút ghi âm/tháng (Hybrid) | Pro $8,33/người/tháng (trả năm, 1.200 phút) hoặc $16,99 (trả tháng); Business $19,99/người/tháng (trả năm) hoặc $30 (trả tháng) | https://otter.ai/pricing | 15/12/2026 |
| Fireflies.ai | Ghi âm, tóm tắt biên bản họp AI và tổng hợp đầu việc trên Zoom/Meet/Teams | Seat kèm giới hạn lưu trữ và AI credits (Hybrid) | Pro $10/ghế/tháng (trả năm) hoặc $18 (trả tháng); Business $19/ghế/tháng (trả năm) hoặc $29 (trả tháng); Enterprise $39/ghế/tháng | https://fireflies.ai/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage — đếm theo một biên bản hoàn thành (cuộc họp được xử lý xong và có người mở hoặc chia sẻ), thay cho mô hình cũ thu theo ghế (120.000đ/ghế/tháng).
2. Attribution và autonomy, bằng chứng: Autonomy ở mức Cao (AI tự hoàn tất quy trình sau họp, đạt 85% tỷ lệ mở/chia sẻ) và Attribution ở mức Trung bình (đo được trực tiếp tỷ lệ sử dụng biên bản trên log, nhưng không đo quy kết trực tiếp doanh thu nên chưa đủ cơ sở bán theo Outcome).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch khỏi gợi ý của ma trận (Usage). Dù hai đối thủ quốc tế đều bán theo Seat kèm giới hạn, dữ liệu thực tế của Harbor Docs cho thấy 4 ghế dùng nặng họp nhiều gấp 5 lần 22 ghế thường (40 vs 8 cuộc/tháng) trong khi 14/40 ghế bỏ không; giữ thuần Seat khiến mỗi ghế dùng nặng lỗ 39.690đ/tháng ở giá 120.000đ và khách sẽ đòi cắt 14 ghế không dùng khi gia hạn.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid (90 ngày đầu bán thuần Usage theo biên bản hoàn thành để đội nhóm nhỏ dùng thử không bị rào cản ghế bỏ không; khi doanh nghiệp lớn muốn khóa trần ngân sách năm mới mở gói cam kết số biên bản tối thiểu).
