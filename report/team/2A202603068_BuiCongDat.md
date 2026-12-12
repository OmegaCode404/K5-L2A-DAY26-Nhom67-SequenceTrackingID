# Báo cáo cá nhân — BuiCongDat-2A202603068

## 1. Thông tin thành viên

- Họ tên: Bùi Công Đạt
- MSSV: 2A202603068
- Email: 2A202603068@student.vinuni.edu.vn
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

Gán khúc frame `7–11`, kiểm chéo khúc `11–16` của STT 4, giữ vai trò **Giữ sổ ID** (quản lý, cấp và cập nhật `gid`, lớp, mô tả, khoảng frame và người cấp trong `SO_ID.csv` cho cả nhóm).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame `0` và frame `12`, tham gia thống nhất quy ước phân biệt `Van` vs `Car`, xử lý đoạn lên dốc và tách hai `Pedestrian` đi sát nhau (`gid=14, 15`) theo `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành và nộp dữ liệu cá nhân `nop_bai/p1/goc/3.json` và `nop_bai/p1/3.json` gồm `15` đối tượng (`Car`: 2, `Van`: 1, `Pedestrian`: 11, `Cyclist`: 1), `106` khối keyframe ở các frame `0, 3, 4, 6, 8, 9, 10, 12, 15, 18, 21, 24`, để trống `gid`.
- **Kiểm chéo & sửa lỗi:** Đối chiếu frame gối `7` với STT 2 (Vũ Minh Châu, `19/19` cuboid khớp theo ghi nhận trong báo cáo của STT 2), đối chiếu frame gối `11` và kiểm chéo khúc `11–16` của STT 4.
- **Phase 2 (tracking & `gid`):** Phụ trách điều phối và cập nhật sổ `SO_ID.csv` (nhận `gid` nối tiếp từ STT 2 tại frame `7`, cấp số mới cho vật phát sinh trong khúc `7–11`, bàn giao `gid` tại frame `11` cho STT 4), đồng thời thực hiện tracking và gán `gid` cho khúc `7–11` trong `nop_bai/p2/goc/3.json` và `nop_bai/p2/3.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `QUYET_DINH.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Việc quản lý tập trung `gid` trong `SO_ID.csv` theo đúng thứ tự từ khúc 1 đến khúc 5 và đối chiếu kỹ tại hai frame gối (`7` và `11`) giúp hạn chế lỗi tách ID, đổi ID hoặc trùng số khi ghép toàn chuỗi 25 frame. Ngoài ra, cần giữ đúng chế độ Shape ở Phase 1 và kiểm tra kỹ định dạng JSON/bộ sổ trước khi commit cuối.
