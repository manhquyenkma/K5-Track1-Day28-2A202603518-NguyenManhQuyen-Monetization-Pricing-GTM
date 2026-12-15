# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Hệ thống log rõ 100% biên bản do AI tạo ra từ file ghi âm và đếm được tỷ lệ mở/chia sẻ (85%). |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | AI tự chạy từ ghi âm đến xuất biên bản, nhưng 15% ca còn lại cần người xem/sửa nhẹ thuật ngữ nội bộ. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Otter.ai | Ghi âm và tạo biên bản cuộc họp AI cho doanh nghiệp | Ghế / tháng (kèm hạn mức phút ghi âm) | 20 USD / ghế / tháng (Business) | https://otter.ai/pricing | 14/12/2026 |
| Fireflies.ai | Ghi âm, tóm tắt cuộc họp và trích xuất action items | Ghế / tháng | 19 USD / ghế / tháng (Business) | https://fireflies.ai/pricing | 14/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Hybrid — thu theo ghế/tháng (Seat) kèm hạn mức 15 cuộc họp/ghế/tháng (Usage cap) để kiểm soát 4 ghế dùng nặng (40 cuộc/tháng).
2. Attribution và autonomy, bằng chứng: Attribution ở mức Cao (log đếm được 85% biên bản được mở/chia sẻ) và Autonomy ở mức Trung bình (AI tự tạo biên bản nhưng 15% ca cần người sửa nhẹ).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Ma trận gợi ý Usage/Hybrid, và Harbor Docs chọn Hybrid (ghế + hạn mức) vì doanh nghiệp quen dự toán ngân sách theo đầu người (ghế) như Otter.ai/Fireflies.ai, đồng thời hạn mức 15 cuộc/ghế bảo vệ biên lãi gộp khỏi nhóm dùng nặng.

## Nếu chọn hybrid

- Phần nền cố định mua được: 150.000đ / ghế / tháng (tối thiểu 40 ghế) bao gồm tối đa 15 cuộc họp/ghế/tháng (tương đương 600 cuộc họp/tháng cho toàn gói); vượt hạn mức tính phụ phí 10.000đ/cuộc họp.
