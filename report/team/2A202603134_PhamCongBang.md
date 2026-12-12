# Báo cáo cá nhân — PhamCongBang-2A202603134

## 1. Thông tin thành viên

- Họ tên: Phạm Công Bằng
- MSSV: 2A202603134
- Email: pcbang6161@gmail.com
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

Điền `TEAM.md`, phụ trách gán khúc frame `0–3`, chạy `tools/ghep.py` ghép Phase 1 và Phase 2 (`--track`), chạy `tools/kiem_tra.py`, quản lý commit/push của nhóm.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đối chiếu số lượng 19 đối tượng (`15` Pedestrian, `2` Car, `1` Van, `1` Cyclist) và thống nhất quy ước kích thước chuẩn với nhóm.
- **Phase 1 (cuboid):** Gán đủ 76 cuboid cho 4 frame `0–3` (`19` vật/frame) trong `nop_bai/p1/goc/1.json` và `nop_bai/p1/1.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 2 của Châu tại frame gối `3`, xác nhận khớp kích thước `Van` (`4.24 × 1.95 × 1.91 m`) và chạy ghép `nhom_p1.json` đạt `0` khác biệt.
- **Phase 2 (tracking & `gid`):** Khởi tạo `gid` `1–19` cho toàn bộ 19 Track ở khúc `0–3`, bàn giao sang khúc 2 và ghép `nop_bai/p2/nhom.json` đạt `0` khác biệt.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `TEAM.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

Việc giữ thống nhất kích thước và `gid` ngay từ khúc đầu tiên `0–3` giúp các khúc sau nối Track trơn tru, tránh tách ID ở các vật di chuyển nhanh như `Cyclist` (`-1.02 m/frame`) và `Van` (`-0.89 m/frame`).
