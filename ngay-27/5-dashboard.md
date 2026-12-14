# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Tổng đài AI đặt vé qua nền tảng phần mềm nhà xe (Đề C)
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · % nhà xe đã ký có cuộc gọi thật trong 30 ngày · hiện 14,3% (2/14 nhà xe trong 30 ngày) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | % nhà xe đã ký có cuộc gọi thật trong 30 ngày | 14,3% (2÷14 trong ≤30 ngày; 60 ngày: 4÷14 = 28,6%) | > 60% / 30%–60% / < 30% | NGÀNH | G1 | ĐỎ |
| BÁO SỚM | L2 | Ký xong bao lâu thì có cuộc gọi đầu tiên | 34 ngày (trung vị của 9, 21, 34, 58, 75; TB 39,4 ngày) | < 30 ngày / 30–60 ngày / > 60 ngày | NGÀNH | G1 | VÀNG |
| BÁO SỚM | L3 | % hành khách của nhà xe chạm bot sau 60 ngày | chưa có tổng hành khách nhà xe trong Khối 2 | chưa có mốc | TỰ ĐO | G1 | XÁM |
| VẬN HÀNH | O1 | Chi phí AI mỗi phút đàm thoại | 380đ/phút (Khối 1; 2 nhà xe phàn nàn bot nói dài) | ≤ 360đ / 361–390đ / > 390đ | TỰ TÍNH | G1 | VÀNG |
| VẬN HÀNH | O2 | Một nhà xe chiếm bao nhiêu % tổng phút đàm thoại | 62,1% (41.000 ÷ 66.000 phút) | < 40% / 40%–60% / > 60% | NGÀNH | G1 | ĐỎ |
| VẬN HÀNH | O3 | Lượng phút tháng này chênh tháng trước bao nhiêu % | +73,7% ((66.000 − 38.000) ÷ 38.000 phút) | < 20% / 20%–40% / > 40% | NGÀNH | G1 | ĐỎ |
| VẬN HÀNH | O4 | Tỷ lệ cuộc gọi bot phải chuyển sang nhân viên | 31% (Khối 2; chưa có mốc TỰ ĐO) | chưa có mốc | TỰ ĐO | G1 | XÁM |
| KẾT QUẢ | G1 | Lãi gộp sau khi chia cho nền tảng | 36,7% ((600 − 380) ÷ 600đ/phút) | ≥ 40% / 35%–39,9% / < 35% | TỰ TÍNH | — | VÀNG |

## 5 luật (⏹ = luật ngừng)

1. Luật 1 (L1) ⏹: NẾU L1 < 30% TRONG 60 ngày VÀ ≥ 5 nhà xe được giới thiệu THÌ ngừng nhận thêm nhà xe mới và dồn Partner Ops + kỹ thuật hỗ trợ bật bot cho nhà xe đã ký KHÔNG THÌ không lấy "số nhà xe đã ký" làm chỉ số tăng trưởng và không ký thêm đối tác nền tảng mới.
2. Luật 2 (G1) ⏹: NẾU G1 < 35% TRÊN 2 quý liên tiếp VÀ ≥ 20.000 phút/tháng THÌ dừng mở rộng dưới hợp đồng cũ, đàm phán lại tỷ lệ chia 50% với nền tảng hoặc rút khỏi kênh trong 14 ngày KHÔNG THÌ không bù lỗ bằng cách đẩy thêm lượng phút.
3. Luật 3 (O1) ⏹: NẾU O1 > 390đ/phút TRONG 2 tuần liên tiếp VÀ ≥ 10.000 phút tính phí THÌ cắt bước gọi LLM thừa bằng phản hồi mẫu cho câu hỏi lặp và giới hạn phiên bot ≤ 4 phút KHÔNG THÌ không giảm giá cước phút và không chờ đối soát cuối tháng mới xử lý hoá đơn API.
4. Luật 4 (L2): NẾU L2 > 60 ngày TRONG 2 nhà xe kích hoạt liên tiếp VÀ đã ký qua nền tảng THÌ chuyển khâu cài định tuyến hotline sang kỹ thuật nội bộ làm trọn gói 1 buổi ngay tuần đầu sau ký KHÔNG THÌ không để nhà xe tự cấu hình rồi chờ nền tảng nhắc lại.
5. Luật 5 (O2) ⏹: NẾU O2 > 60% TRONG 2 tháng liên tiếp VÀ ≥ 3 nhà xe hoạt động THÌ ngừng tuỳ biến tính năng riêng cho nhà xe lớn nhất và tập trung kích hoạt các nhà xe đã ký chưa bật bot KHÔNG THÌ không giảm giá riêng hay nhượng thêm tỷ lệ chia cho nhà xe lớn nhất.

