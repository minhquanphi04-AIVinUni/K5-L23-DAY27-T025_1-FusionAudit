# Bảng đúng/sai của bộ kiểm tra · Day 27

## 1. Bảng Precision theo luật (trên `sequence_01..04`)

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03` frame 8–19, 1.10 deg (~19 px) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05` frame 0–9, moving-static 9.7 px |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 5 frame 0–19, `l=9.50 m` |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | track 3 frame 10–19, `+25%`, `size_cv=0.1111` |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | track 2 frame 6–9, nhảy `180.0 deg` |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | track 4 & track 6 frame 11–12 (`84 m/s`, ID swap) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 90 frame 4–11 (`< 10 pts`, box ma) |
| **Tổng** | **01..04** | **8** | **8** | **8** | **0** | **8/8** | Đã kiểm toàn bộ 8/8 cờ bằng `12/30` lượt |

## 2. Sequence sạch (`sequence_02`) và kiểm tra ngưỡng

- `sequence_02` báo **0 cờ**. Kiểm tra bảng `track_health_02.csv`: toàn bộ 10 track có `frames=20`, `size_cv=0.0`, `max_yaw_jump_deg=0.0`, `l_mean` trong `4.21–4.63 m`, `median_residual_px` trong `1.4–4.6 px`. Độ lệch trung vị từng camera đều thấp (`cam01`: xe đỗ `1.7 px`, xe chạy `2.3 px`; `cam03`: `1.6 px` vs `3.1 px`; `cam05`: `2.1 px` vs `2.5 px`).
- Kết luận: `sequence_02` là sequence sạch thực sự, không phải do ngưỡng quá lỏng. Nhóm giữ nguyên bộ ngưỡng trong `ket-qua/thresholds.yaml`.

## 3. Phân biệt Calibration vs Đồng bộ thời gian (Nhánh B + Nhánh C)

### Bảng độ lệch trung vị xe đỗ / xe chạy theo từng camera (Nhánh B) & Hồi quy + CUSUM (Nhánh C)

| Sequence | Camera | Xe đỗ trung vị (px) | Xe chạy trung vị (px) | Hồi quy `px = a + b·v` | CUSUM max (frame bắt đầu > 5) | Kết luận |
| --- | --- | ---: | ---: | --- | --- | --- |
| sequence_01 | cam01 | 2.4 | 2.0 | `2.82 + 0.00·v` | 0.0 (-) | Khớp |
| sequence_01 | **cam03** | **15.8** | **13.3** | **`13.21 - 0.13·v`** | **163.0 (frame 8)** | **Calibration (`calib_step`)** |
| sequence_01 | cam05 | 2.4 | 2.2 | `2.71 + 0.00·v` | 0.0 (-) | Khớp |
| sequence_02 | cam01 | 1.7 | 2.3 | `2.10 + 0.06·v` | 0.0 (-) | Khớp |
| sequence_02 | cam03 | 1.6 | 3.1 | `2.06 + 0.11·v` | 0.0 (-) | Khớp |
| sequence_02 | cam05 | 2.1 | 2.5 | `2.50 + 0.03·v` | 0.0 (-) | Khớp |
| sequence_03 | cam01 | 2.2 | 1.7 | `2.81 - 0.04·v` | 0.0 (-) | Khớp |
| sequence_03 | cam03 | 2.1 | 2.2 | `2.16 + 0.04·v` | 0.0 (-) | Khớp |
| sequence_03 | **cam05** | **2.1** | **9.6** | **`1.28 + 1.98·v`** | **0.0 (-)** | **Đồng bộ (`moving_only`, frame 0–9)** |
| sequence_04 | cam01 | 2.6 | 2.1 | `4.10 - 0.08·v` | 0.0 (-) | Khớp |
| sequence_04 | cam03 | 1.8 | 2.9 | `2.34 + 0.09·v` | 0.0 (-) | Khớp |
| sequence_04 | cam05 | 3.1 | 2.3 | `4.03 - 0.12·v` | 0.0 (-) | Khớp |

- **Phân biệt calibration (`sequence_01`, `cam03`, frame 8–19):** Xe đỗ (track 1–6) và xe chạy (track 7–10) đều lệch như nhau (`15.8 px` vs `13.3 px`, từ frame 8 nhảy lên `17.9–20.3 px`); hệ số chặn hồi quy lớn (`a = 13.21 px`), hệ số dốc gần 0 (`b = -0.13`), CUSUM vượt ngưỡng tại **frame 8** (`cusum_max = 163.0`).
- **Phân biệt đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–9):** Xe đỗ (track 1) khớp ảnh (`2.1 px`), trong khi xe chạy (track 10) lệch mạnh (`9.6 px`, `moving - static = 9.7 px`); hệ số chặn nhỏ (`a = 1.28 px`), hệ số dốc dương lớn (`b = +1.98 px/(m/s)`).

## 4. Ước lượng Recall (Nhánh C)

- Nhóm đã rà soát toàn bộ bảng sức khỏe 41 track của `sequence_01..04` (`track_health_01..04.csv`) và 12 cặp `camera × sequence`: xác nhận **7 lỗi gốc** (1 calib step `sequence_01/cam03`, 1 size_drift `sequence_01/track 3`, 1 time-sync `sequence_03/cam05`, 1 yaw_flip `sequence_03/track 2`, 1 ID swap `sequence_03/track 4–6`, 1 size_plausible `sequence_04/track 5`, 1 box ma `sequence_04/track 90`).
- Bộ kiểm tra bắt được **7 / 7 lỗi** (8 cờ, do ID swap báo trên cả 2 track 4 và 6) → **recall = 7 / 7** (ước lượng trên `sequence_01..04`).
