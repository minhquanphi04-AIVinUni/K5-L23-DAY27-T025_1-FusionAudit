# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: `T025_1` (`K5-L23-DAY27-T025_1-FusionAudit`)
- Nhánh thực hiện: `C` (kèm 2 luật mới `floating`, `lidar_drop` và bảng độ lệch trung vị theo camera của Nhánh B)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27`: xem [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml) (`calib_deg: 0.5`, `calib_min_frames: 3`, `moving_px: 6.0`, `moving_speed_ms: 2.0`, `size_cv: 0.05`, `yaw_jump_deg: 120`, `v_max_car_ms: 50`, `no_support_frames: 3`).
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ (gồm CUSUM, hồi quy tuyến tính theo tốc độ, và bảng độ lệch trung vị xe đỗ / xe chạy từng camera): xem [ket-qua/check_report.md](../../ket-qua/check_report.md).
- Quỹ lượt mở ảnh đã dùng: `16 / 30` lượt (chi tiết trong [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv)), precision `8/8` (`sequence_01..04`) và `3/3` (`sequence_05`), tổng `11/11`, recall `7/7`.

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

- Chạy đúng 1 lần trên `sequence_05` sau tag `lock-d27`, phát hiện và xác nhận **3/3 cờ** (dùng thêm 4 lượt, tổng `16/30`):
  - `calib_step` · `cam01` · frame `12–19` · `0.75 deg` (xe đỗ track 1 lệch `12.4 px`, xe chạy track 7 lệch `10.9 px` -> `SNS`)
  - `implied_speed` · `track 3` · frame `14–15` · `95 m/s` (ID swap với track 8 -> `LBL`)
  - `implied_speed` · `track 8` · frame `14–15` · `91 m/s` (ID swap với track 3 -> `LBL`)

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong [ket-qua/qc6.csv](../../ket-qua/qc6.csv) và [ket-qua/decision.md](../../ket-qua/decision.md)):

- `sequence_01`: **Rework** `cam03` frame 8–19 (`SNS`, lệch calib `1.10 deg` từ frame 8 theo CUSUM) và `track 3` frame 10–19 (`LBL`, `size_drift +25%`). `cam01` và `cam05` **Release**.
- `sequence_02`: **Release** toàn bộ `cam01`, `cam03`, `cam05` (0 cờ, trung vị lệch `1.6–3.1 px`).
- `sequence_03`: **Rework** `cam05` frame 0–9 (`SNS`/`PRC`, lệch đồng bộ `moving-static 9.7 px`, hồi quy `1.28 + 1.98·v`), `track 2` frame 6–9 (`LBL`, `yaw_flip 180 deg`), `track 4` & `track 6` frame 11–12 (`LBL`, ID swap `84 m/s`). `cam03` **Release**.
- `sequence_04`: **Rework** `track 5` (`LBL`, `l=9.50 m`) và `track 90` frame 4–11 (`LBL`/`MDL`, box ma `< 10 pts`). Các camera còn lại **Release**.
- `sequence_05`: **Rework** `cam01` frame 12–19 (`SNS`, `calib_step 0.75 deg`) và `track 3`, `track 8` frame 14–15 (`LBL`, `implied_speed 95 m/s` & `91 m/s`). `cam03` và `cam05` **Release**.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md` (Hùng, Quân, Thành).
- Phần mở rộng Nhánh B & C đã tích hợp: 2 luật mới (`floating`, `lidar_drop`) trong `scripts/fusion_checks_l2.py`, bảng độ lệch trung vị theo camera, CUSUM xác định frame bắt đầu lỗi calibration, hồi quy tuyến tính tách calibration/đồng bộ và ước lượng recall có mẫu số.
