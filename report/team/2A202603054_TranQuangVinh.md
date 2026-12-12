# Báo cáo cá nhân — TranQuangVinh-2A202603054

## 1. Thông tin thành viên

- Họ tên: Trần Quang Vinh
- MSSV: 2A202603054
- Email: 2A202603054@student.vinuni.edu.vn
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng/kích thước, viết báo cáo

## 2. Phần việc phụ trách

Gán khúc frame `16–24`, rà hướng và kích thước ở các frame gối, tổng hợp `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Rà soát kích thước chuẩn theo từng lớp để giữ cố định xuyên suốt 25 frame.
- **Phase 1 (cuboid):** Gán 171 cuboid cho 9 frame `16–24` (`19` vật/frame) trong `nop_bai/p1/goc/5.json` và `nop_bai/p1/5.json`, bù cao độ `z` theo mặt đất lên dốc.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo với khúc 1 của Bằng ở Phase 2 và tổng hợp số liệu `khac_biet_p1.csv`, `khac_biet_p2.csv` (`0` dòng bất đồng) vào `group_report.md`.
- **Phase 2 (tracking & `gid`):** Duy trì đủ `gid` `1–19` đến frame `24`, đánh dấu `occluded=true` cho các frame tạm ít điểm (`< 10` điểm) để giữ nguyên Track.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `report/team/group_report.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Ở đoạn cuối `16–24` xe ghi hình đi lên dốc nên không thể giữ nguyên `z` của các khúc trước; cần luôn kiểm tra hình chiếu bên (side view) để đáy cuboid chạm đúng mặt đường.
