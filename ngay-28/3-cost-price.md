# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 6.356 đ | cost, B40 |
| Giá sàn (3 ×) | 19.069 đ / biên bản hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 22.059 đ / biên bản (tương đương 6.300.000 đ / tháng theo Giá trị) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 21.000 đ / biên bản hoàn thành | price, B6 |
| Biên lãi gộp | 69,7% | price, B21 |
| Ngưỡng sống còn | 64,3% | price, B34 |
| Eval hiện tại | 85,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,1325 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,1325 USD | cost, B20 |
| Cache tiết kiệm | 0,0% | cost, B21 |
| Tổng chi phí một tháng | 1.815.396 đ | cost, B38 |
| Chi phí mỗi job thử | 5.403 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Sản phẩm tự động xuất biên bản để người dự họp tự soát nếu cần (không bán kèm dịch vụ người viết lại trọn gói), nên phần HITL tính vào chi phí của Harbor Docs chỉ gồm QA nội bộ khoán 200.000đ/tháng.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công (50–70% của 25.200.000đ) ra 12,6–17,6 triệu đồng/tháng, trong khi trần theo giá trị (10–25% của 25.200.000đ) ra 2,52–6,30 triệu đồng/tháng; chọn trần theo Giá trị (6,3 triệu/tháng hay 22.059đ/biên bản) vì doanh nghiệp không sa thải nhân sự nên không thể kiểm chứng khoản tiết kiệm lương 17,6 triệu, còn 25% thời gian ghi chép tiết kiệm là con số khách dễ tự kiểm nhất và phù hợp mặt bằng giá công cụ họp AI.
- Giới hạn của con số này: giá trị 25.200.000đ tính trên cả 336 cuộc họp, vì đề ghi mỗi cuộc họp tiết kiệm khoảng 30 phút. Nếu khách chỉ công nhận 286 biên bản được mở, giá trị còn 21.420.000đ, trần 25% còn 18.750đ/biên bản (thấp hơn giá sàn 19.069đ) và giá 21.000đ bằng 28,0% giá trị (price, H15–H18). Vì vậy tháng 1 phải hỏi khách xem cuộc họp có biên bản không được mở có thật sự bớt giờ ghi chép không.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn để giữ biên lãi gộp 60% là tỷ lệ biên bản được mở hoặc chia sẻ đạt tối thiểu 64,3%, so với mức hiện tại 85,0% đang dư an toàn 20,7 điểm phần trăm, tính cho khách 336 cuộc họp/tháng (đồng thời vùng nháp cột G chứng minh mô hình ghế cũ 120.000đ/ghế lỗ 39.690đ cho mỗi ghế dùng nặng và gãy dưới 60% chỉ cần lên 5 ghế nặng, còn Usage 21.000đ/biên bản giữ biên 69,7%–73,9% kể cả khi tăng lên 10 ghế nặng).
