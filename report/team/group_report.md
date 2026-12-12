# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhom67
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Cả nhóm thực hiện hiệu chỉnh chung dựa trên chuẩn khúc mẫu `7–11` (`nop_bai/p1/3.json`, 19 đối tượng gồm `15` Pedestrian, `2` Car, `1` Van, `1` Cyclist), thống nhất 4 quy ước trong `QUYET_DINH.md`: giữ kích thước cố định theo Track, phân biệt `Van` vs `Car`, bù cao độ `z` theo mặt đường khi lên dốc (frame `15–24`), và giữ nguyên Track kèm cờ `occluded=true` khi bị che thoáng qua (`< 10` điểm LiDAR).

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` sau khi chạy `tools/ghep.py` qua 4 frame gối (`3`, `7`, `11`, `16`):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 0 | 0 | Lệch cao độ `z` đoạn lên dốc (đã xử lý trước khi ghép) |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Đồng nhất `gid` `1..19` qua cả 4 frame gối |

## 4. Ba ca khó nhất

1. **Đoạn lên dốc từ frame `15–24` (`Car` `gid=1`, `Van` `gid=3`):** Cao độ mặt đường tăng ~`+0.25 m/frame`, nếu giữ nguyên `z` như frame `7–11` thì toàn bộ cuboid bị chìm dưới mặt đường. Nhóm chốt bù `dz` theo phân vị thứ 5 của điểm LiDAR mặt đất quanh mỗi vật (`QUYET_DINH.md` mục 2).
2. **`Cyclist` di chuyển nhanh (`gid=17`, `vx = -1.02 m/frame`) và `Van` (`gid=3`, `vx = -0.89 m/frame`):** Cần dự đoán vị trí theo vận tốc tuyến tính và tinh chỉnh tâm theo mật độ điểm LiDAR từng frame để không lệch `> 0.3 m` tại các frame gối `3`, `7`, `11`, `16`.
3. **Hai `Pedestrian` đi sát nhau (`gid=14`, `gid=15` tại `x ≈ 33.7 m, y ≈ -5.0 m`):** Khoảng cách tâm `< 0.2 m`, nhóm thống nhất giữ 2 Track độc lập thay vì gộp để khớp với `3.json` và không làm mất đối tượng.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 5 tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Nên bổ sung quy định rõ trong `GUIDELINE.md` về cách tính `ground_z` khi xe ghi hình đi lên/xuống dốc và ngưỡng khoảng cách tối thiểu giữa 2 `Pedestrian` đi song song sát nhau để tránh gộp nhầm hoặc trùng box.
