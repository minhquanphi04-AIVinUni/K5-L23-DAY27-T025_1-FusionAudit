# Báo cáo cá nhân - DinhTuanThanh-2A202603231

## 1. Thông tin thành viên

- Họ tên: Đinh Tuấn Thành
- MSSV: 2A202603231
- Email: 26ai.thanhdt3@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P3 - Trưởng nhật ký & QC (`audit_log.csv`, giữ quỹ 30 lượt, `qc6.csv`, `decision.md`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất `moving_px: 6.0` (39/41 track ổn định có `median_residual_px` trong `1.4–4.8 px`, đặt `6.0 px` để tách đuôi lệch như `track 10` `sequence_03` = `6.6 px`) và `no_support_frames: 3` (bắt box ma `track 90` `sequence_04` chỉ có 8 frame và `< 10` điểm LiDAR).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_01` / frame 8 & 10 / `track 1` & `track 7` / `cam03` - cờ `calib_step` (`1.10 deg`) là **đúng**, vì cả xe đỗ `track 1` (`15.8 px`) và xe chạy `track 7` (`13.3 px`) đều lệch đồng loạt từ frame 8 (`SNS`).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `sequence_03` `cam05` có `CUSUM max = 0.0` nên nghĩ không có lỗi camera, nhưng khi tách xe đỗ (`2.1 px`) và xe chạy (`9.6 px`) mới thấy chênh lệch `moving-static = 9.7 px` và hệ số dốc `1.98 px/(m/s)` - xác nhận lỗi đồng bộ thời gian (`moving_only`).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Kiểm tra xe đỗ trên cùng camera: nếu xe đỗ cũng lệch gần bằng xe chạy (và lệch từ một frame cố định trở đi) thì là **calibration**; nếu xe đỗ khớp ảnh (`~2 px`) còn chỉ xe chạy lệch theo tốc độ thì là **đồng bộ thời gian**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: Quản lý quỹ `12/30` lượt và ghi 6 lượt kiểm tra với reviewer `P3` trong `ket-qua/audit_log.csv`; lập bảng precision & CUSUM/hồi quy trong `ket-qua/check_report.md`; hoàn thiện `ket-qua/qc6.csv` và `ket-qua/decision.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi ở **đồng bộ thời gian** (`moving_only`), không phải calibration (vì xe đỗ vẫn khớp). Mã nguyên nhân: `SNS` (cảm biến/đồng bộ phần cứng) hoặc `PRC` (quy trình xử lý timestamp).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ tính khách quan cho tập kiểm tra hold-out (`sequence_05`), tránh việc nhìn lỗi trên tập kiểm tra rồi mới điều chỉnh ngưỡng cho vừa khít (overfitting/leakage).
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là **hoán đổi ID (ID swap)** giữa hai xe hoặc **nhảy vị trí box sai** ở một frame. Chỉ cần mở 1 lượt ảnh tại frame bị cờ: thấy 2 xe đổi `track_id` cho nhau là ID swap, thấy box nhảy sang khoảng trống/làn khác là lỗi gán vị trí.
