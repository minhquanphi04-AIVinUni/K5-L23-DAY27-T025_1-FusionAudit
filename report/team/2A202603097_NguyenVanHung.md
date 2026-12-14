# Báo cáo cá nhân - NguyenVanHung-2A202603097

## 1. Thông tin thành viên

- Họ tên: Nguyễn Văn Hùng
- MSSV: 2A202603097
- Email: 26ai.hungnv9@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P1 - Lead / Điều phối & Trưởng guideline (`thresholds.yaml`, chốt nhóm)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất `moving_speed_ms: 2.0` (tách rõ xe đỗ `0.0–0.75 m/s` và xe chạy `6.77–13.36 m/s`), `size_cv: 0.05` (40/41 track ≤ 0.021, bắt riêng track 3 `sequence_01` = 0.1111) và `yaw_jump_deg: 120` (40/41 track = 0.0 deg, bắt riêng track 2 `sequence_03` = 180.0 deg).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03` / frame 6 / `track 2` / `cam01` - cờ `yaw_flip` báo **đúng**, vì cuboid quay ngược `180.0 deg` so với hướng di chuyển trước đó từ frame 6 đến frame 9 (`LBL`).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu nghi `sequence_04` `track 5` (`median_residual_px = 8.5 px`) có thể do lệch calibration, nhưng sau khi xem `track_health_04.csv` thấy `l_mean = 9.50 m` (gấp đôi xe con) và các track khác cùng camera chỉ lệch `1.5–4.4 px`, nên đổi sang kết luận lỗi gán nhãn kích thước (`size_plausible`, `LBL`).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch trung vị giữa **xe đỗ** và **xe chạy** kết hợp hệ số hồi quy `px = a + b·v`: lệch calibration làm cả xe đỗ lẫn xe chạy lệch như nhau (`sequence_01/cam03`: `15.8 px` vs `13.3 px`, `b = -0.13`), còn lệch đồng bộ chỉ làm xe chạy lệch tăng theo tốc độ (`sequence_03/cam05`: `2.1 px` vs `9.6 px`, `b = +1.98`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: Chốt toàn bộ 6 ngưỡng và lý do trong `ket-qua/thresholds.yaml`; ghi 2 lượt kiểm tra (`sequence_03` frame 6 `track 2`, `sequence_04` frame 10 `track 5`) với reviewer `P1` trong `ket-qua/audit_log.csv`; hoàn thiện `report/team/group_report.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nằm ở **đồng bộ thời gian giữa camera và LiDAR/nhãn** (`moving_only`). Xe đỗ không di chuyển nên vẫn khớp ảnh, còn xe chạy đã đi thêm quãng đường `v·Δt` trong khoảng lệch thời gian. Mã nguyên nhân: `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để tránh rò rỉ dữ liệu kiểm tra (data leakage) và tinh chỉnh ngưỡng chạy theo tập hold-out. Khóa ngưỡng bằng tag `lock-d27` đảm bảo đánh giá khách quan khả năng tổng quát hóa của bộ kiểm tra trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là (1) **đổi nhãn / nhảy ID (ID swap)** giữa hai xe gần nhau, hoặc (2) **lỗi vẽ/nhảy tọa độ tâm box** quá xa ở một frame. Một lượt mở ảnh tại frame chuyển tiếp (nơi xảy ra bước nhảy) giúp nhìn ngay xem có hai xe thật đang đổi `track_id` cho nhau hay chỉ có một box bị kéo lệch khỏi xe.
