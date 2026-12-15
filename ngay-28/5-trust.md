# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Harbor Docs chỉ tóm tắt nội dung từ file ghi âm cuộc họp nội bộ, không tự suy diễn ngoài transcript và luôn gắn kèm dấu thời gian (timestamp) trích dẫn để người đọc đối chiếu lại đoạn ghi âm gốc. Với khoảng 15% ca có thuật ngữ chuyên ngành hiếm gặp dễ nhận diện nhầm, hệ thống đánh dấu cảnh báo độ tin cậy thấp để người chủ trì họp kiểm tra trước khi chia sẻ.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Toàn bộ file ghi âm cuộc họp, bản chép lời (transcript) và biên bản tóm tắt của doanh nghiệp được xử lý qua API doanh nghiệp (zero-data-retention), cam kết bằng hợp đồng không dùng để huấn luyện mô hình chung. Dữ liệu được mã hóa khi truyền và lưu trữ, chỉ phục vụ riêng cho không gian làm việc của khách hàng.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ ghi âm gốc (MP3/WAV), transcript và biên bản (Markdown/PDF/Docx) thuộc quyền sở hữu của khách hàng và được đồng bộ trực tiếp về kho lưu trữ của doanh nghiệp (Google Drive / Base.vn) hàng ngày. Nếu Harbor Docs ngừng hoạt động, khách hàng có thể xuất toàn bộ dữ liệu chỉ bằng 1 nút bấm (Export All) trong vòng 30 ngày thông báo trước.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Tỷ lệ biên bản được mở/chia sẻ đạt 85%; 15% ca cần người sửa nhẹ thuật ngữ nội bộ. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder soạn điều khoản SLA & giới hạn trách nhiệm, hoàn thành 21/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Tech Lead hoàn thiện cơ chế rollback & ngắt tự động khi tỷ lệ lỗi > 10%, hạn 25/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Biên lãi gộp 69,7% (4,18 triệu lãi gộp/khách/tháng), ngưỡng sống còn 80,5 cuộc/ghế nặng. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Đã có | Dashboard theo dõi 40 ghế, cảnh báo ghế dùng nặng > 40 cuộc/tháng và tỷ lệ mở biên bản. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bảng tổng hợp tháng: số giờ công tiết kiệm, chi phí nhân công quy đổi và ROI so với gói thuê. |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số biên bản hoàn chỉnh đã sử dụng | 286 biên bản (trên 336 cuộc họp) | Thấy ngay khối lượng công việc thực tế AI đã gánh thay nhân viên. |
| Số giờ công ghi chép tiết kiệm được | 168 giờ công (tương đương 1 nhân sự toàn thời gian) | Quy đổi trực tiếp ra năng suất đội ngũ hành chính – văn phòng. |
| Giá trị tiết kiệm ròng sau khi trừ phí gói | 19.200.000 đ (25,2 triệu giá trị − 6,0 triệu phí gói) | Chứng minh rõ ràng khoản chi 6 triệu/tháng mang lại ROI hơn 4 lần. |
