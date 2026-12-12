# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | 1 → 2 (Bằng → Châu) | 3 | `Van` (`x ≈ 38.3, y ≈ 3.5`) | Kiểm tra khớp kích thước `4.24 × 1.95 × 1.91 m` và hướng yaw `177°` tại frame gối | Đã khớp |
| Phase 1 | 2 → 3 (Châu → Đạt) | 7 | Toàn bộ 19 vật | Đối chiếu đủ 19 cuboid ở frame gối `7` giữa khúc 2 và khúc 3 (`0` khác biệt) | Đã khớp |
| Phase 1 | 3 → 4 (Đạt → Hùng) | 11 | `Cyclist` (`x ≈ 18.3, y ≈ 4.1`) | Kiểm tra tâm khối theo kịp tốc độ di chuyển `-1.02 m/frame` tại frame gối `11` | Đã khớp |
| Phase 1 | 4 → 5 (Hùng → Vinh) | 16–24 | `Car`, `Van`, `Pedestrian` | Bù cao độ `z` khi xe ghi hình lên dốc từ frame `15–24` để đáy khối chạm đất | Đã sửa |
| Phase 2 | 5 → 1 (Vinh → Bằng) | 0–3 | Toàn bộ 19 Track | Rà thống nhất `gid` `1..19` và thuộc tính `occluded` tại các frame ít điểm | Đã khớp |
