# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng ghi âm và tóm tắt cuộc họp AI cho doanh nghiệp | Phần mềm (IT / SaaS) | Trưởng phòng IT hoặc Giám đốc vận hành | Zoom AI Companion, Otter.ai |
| Câu B · nhận một phần việc đang có người làm | Trợ lý viết biên bản họp tự động, thay công ghi chép thủ công sau mỗi cuộc họp | Vận hành / Nhân sự | Trưởng phòng Hành chính / COO | Chi phí giờ công thư ký, nhân viên văn phòng ghi biên bản |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Túi tiền vận hành/nhân sự (công ghi chép 336 cuộc họp/tháng tương đương 168 giờ công = 25.200.000đ/tháng) lớn hơn nhiều so với ngân sách phần mềm IT nhỏ lẻ, và COO/Trưởng phòng Hành chính duyệt chi nhanh hơn khi thấy rõ số giờ công tiết kiệm trực tiếp.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Nghe lại ghi âm, tổng hợp ý chính, quyết định và đầu việc (action items) thành biên bản họp gửi người tham dự |
| 2. Hôm nay ai làm | Thư ký cuộc họp hoặc nhân viên văn phòng tham gia họp tự ghi chép thủ công |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 336 cuộc họp/tháng × 30 phút ghi chép = 168 giờ công × 150.000đ/giờ = 25.200.000đ/tháng |
| 4. Ai duyệt khoản đó | Giám đốc vận hành (COO) hoặc Trưởng phòng Hành chính – Nhân sự (với gói 6.000.000đ/tháng, dưới ngưỡng duyệt của CFO) |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Ghi âm và chuyển giọng nói thành văn bản (transcript) | Sản phẩm nhận | Xử lý tự động sau họp (45 phút/cuộc) |
| Tóm tắt nội dung chính, quyết định và đầu việc thành biên bản | Sản phẩm nhận | 85% biên bản đạt chuẩn, được mở hoặc chia sẻ |
| Chỉnh sửa các thuật ngữ nội bộ đặc thù hoặc tên riêng hiếm gặp (15% ca còn lại) | Vẫn để người | Người tham dự tự sửa nhanh trên biên bản nếu cần |
| Phê duyệt chính thức và theo dõi tiến độ thực hiện đầu việc sau họp | Vẫn để người | Trách nhiệm của quản lý cuộc họp |

## Định nghĩa một job

- Một job là: Một cuộc họp hoàn chỉnh được chuyển thành biên bản tóm tắt và được người dùng mở xem hoặc chia sẻ (không phải chỉ tạo file thô).

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có — khách nhận được biên bản hoàn chỉnh dùng ngay được sau họp, tiết kiệm 30 phút ghi chép. |
| Đếm tự động được không? Đếm bằng gì? | Có — đếm bằng log sự kiện trên hệ thống: biên bản được tạo thành công VÀ có ít nhất 1 lượt mở xem hoặc chia sẻ trong 7 ngày. |
| Viết thành câu chặt được không? | Có — "1 job hoàn thành = 1 biên bản họp được tạo từ file ghi âm và có ít nhất 1 lượt mở xem hoặc chia sẻ." |