- GUARDRAIL: Khi đẩy số nhà xe kích hoạt (L1) hoặc tổng lượng phút đàm thoại (O3) lên, tỷ trọng của nhà xe lớn nhất (O2) không được vượt 60% và chi phí AI mỗi phút (O1) không được vượt 390đ/phút; vượt thì tăng trưởng sản lượng không tính là thắng và phải dừng mở rộng ngay.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì trong Khối 2 chỉ 2/14 nhà xe (14,3%) có cuộc gọi thật trong 30 ngày (và 4/14 = 28,6% trong 60 ngày), thấp hơn ngưỡng Đỏ < 30% suốt 60 ngày trên mẫu 14 nhà xe (≥ 5 nhà xe); trong khi O2 (62,1%) dù Đỏ nhưng mới có số phân bổ của 1 tháng nên Luật 5 chưa đủ khung 2 tháng liên tiếp.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Kích hoạt nhà xe có cuộc gọi thật trong 30 ngày | ≥ 50% nhà xe mới ký phát sinh cuộc gọi hành khách thật trong 30 ngày | File đối chiếu CRM với log cuộc gọi đầu tiên trên tổng đài (`onboarding-d30.csv`) | FIX · chuẩn hoá quy trình cài đặt định tuyến hotline trọn gói 1 buổi cùng kỹ thuật nền tảng |
| Ngày 60 | O1 · Chi phí AI mỗi phút đàm thoại | ≤ 360đ/phút (đưa lãi gộp sau chia G1 đạt ≥ 40%) | Bảng đối soát hoá đơn API (ASR/LLM/TTS/tổng đài) chia tổng phút CDR tháng 2 (`ai-cost-m2.xlsx`) | PIVOT · đàm phán lại tỷ lệ chia doanh thu 50/50 với nền tảng hoặc chuyển sang thu phí gói cố định theo nhà xe |
| Ngày 90 | O2 · Mức độ tập trung lưu lượng vào một nhà xe | < 40% tổng phút đến từ nhà xe lớn nhất (với ≥ 10 nhà xe hoạt động) | Báo cáo CDR phân bổ phút theo từng nhà xe tháng 3 (`partner-mix-m3.csv`) | KILL · rút khỏi kênh chia doanh thu 50/50 qua nền tảng hiện tại hoặc dừng dự án tổng đài AI đặt vé |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 (ngày 90), tỷ lệ nhà xe kích hoạt trong 30 ngày (L1) vẫn dưới 30% hoặc lãi gộp sau chia (G1) tụt dưới 35% (chi phí AI > 390đ/phút) sau khi đã sửa quy trình triển khai và tối ưu kịch bản bot thì dừng mô hình tổng đài AI chia doanh thu 50/50.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L3 · % hành khách của nhà xe chạm bot sau 60 ngày | Đề nghị nền tảng phần mềm bán vé chia sẻ tổng lượt đặt vé/hành khách định kỳ theo từng nhà xe để đối chiếu với số điện thoại băm ẩn danh gọi vào bot | 14/02/2027 |
| O4 · Tỷ lệ cuộc gọi bot phải chuyển sang nhân viên | Gắn mã phân loại nguyên nhân chuyển người (lỗi nhận diện giọng, bot nói dài, ngoài phạm vi đặt vé) và đo đủ 2 tuần liên tiếp theo từng nhà xe để chốt mốc Xanh / Vàng / Đỏ | 28/12/2026 |
