# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả 1.200đ/phút đàm thoại thông qua kênh giới thiệu của nền tảng phần mềm bán vé, sau đó startup chia lại 50% doanh thu cho nền tảng.
- Ai dùng: Hành khách gọi tới hotline nhà xe để hỏi chuyến và đặt vé qua bot voice AI (người dùng cuối), đồng thời nhà xe vận hành bot để tiếp nhận cuộc gọi và đơn đặt vé tự động.
- Chạm người dùng cuối: Có bên trung gian là nền tảng phần mềm bán vé và nhà xe, nhưng startup chạm trực tiếp hành khách qua cuộc gọi thoại hotline (giọng nói bot, luồng hội thoại đặt vé, log âm thanh/văn bản cuộc gọi và kết quả tạo mã vé).

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì tiền đến từ nhà xe thông qua thỏa thuận chia 50% doanh thu với nền tảng phần mềm bán vé, người dùng cuối thật sự là hành khách gọi hotline nhà xe, và chúng tôi chạm trực tiếp được họ qua cuộc gọi thoại cũng như log hội thoại đặt vé của bot voice AI.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| % đối tác đã ký có người dùng thật trong 30 ngày ★ | Đo được hôm nay | Danh sách nhà xe nền tảng giới thiệu trên CRM đối chiếu log ngày có cuộc gọi hành khách thật đầu tiên trên tổng đài AI |
| Trong khách của đối tác, bao nhiêu % đã chạm sản phẩm sau 60 ngày | Chưa biết cách đo | Startup chỉ thấy cuộc gọi vào hotline bot, chưa có quyền truy cập tổng lượng hành khách mua vé qua mọi kênh (quầy, app, đại lý) của từng nhà xe |
| Ký xong bao lâu thì có người dùng cuối đầu tiên | Đo được hôm nay | Ngày ký hợp đồng trên CRM trừ ngày phát sinh cuộc gọi hành khách thật đầu tiên trên log tổng đài |
| Lượng dùng tháng này chênh tháng trước bao nhiêu | Đo được hôm nay | Báo cáo đo cước tổng đài (CDR) so sánh tổng số phút đàm thoại tính phí tháng hiện tại với tháng liền trước |
| Lãi gộp sau khi chia cho đối tác | Đo được hôm nay | Khối 1 (giá 1.200đ/phút, chia nền tảng 50%, chi phí AI 380đ/phút) và bảng đối soát doanh thu hằng tháng |
| Một đối tác chiếm bao nhiêu % tổng lượng dùng | Đo được hôm nay | Báo cáo CDR chia số phút đàm thoại của nhà xe lớn nhất cho tổng số phút toàn hệ thống trong tháng |
| Chi phí AI mỗi phút đàm thoại (bổ sung bắt chi phí AI) | Đo được hôm nay | Khối 1 (380đ/phút) và hoá đơn nhà cung cấp ASR, LLM, TTS, tổng đài chia tổng phút tính phí hằng tuần |
| Tỷ lệ cuộc gọi bot phải chuyển sang nhân viên (bổ sung vận hành) | Chưa đo được, làm được trong 2 tuần | Cần gắn mã trạng thái kết thúc cuộc gọi theo từng nguyên nhân (lỗi ASR, khách yêu cầu gặp người, ngoài phạm vi) trên log tổng đài |
