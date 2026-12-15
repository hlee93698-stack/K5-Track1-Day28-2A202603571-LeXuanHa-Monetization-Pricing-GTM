# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được. Xoá các dòng `<!-- … -->` khi đã viết xong cũng được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng AI ghi âm và tóm tắt biên bản cuộc họp cho doanh nghiệp vừa và nhỏ. | Phần mềm | Trưởng phòng IT / Quản lý hành chính | ChatGPT 20 USD/tháng hoặc tính năng ghi chú có sẵn của Google Meet, Zoom |
| Câu B · nhận một phần việc đang có người làm | Trợ lý tự động ghi chép, tổng hợp biên bản và chốt đầu việc sau mỗi cuộc họp cho các đội dự án doanh nghiệp. | Vận hành | Giám đốc vận hành (COO) / Trưởng phòng Dự án hoặc Kinh doanh | Chi phí giờ công nhân viên ngồi viết biên bản (150.000đ/giờ) hoặc nhân sự thư ký hành chính |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B đưa Harbor Docs vào túi ngân sách vận hành thay vì túi phần mềm. Trong túi phần mềm, sản phẩm dễ bị ép giá ngang các tiện ích AI cá nhân giá rẻ; còn trong túi vận hành, COO và Trưởng phòng thấy rõ đội ngũ đang tốn 168 giờ công mỗi tháng (~25,2 triệu đồng ở mức 150.000đ/giờ) cho việc ghi chép thủ công sau 336 cuộc họp, nên dễ duyệt mức chi 5–6 triệu đồng/tháng để thu hồi nửa giờ mỗi cuộc họp.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Ghi lại nội dung thảo luận, quyết định và danh sách đầu việc (action items) sau mỗi cuộc họp dài khoảng 45 phút rồi gửi cho người tham dự. |
| 2. Hôm nay ai làm | Nhân sự dự họp (PM, trưởng nhóm hoặc thư ký kiêm nhiệm) thay phiên tự ghi chép tay rồi biên tập lại gửi qua email hoặc chat nội bộ. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 336 cuộc họp/tháng × 30 phút ghi chép = 168 giờ công/tháng, tương đương 25.200.000đ/tháng (đơn giá 150.000đ/giờ), chưa tính rủi ro gửi chậm hoặc sót đầu việc với khách hàng. |
| 4. Ai duyệt khoản đó | Trưởng bộ phận Dự án / Kinh doanh hoặc Giám đốc vận hành (COO), có phòng mua hàng và IT duyệt an toàn khi ký hợp đồng toàn công ty. |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Ghi âm, chuyển giọng nói thành văn bản và nhận diện nội dung chính sau họp | Sản phẩm nhận | Xử lý tự động sau khi cuộc họp 45 phút kết thúc (không cần xử lý trực tiếp) |
| Viết biên bản tóm tắt, liệt kê đầu việc và gửi cho người tham dự | Sản phẩm nhận | 85% biên bản tạo ra được người dự họp mở xem hoặc chia sẻ lại |
| Rà soát các điều khoản nhạy cảm trước khi gửi đối tác bên ngoài | Vẫn để người | Trưởng nhóm tự kiểm nhanh bản nháp nếu họp với khách hàng lớn |
| Theo dõi thực thi và đôn đốc tiến độ các đầu việc giữa các phòng ban | Vẫn để người | Con người chịu trách nhiệm thực hiện và nghiệm thu kết quả công việc |

## Định nghĩa một job

- Một job là: Một cuộc họp được Harbor Docs xử lý xong biên bản hoàn chỉnh sau họp và có ít nhất một người tham dự mở xem hoặc chia sẻ biên bản đó.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Khách hàng không trả tiền cho bản ghi âm thô hay một lần gọi API; họ trả cho biên bản đủ rõ để mở đọc hoặc chia sẻ. Theo đề, cuộc họp nào cũng bớt khoảng 30 phút ghi chép, nhưng Harbor Docs chỉ thu tiền khi có bằng chứng biên bản được dùng. |
| Đếm tự động được không? Đếm bằng gì? | Đếm tự động được qua log sự kiện trên hệ thống: ghi nhận cuộc họp có trạng thái `minute_opened` hoặc `minute_shared` trong vòng 7 ngày sau họp. |
| Viết thành câu chặt được không? | Có: "Sau khi cuộc họp kết thúc, hệ thống xuất xong biên bản và có tối thiểu 1 lượt mở xem hoặc chia sẻ của người tham dự mà không phải tạo lại." |
