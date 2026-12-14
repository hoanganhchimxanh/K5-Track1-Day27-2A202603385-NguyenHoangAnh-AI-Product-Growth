# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 < 30%
- TRONG: 60 ngày
- VÀ: đã có ít nhất 5 nhà xe được nền tảng giới thiệu
- THÌ: Ngừng ký và ngừng tiếp nhận thêm nhà xe mới từ nền tảng, dồn toàn bộ nhân sự Partner Ops và kỹ thuật sang hỗ trợ cài đặt định tuyến hotline cho các nhà xe đã ký.
- KHÔNG THÌ: Không lấy "số nhà xe đã ký" làm chỉ số tăng trưởng trong bất kỳ báo cáo nào và không ký thêm đối tác nền tảng mới.

## Luật 2 · G1 ⏹
- NẾU: G1 < 35%
- TRÊN: 2 quý liên tiếp
- VÀ: tổng lưu lượng đạt ≥ 20.000 phút đàm thoại tính phí mỗi tháng
- THÌ: Dừng mở rộng sản lượng dưới hợp đồng chia doanh thu cũ, gửi đề xuất đàm phán lại tỷ lệ chia 50% với nền tảng hoặc rút khỏi kênh phân phối đó trong 14 ngày.
- KHÔNG THÌ: Không bù lỗ bằng cách đẩy thêm lượng phút vì bán thêm khi biên lãi gộp đang vỡ là lỗ thêm, không phải lớn lên.

## Luật 3 · O1 ⏹
- NẾU: O1 > 390đ/phút
- TRONG: 2 tuần liên tiếp
- VÀ: tổng lưu lượng ≥ 10.000 phút đàm thoại tính phí
- THÌ: Cắt các bước gọi LLM thừa bằng bộ phản hồi mẫu cho câu hỏi lặp (giờ chạy, giá vé, điểm đón) và rút ngắn kịch bản bot (giới hạn phiên ≤ 4 phút) để xử lý lỗi bot "nói dài".
- KHÔNG THÌ: Không giảm giá cước phút cho nhà xe và không chờ tới kỳ đối soát lãi gộp cuối tháng mới xử lý hoá đơn API.

## Luật 4 · L2
- NẾU: L2 > 60 ngày
- TRONG: 2 nhà xe kích hoạt liên tiếp
- VÀ: nhà xe đã hoàn tất ký hợp đồng qua nền tảng
- THÌ: Chuyển khâu cài đặt định tuyến hotline sang đội kỹ thuật nội bộ làm trọn gói trong 1 buổi hẹn cố định ngay tuần đầu sau khi ký.
- KHÔNG THÌ: Không để nhà xe tự cấu hình tổng đài rồi chờ nền tảng nhắn nhắc mà không có lịch bàn giao cố định.

## Luật 5 · O2 ⏹
- NẾU: O2 > 60%
- TRONG: 2 tháng liên tiếp
- VÀ: có ít nhất 3 nhà xe đang bật bot hoạt động
- THÌ: Ngừng dồn nguồn lực tuỳ biến tính năng riêng cho nhà xe lớn nhất và tập trung kích hoạt các nhà xe đã ký chưa bật bot để phân tán rủi ro lưu lượng.
- KHÔNG THÌ: Không giảm giá cước riêng hoặc nhượng thêm tỷ lệ chia doanh thu cho nhà xe lớn nhất chỉ để giữ sản lượng tháng.

## Guardrail

- Khi đẩy số nhà xe kích hoạt (L1) hoặc tổng lượng phút đàm thoại (O3) lên, tỷ trọng của nhà xe lớn nhất (O2) không được vượt 60% và chi phí AI mỗi phút (O1) không được vượt 390đ/phút; vượt một trong hai mức này thì tăng trưởng sản lượng không tính là thắng và phải dừng mở rộng ngay.
