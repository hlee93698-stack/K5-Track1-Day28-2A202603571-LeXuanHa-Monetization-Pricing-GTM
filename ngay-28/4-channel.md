# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 17h30 chiều thứ Sáu (hoặc ngay phút cuối cuộc họp 45 phút vào 11h30 / 16h30 hằng ngày) |
| Khách đang làm gì | Trưởng nhóm dự án (PM) vừa họp xong với nhóm hoặc khách hàng, phải ngồi gõ lại biên bản và danh sách đầu việc từ ghi chú rời rạc trước khi tan làm |
| Đang nhìn vào app, kênh nào | Vừa tắt cuộc họp trên Google Meet / Zoom / Microsoft Teams, đang mở Slack / Microsoft Teams hoặc Gmail để gửi tổng kết cho cả nhóm |

## Điểm nhúng

- Sản phẩm nằm ở: Ứng dụng tích hợp trực tiếp trên Google Calendar, Google Meet, Zoom và Microsoft Teams (cài trong 2 phút từ chợ ứng dụng Workspace/Teams), tự động tham gia theo lịch họp và đẩy biên bản hoàn chỉnh thẳng vào kênh Slack, Microsoft Teams hoặc Email ngay khi cuộc họp kết thúc.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 5.997.600 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 230,7 USD | channel, B14 |
| Ngân sách CAC | 50.186.448 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 47.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 1,07 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 69,7% | channel, B18 |

- Quy mô khách: bảng trên tính cho công ty 40 ghế, 336 cuộc họp/tháng (đề B). PLG vào bằng nhóm nhỏ: nhóm 10 người dùng thường có 80 cuộc họp/tháng, doanh thu 1.428.000đ, biên lãi gộp chỉ 37,7% nếu hạ tầng và QA vẫn 600.000đ/khách. Cần ít nhất 171 cuộc họp/khách/tháng để đạt biên 60% (channel, H11–H15), nên nhóm nhỏ là bước đầu để mở rộng ra cả công ty, không phải đích.
- Kết luận vùng chết: Doanh thu 230,7 USD/tháng nằm chính giữa vùng chết (50–1.000 USD/tháng). Dù ngân sách CAC 12 tháng (50,2 triệu) nhỉnh hơn chi phí bán hàng 47 triệu một chút (1,07 lần), mô hình Sales-led cần tới 14 tuần chu kỳ bán cộng 11,2 tháng hoàn vốn (tổng ~14,5 tháng thu hồi tiền mặt) — vượt xa runway 9 tháng và còn mất 2/7 hợp đồng ở phòng mua hàng.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: PLG
- Lý do bằng số: Với doanh thu 230,7 USD/tháng (5.997.600đ) trong vùng chết và quỹ tiền chỉ còn 9 tháng, Harbor Docs không thể chi trước 47 triệu/khách cho đội đi bán; chọn PLG để nhóm 5–10 người cài thẳng qua lịch họp đúng lúc 17h30, dùng thử miễn phí 5 biên bản rồi tự nâng cấp gói 21.000đ/biên bản hoàn thành dưới hạn mức duyệt chi của trưởng nhóm, loại bỏ hoàn toàn 12 triệu công triển khai thủ công.
- Tên công ty đối tác: Không áp dụng
- Đối tác được gì ngoài hoa hồng: Không áp dụng
- Nếu họ bỏ mình ngày mai, họ mất gì: Không áp dụng

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 10 nhóm dự án (5–15 người/nhóm) dùng thử, đạt ≥ 85% biên bản được mở/chia sẻ và tối thiểu 3 nhóm tự nâng cấp trả phí | Lê Xuân Hạ (làm tận tay onboard 10 nhóm đầu và phỏng vấn sau họp) | Đo thời gian từ lúc cài plugin đến khi nhận biên bản đầu tiên (mục tiêu < 10 phút), phân tích nguyên nhân ở 15% biên bản không được mở, và hoàn thiện bộ tài liệu bảo mật để gỡ rào cản 2/7 hợp đồng chết ở phòng mua hàng |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 50 nhóm tự cài plugin lịch họp, 15 nhóm trả phí (cỡ 10 người: ~1.020 biên bản hoàn thành/tháng, doanh thu ~21,4 triệu/tháng), trong đó ít nhất 3 nhóm mở rộng ra công ty, đạt ≥ 171 cuộc họp/tháng | Lê Xuân Hạ (tối ưu luồng kích hoạt tự phục vụ và xử lý hỗ trợ kỹ thuật) | Tự động hóa vòng lặp lan truyền qua nút chia sẻ biên bản lên Slack/Teams; theo dõi hằng tuần đèn báo sớm từ Day 27 về tỷ lệ mở biên bản (cảnh báo khi < 70%, trước ngưỡng sống còn 64,3%) và số cuộc họp mỗi khách (mốc 171 cuộc/tháng để đạt biên 60%) |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Đạt 10 công ty trả phí cỡ 336 cuộc họp/tháng (~60 triệu/tháng) với tỷ lệ giữ chân tháng thứ 3 đạt ≥ 85% | Nhóm sáng lập & phụ trách tăng trưởng (sau khi đạt chỉ số tháng 2–3) | Chỉ mở thêm gói hợp đồng năm cấp công ty khi tỷ lệ chuyển đổi self-serve đạt > 25%, biên lãi gộp giữ ≥ 65% và toàn bộ bộ bằng chứng bảo mật/eval đã hoàn tất 100% |
