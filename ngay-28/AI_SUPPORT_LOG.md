# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra, đối chiếu lại bằng công thức trong Sheet; phép tính nào lệch thì ghi vào đây. Không trừ điểm vì dùng AI nhiều, chỉ trừ khi khai thiếu hoặc chép nguyên văn AI mà không kiểm. Xem [ví dụ](../docs/08-tram-6-one-pager-va-nop.md#ai-log).

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Tính chi phí mỗi cuộc họp và tổng chi phí tháng của Harbor Docs theo đề bài B | AI tính đúng chi phí AI (0,1325 USD = 3.445đ/cuộc), tổng chi phí 1.815.396đ/tháng và chi phí mỗi job hoàn thành 6.356đ | Chấp nhận | Đã đối chiếu lại bằng công thức trên tab `cost` (`B18`, `B38`, `B40`), khớp 100%. |
| Đề xuất giá bán và tỷ lệ chia doanh thu cho đối tác Partner-led | AI ban đầu gợi ý giữ giá cũ 120.000đ/ghế và chia đối tác 20% doanh thu | Từ chối | Kiểm tra trên tab `price` và `channel` thấy giá 120.000đ thấp hơn giá sàn (136.155đ/ghế) và chia 20% làm biên lãi gộp tụt xuống dưới 50%; đã tự sửa thành 150.000đ/ghế và chia 15% (biên còn 54,7%). |
| Rút gọn toàn bộ 4 ô thành ONE-PAGER.md dưới 450 chữ | AI viết bản nháp One-Pager khớp các nhãn và số từ Excel | Một phần | Giữ cấu trúc và số liệu đã khớp `tom_tat.py`, tự chỉnh lại câu chữ cho ngắn gọn và đúng ngữ cảnh Base.vn Marketplace. |
