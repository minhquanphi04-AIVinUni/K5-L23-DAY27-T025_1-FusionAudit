# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): T025_1
- Lớp / Level: L23
- Nhánh thực hiện: C (kèm 2 luật mới & bảng trung vị theo camera của Nhánh B)
- Repo nhóm: `K5-L23-DAY27-T025_1-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Văn Hùng | 2A202603097 | 26ai.hungnv9@vinuni.edu.vn | P1 | Lead / Điều phối & Trưởng guideline (`thresholds.yaml`, chốt nhóm) |
|   2 | Phí Minh Quân | 2A202603081 | 26ai.quanpm@vinuni.edu.vn | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Đinh Tuấn Thành | 2A202603231 | 26ai.thanhdt3@vinuni.edu.vn | P3 | Trưởng nhật ký & QC (`audit_log.csv`, quỹ 30 lượt, `qc6.csv`) |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: Track 1 (tốc độ 0.58 m/s; độ lệch hình chiếu frame 0: cam01 = 1.0 px, cam05 = 1.4 px) và các track 2–6 (0.6–3.4 px)
- Xe chạy track: Track 7 (tốc độ 13.05 m/s; độ lệch hình chiếu frame 0: cam01 = 0.8 px, cam03 = 3.0 px, cam05 = 2.3 px) và các track 8–10 (0.3–1.6 px)
- Nhân chứng đang bất đồng (nếu có): Không có bất đồng ở frame 0 (điểm LiDAR, cuboid và ảnh camera đều khớp trong ngưỡng 0.3–3.4 px; lệch calibration trên cam03 chỉ xuất hiện từ frame 8)

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
