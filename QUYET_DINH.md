# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 7–11, `Van` (`gid=3`, `(34.78, 3.49)`) | Phân biệt `Van` và `Car` khi kích thước dài ~`4.24 m`, cao ~`1.91 m` | Gán `Van` theo thân xe thùng cao ~`1.9 m` và giữ nguyên kích thước qua suốt 25 frame | Vũ Minh Châu (STT 2) |
| 2 | Frame 15–24, toàn cảnh | Mặt đường lên dốc khiến cao độ `z` tăng dần ~`+0.25 m/frame` | Bù `dz` theo mặt đất quanh vật (`ground_z`) ở từng frame để đáy box luôn chạm mặt đường, không giữ `z` cố định | Vũ Minh Châu (STT 2) |
| 3 | Frame 7–11, `Pedestrian` (`gid=14, 15`) ở `x ≈ 33.7 m` | Hai người đi bộ sát nhau (`y=-4.96` và `-5.14`), khoảng cách tâm `< 0.2 m` có tách Track riêng không | Giữ 2 Track độc lập (`gid=14` và `gid=15`) vì xuất hiện nhất quán trong `3.json` và di chuyển song song về `-x` | Vũ Minh Châu (STT 2) |
| 4 | Frame 0–24, `Car` (`gid=2`), `Pedestrian` (`gid=4, 18, 19`) | Có vài frame điểm LiDAR tạm giảm `< 10` điểm do bị che khuất thoáng qua thì xử lý thế nào | Giữ nguyên Track và `gid`, bật cờ `occluded=true` tại frame bị che thay vì tách Track mới | Vũ Minh Châu (STT 2) |
