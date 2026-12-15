# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra, đối chiếu lại bằng công thức trong Sheet; phép tính nào lệch thì ghi vào đây. Không trừ điểm vì dùng AI nhiều, chỉ trừ khi khai thiếu hoặc chép nguyên văn AI mà không kiểm. Xem [ví dụ](../docs/08-tram-6-one-pager-va-nop.md#ai-log).

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Value metric critique (Trạm 2) | Nên giữ thu tiền theo ghế (Seat) 150.000đ/ghế tương tự Otter.ai và Fireflies.ai để doanh thu ổn định theo tháng | Từ chối | Kiểm tra ở vùng nháp Excel cho thấy 4 ghế dùng nặng họp 40 lần/tháng (gấp 5 lần ghế thường) và 14/40 ghế không dùng; thu theo ghế tạo rủi ro cắt giảm ghế bỏ không và lỗ nặng nếu khách có nhiều người dùng nặng. Chọn Usage theo biên bản hoàn thành. |
| CFO stress test (Trạm 3) | Dùng trần giá trị 25% (6,3 triệu/tháng = 22.059đ/biên bản) thay cho trần nhân công 17,6 triệu; đặt giá 21.000đ/biên bản để vượt sàn 19.069đ, biên 69,7% và giữ ngưỡng sống còn 64,3% | Chấp nhận | Đã đối chiếu toàn bộ bằng công thức trên tab `cost` và `price` (Excel báo Đạt tất cả ô tự kiểm). Khách không cắt nhân sự nên không chứng minh được trần nhân công, còn trần giá trị dễ tự kiểm và sát thực tế. |
| GTM channel critique (Trạm 4) | Ngân sách CAC 12 tháng đạt 50,2 triệu, cao hơn chi phí bán hàng 47 triệu (1,07 lần) nên vẫn có thể chạy Sales-led nếu rút ngắn quy trình demo | Từ chối | Tính lại dòng tiền trong vùng nháp tab `channel`: với lãi gộp 4,18 triệu/tháng, thời gian hoàn vốn mất 11,2 tháng cộng chu kỳ bán 14 tuần thành 14,5 tháng — vượt xa runway 9 tháng, chưa kể 2/7 hợp đồng chết ở phòng mua hàng. Chọn PLG cho 90 ngày đầu. |
| Security & procurement review (Trạm 5) | Bổ sung trích dẫn timestamp, cam kết Zero Data Retention và sao lưu Drive/SharePoint để gỡ rào cản phòng mua hàng; ghi rõ tài sản nào đã có và phần nào còn thiếu từ Day 21–27 kèm deadline | Một phần | Chấp nhận cơ chế kỹ thuật và viết minh bạch trạng thái bộ bằng chứng trong `5-trust.md`; không tự điền số eval hay dashboard chưa có trong repo hiện tại mà gắn người làm và deadline cụ thể. |

