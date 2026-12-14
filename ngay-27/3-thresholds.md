# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | % nhà xe đã ký có cuộc gọi thật trong 30 ngày | > 60% | 30%–60% | < 30% | NGÀNH: Mức đèn Bộ chỉ số B2B2C trong deck Day 27 · kiểm tra 14/12/2026 | Dưới 30% nhà xe đã ký bật bot thật trong 30 ngày nghĩa là "số đối tác đã ký" chỉ làm đẹp báo cáo, kênh triển khai đang tắc (sẽ hiệu chỉnh lại bằng TỰ ĐO sau 2 chu kỳ). |
| L2 | Ký xong bao lâu thì có cuộc gọi đầu tiên | < 30 ngày | 30–60 ngày | > 60 ngày | NGÀNH: Mức đèn Bộ chỉ số B2B2C trong deck Day 27 · kiểm tra 14/12/2026 | Quá 60 ngày sau khi ký mới có cuộc gọi đầu tiên thì nhà xe mất động lực phối hợp và chi phí chăm sóc triển khai phình to. |
| L3 | % hành khách của nhà xe chạm bot sau 60 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Slide B2B2C lưu ý 6 mức là TỰ ĐO/TỰ TÍNH và hiện chưa có dữ liệu tổng hành khách của nhà xe nên cần đo 2 chu kỳ sau khi tích hợp báo cáo với nền tảng. |
| O1 | Chi phí AI mỗi phút đàm thoại | ≤ 360đ/phút | 361–390đ/phút | > 390đ/phút | TỰ TÍNH: xem phép tính O1 | Doanh thu ròng giữ lại sau chia nền tảng chỉ còn 600đ/phút, nên chi phí AI phải ≤ 360đ/phút để đạt mục tiêu lãi gộp ≥ 40% và vượt 390đ/phút sẽ kéo lãi gộp xuống dưới mức Đỏ 35%. |
| O2 | Một nhà xe chiếm bao nhiêu % tổng phút đàm thoại | < 40% | 40%–60% | > 60% | NGÀNH: Mức đèn Bộ chỉ số B2B2C trong deck Day 27 · kiểm tra 14/12/2026 | Một nhà xe chiếm trên 60% tổng lưu lượng tạo rủi ro tập trung nghiêm trọng: chỉ cần nhà xe đó tắt bot là doanh thu toàn hệ thống sụp đổ. |
| O3 | Lượng phút tháng này chênh tháng trước bao nhiêu % | < 20% | 20%–40% | > 40% | NGÀNH: Mức đèn Bộ chỉ số B2B2C trong deck Day 27 · kiểm tra 14/12/2026 | Lượng dùng biến động trên 40% giữa hai tháng cho thấy sản lượng chưa ổn định hoặc bị chi phối bởi một vài nhà xe, cần khoá rủi ro lượng dùng bằng hợp đồng. |
| O4 | Tỷ lệ cuộc gọi bot phải chuyển sang nhân viên | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Bộ chỉ số B2B2C trong deck không có chuẩn ngành cho tỷ lệ chuyển người của tổng đài voice AI nên cần đo 2 tuần đầu để chốt mốc nền thực tế. |
| G1 | Lãi gộp sau khi chia cho nền tảng | ≥ 40% | 35%–39,9% | < 35% | TỰ TÍNH: xem phép tính G1 | Mục tiêu Khối 1 đòi hỏi lãi gộp sau chia ≥ 40%, còn dưới 35% (< 210đ/phút) khớp ngưỡng báo động của bộ luật B2B2C vì bán thêm càng nhiều sẽ càng lỗ chi phí vận hành. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O1

- Nguồn Khối 1: Nhà xe trả `1.200đ/phút`, chia nền tảng `50%`, chi phí AI hiện tại `380đ/phút`, mục tiêu lãi gộp sau chia `≥ 40%`.
- Doanh thu ròng startup giữ lại mỗi phút = `1.200 × (1 − 0,50) = 600đ/phút`.
- Để đạt mục tiêu lãi gộp sau chia `≥ 40%` (`600 × 0,40 = 240đ/phút`): trần chi phí AI mức Xanh = `600 − 240 = 360đ/phút`.
- Ngưỡng Đỏ khi lãi gộp sau chia tụt xuống dưới `35%` (theo Luật 2 B2B2C trong deck Day 27, tức `600 × 0,35 = 210đ/phút`): trần chi phí AI = `600 − 210 = 390đ/phút`.
- Vậy: Xanh `≤ 360đ/phút`, Vàng `361–390đ/phút`, Đỏ `> 390đ/phút` (mức hiện tại `380đ/phút` ở Khối 1 đang nằm vùng Vàng, chỉ còn dư `390 − 380 = 10đ/phút` trước khi chạm Đỏ).

### G1

- Nguồn Khối 1: Nhà xe trả `1.200đ/phút`, chia nền tảng `50%`, chi phí AI hiện tại `380đ/phút`, mục tiêu lãi gộp sau chia `≥ 40%`.
- Doanh thu ròng mỗi phút sau chia nền tảng = `1.200 × 0,50 = 600đ/phút`.
- Lãi gộp sau chia hiện tại ở Khối 1 = `(600 − 380) ÷ 600 = 220 ÷ 600 ≈ 36,7%`.
- Mức Xanh theo mục tiêu Khối 1 = `≥ 40%` (lãi gộp `≥ 240đ/phút`, tương ứng chi phí AI `≤ 360đ/phút`).
- Mức Đỏ theo bộ luật B2B2C deck Day 27 = `< 35%` (lãi gộp `< 210đ/phút`, tương ứng chi phí AI `> 390đ/phút`).
- Vậy: Xanh `≥ 40%`, Vàng `35%–39,9%`, Đỏ `< 35%`.
