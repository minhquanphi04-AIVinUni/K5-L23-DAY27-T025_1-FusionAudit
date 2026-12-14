# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | `cam03` (frame 8–19) | Rework (`SNS`) | `calib_step = 1.10 deg`, trung vị lệch `15.8 px` (xe đỗ) / `13.3 px` (xe chạy), CUSUM vượt ngưỡng tại frame 8 (`cusum_max = 163.0`) | Hiệu chỉnh lại ngoại tham số `cam03` từ frame 8–19 và kiểm lại độ lệch trung vị `< 0.5 deg` |
| sequence_01 | `track 3` (frame 10–19) | Rework (`LBL`) | `size_drift = +25%` so với 3 frame đầu (`size_cv = 0.1111`, `l_mean = 4.90 m`) | Sửa lại kích thước cuboid `track 3` ổn định theo xe chuẩn (`size_cv <= 0.05`) |
| sequence_01 | `cam01`, `cam05` (các track còn lại) | Release | Trung vị lệch `2.0–2.4 px` | Đạt chuẩn |
| sequence_02 | Toàn bộ `cam01`, `cam03`, `cam05` | Release | 0 cờ; 10/10 track `size_cv = 0.0`, `yaw_jump = 0.0 deg`, trung vị lệch `1.6–3.1 px` | Đạt chuẩn |
| sequence_03 | `cam05` (frame 0–9) | Rework (`SNS` / `PRC`) | `moving_only = 9.7 px` (xe đỗ `2.1 px` vs xe chạy `9.6 px`), hồi quy `px = 1.28 + 1.98·v` | Đồng bộ lại timestamp `cam05` frame 0–9 sao cho chênh lệch xe chạy − xe đỗ `< 6.0 px` |
| sequence_03 | `track 2` (frame 6–9) | Rework (`LBL`) | `yaw_flip = 180.0 deg` | Xoay lại hướng cuboid `track 2` đúng chiều chuyển động |
| sequence_03 | `track 4`, `track 6` (frame 11–12) | Rework (`LBL`) | `implied_speed = 84 m/s` (ID swap giữa 2 track) | Tách và gán lại đúng `track_id` cho track 4 và track 6 từ frame 11 |
| sequence_03 | `cam01`, `cam03` (các track còn lại) | Release | Trung vị lệch `1.7–2.2 px` | Đạt chuẩn |
| sequence_04 | `track 5` (frame 0–19) | Rework (`LBL`) | `size_plausible`: `l = 9.50 m` (vượt ngưỡng `3.0–6.0 m`), `median_residual_px = 8.5 px` | Sửa kích thước cuboid `track 5` đúng thân xe thật |
| sequence_04 | `track 90` (frame 4–11) | Rework (`LBL` / `MDL`) | `no_support`: `< 10` điểm LiDAR, chỉ tồn tại 8 frame, không có residual | Xóa box ma `track 90` |
| sequence_04 | `cam01`, `cam03`, `cam05` (các track còn lại) | Release | Trung vị lệch `1.8–3.1 px` | Đạt chuẩn |
| sequence_05 | `cam01` (frame 12–19) | Rework (`SNS`) | `calib_step = 0.75 deg` (hold-out sau `lock-d27`) | Hiệu chỉnh lại ngoại tham số `cam01` từ frame 12–19 và kiểm lại độ lệch trung vị `< 0.5 deg` |
| sequence_05 | `track 3`, `track 8` (frame 14–15) | Rework (`LBL`) | `implied_speed`: track 3 = `95 m/s`, track 8 = `91 m/s` (nghi ID swap) | Kiểm tra và tách lại đúng `track_id` cho track 3 và track 8 từ frame 14 |
| sequence_05 | `cam03`, `cam05` | Release | 0 cờ trên `flags_holdout.csv` | Đạt chuẩn |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
