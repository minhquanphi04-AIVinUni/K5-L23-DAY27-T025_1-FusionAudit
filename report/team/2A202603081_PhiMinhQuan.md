# Báo cáo cá nhân - PhiMinhQuan-2A202603081

## 1. Thông tin thành viên

- Họ tên: Phí Minh Quân
- MSSV: 2A202603081
- Email: 26ai.quanpm@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P2 - Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp & thêm luật Nhánh B)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất `v_max_car_ms: 50` (tốc độ xe chạy cao nhất trong 4 sequence là `13.36 m/s`, đặt `50 m/s` để bắt các bước nhảy ID/tọa độ bất thường như `84 m/s`) và `calib_min_frames: 3` (trên chuỗi 20 frame / 10 Hz).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03` / frame 11 / `track 4` và `track 6` / `cam01` - cờ `implied_speed` báo `84 m/s` là **đúng**, do hai xe đổi `track_id` cho nhau tại frame 11–12 (`LBL`).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `sequence_02` có `0` cờ nên lo ngưỡng quá lỏng, nhưng sau khi kiểm tra `track_health_02.csv` (`size_cv = 0.0`, `yaw_jump = 0.0`, trung vị lệch `1.6–3.1 px` trên cả 3 camera) thì xác nhận `sequence_02` sạch thật và giữ nguyên ngưỡng.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Kết quả CUSUM kết hợp bảng trung vị xe đỗ/xe chạy - calibration tạo bước nhảy đồng loạt cho cả xe đỗ lẫn xe chạy từ một frame (như `cam03` `sequence_01` từ frame 8), còn đồng bộ tạo độ dốc dương rõ rệt theo vận tốc (`b = +1.98` trên `cam05` `sequence_03`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: Chạy `labkit --health` cho `sequence_01..04`, thêm 2 luật `floating` và `lidar_drop` vào `scripts/fusion_checks_l2.py`, xuất `ket-qua/flags_01..04.csv`, ghi 4 lượt kiểm tra với reviewer `P2` trong `ket-qua/audit_log.csv`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi do **lệch đồng bộ thời gian** giữa camera và LiDAR/nhãn (`moving_only`). Xe đỗ đứng yên nên hình chiếu không bị ảnh hưởng bởi `Δt`, còn xe chạy lệch tỷ lệ thuận với vận tốc. Mã nguyên nhân: `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là tập kiểm tra (hold-out) để đo hiệu quả thực tế của bộ ngưỡng đã chọn. Nếu chỉnh ngưỡng sau khi thấy kết quả `sequence_05`, đánh giá sẽ bị thiên lệch và không phản ánh đúng hiệu năng trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có thể do **ID swap** giữa 2 track gần nhau hoặc **gán sai vị trí cuboid** đột ngột ở một frame. Mở ảnh đúng frame nhảy tốc độ để kiểm tra: nếu hai cuboid đổi ID cho nhau là ID swap (`LBL`), còn nếu một cuboid bay khỏi thân xe thật là lỗi gán nhãn vị trí (`LBL`).
