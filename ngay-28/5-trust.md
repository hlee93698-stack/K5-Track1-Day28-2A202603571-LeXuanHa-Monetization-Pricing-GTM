# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai, và hiện chúng tôi chưa có số đo độ chính xác: báo cáo eval trên 50 cuộc họp mẫu có hạn 19/12/2026. Tỷ lệ 85% biên bản được mở hoặc chia sẻ chỉ cho thấy biên bản được dùng, không chứng minh nội dung đúng. Biên bản được tổng hợp từ bản chép lời của file ghi âm cuộc họp, và có kiểm tra chất lượng nội bộ định kỳ (200.000đ/khách/tháng). Bản dùng thử tháng 1 dự kiến gắn dấu thời gian (timestamp) ở từng quyết định, đầu việc để người đọc mở lại đúng đoạn ghi âm. Với nội dung gửi ra ngoài công ty như báo giá, điều khoản thương mại, trưởng nhóm phải tự rà soát trước khi gửi.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Nguyên tắc của chúng tôi là không: file ghi âm, bản chép lời, biên bản và danh sách người dự họp không được dùng để huấn luyện mô hình. Hiện chưa có văn bản để gửi bạn. Trước 21/12/2026, chúng tôi bổ sung vào tài liệu rủi ro và trách nhiệm: điều khoản không huấn luyện và không lưu dữ liệu (Zero Data Retention) của từng nhà cung cấp API, cách tách dữ liệu theo từng khách, và nhật ký truy cập. Chưa có văn bản này thì khách chỉ nên dùng thử với cuộc họp không chứa thông tin mật.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Dữ liệu gồm file ghi âm gốc và biên bản, nằm trên hạ tầng lưu trữ của Harbor Docs. Tự động sao lưu về Google Drive hoặc SharePoint của khách sau mỗi cuộc họp là tính năng dự kiến, chưa cam kết là đã có. Điều khoản dự kiến đưa vào hợp đồng gồm: nghĩa vụ thông báo tối thiểu 60 ngày trước khi ngừng dịch vụ, cung cấp công cụ xuất toàn bộ dữ liệu một lần và xóa vĩnh viễn bản sao trên hệ thống sau khi khách hàng xác nhận đã tải đủ.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Lê Xuân Hạ đo và xuất báo cáo eval trên 50 cuộc họp mẫu · 19/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Lê Xuân Hạ lập bảng phân định trách nhiệm, quy trình thu hồi biên bản sai, văn bản không huấn luyện / Zero Data Retention và điều khoản trả dữ liệu · 21/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Lê Xuân Hạ hoàn thiện ngưỡng cảnh báo tự động khi tỷ lệ lỗi chuyển giọng vượt mốc · 23/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Đã lập mô hình chi phí 4 lớp trong 3-cost-price.xlsx: 6.356đ/biên bản hoàn thành, giá bán 21.000đ, biên lãi gộp 69,7%, ngưỡng sống còn 64,3% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Lê Xuân Hạ nối dữ liệu tỷ lệ mở biên bản và chi phí theo tuần từ khung Day 27 · 26/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Đã thiết kế mẫu báo cáo tháng gồm 4 chỉ số vận hành và tiền tiết kiệm (bảng bên dưới) gửi COO/Trưởng phòng cuối mỗi tháng |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của họ (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số biên bản hoàn thành (có người mở/chia sẻ) | 286 biên bản (trên 336 cuộc họp) | Xác nhận sản phẩm thực sự được đội ngũ dùng sau họp, chỉ trả tiền cho phần có giá trị sử dụng |
| Tổng giờ công ghi chép tiết kiệm được | 168 giờ công / tháng | Tính trên 336 cuộc họp × 30 phút theo đề; nếu chỉ tính 286 biên bản được mở thì là 142,8 giờ. Ghi cả hai để khách tự kiểm |
| Giá trị giờ công tiết kiệm quy đổi | 25.200.000 đ / tháng | Cho phép COO thấy ngay hiệu quả hoàn vốn (tiết kiệm 25,2 triệu so với chi phí 6 triệu; tính chặt trên 286 biên bản là 21,42 triệu) |
| Chi phí sử dụng và top 3 nhóm dùng nhiều | 5.997.600 đ (Sales, PM, Vận hành) | Kiểm soát minh bạch ngân sách vận hành và biết phòng ban nào khai thác công cụ hiệu quả nhất |
