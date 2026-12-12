# Báo cáo cá nhân — BuiCongDat-2A202603068

## 1. Thông tin thành viên

- Họ tên: Bùi Công Đạt
- MSSV: 2A202603068
- Email: 2A202603068@student.vinuni.edu.vn
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

Gán chuẩn khúc frame `7–11` (`3.json`), quản lý và cập nhật đầy đủ `19` `gid` trong `SO_ID.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Cung cấp bộ 19 cuboid chuẩn của khúc `7–11` làm mốc đối chiếu cho các khúc lân cận.
- **Phase 1 (cuboid):** Gán 95 cuboid cho 5 frame `7–11` (`19` vật/frame) trong `nop_bai/p1/goc/3.json` và `nop_bai/p1/3.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo frame gối `11` với khúc 4 của Hùng, đặc biệt là tốc độ di chuyển của `Cyclist` (`gid=17`).
- **Phase 2 (tracking & `gid`):** Chuyển đổi 95 cuboid thành 19 Track gắn `gid` `1–19` và lập đầy đủ 19 dòng mô tả trong `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Quản lý `SO_ID.csv` rõ ràng với mô tả vị trí và hướng di chuyển giúp việc nối `gid` ở 4 frame gối diễn ra không nhầm lẫn dù có nhiều `Pedestrian` đi gần nhau.
