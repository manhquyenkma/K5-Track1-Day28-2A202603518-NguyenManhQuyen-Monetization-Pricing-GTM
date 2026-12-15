# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 6.356 đ | cost, B40 |
| Giá sàn (3 ×) | 136.155 đ / ghế (19.069 đ / job) | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 315.000 đ / ghế (12.600.000 đ / tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 150.000 đ / ghế / tháng | price, B6 |
| Biên lãi gộp | 69,7% | price, B21 |
| Ngưỡng sống còn | 80,5 cuộc / ghế nặng / tháng | price, B34 |
| Eval hiện tại | 40,0 cuộc / ghế nặng / tháng | price, B33 |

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
- Lý do (một câu): Khách hàng tự rà soát và chỉnh sửa nhanh 15% biên bản có thuật ngữ nội bộ đặc thù, nên Harbor Docs chỉ tốn chi phí QA nội bộ khoán (200.000đ/tháng) chứ không gánh chi phí nhân sự trực sửa bài.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công (50%–70%) là 12,6 triệu – 17,6 triệu đ/tháng, còn theo giá trị (10%–20%) là 2,5 triệu – 5,0 triệu đ/tháng (thấp hơn cả giá sàn 5,45 triệu); chọn mức thấp theo nhân công (12,6 triệu/tháng = 315.000đ/ghế) vì khách dễ tự kiểm tra nhất bằng số giờ công thư ký tiết kiệm được.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn là 80,5 cuộc họp/ghế dùng nặng/tháng (tại đó biên lãi gộp tụt về 60%), hiện tại mới ở mức 40 cuộc/tháng nên còn dư 40,5 cuộc an toàn, đồng thời có hạn mức 15 cuộc/ghế để chặn rủi ro.
