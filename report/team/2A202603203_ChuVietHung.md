# Báo cáo cá nhân — ChuVietHung-2A202603203

## 1. Thông tin thành viên

- Họ tên: Chu Việt Hùng
- MSSV: 2A202603203
- Email: 2A202603203@student.vinuni.edu.vn
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC

## 2. Phần việc phụ trách

Gán khúc frame `11–16`, tổ chức kiểm chéo giữa các khúc và ghi biên bản `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia kiểm tra độ khít cuboid và thống nhất cách đánh dấu `occluded` khi điểm LiDAR thưa.
- **Phase 1 (cuboid):** Gán 114 cuboid cho 6 frame `11–16` (`19` vật/frame) trong `nop_bai/p1/goc/4.json` và `nop_bai/p1/4.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 5 của Vinh ở đoạn bắt đầu lên dốc (`frame 15–16`), ghi nhận và xác nhận hoàn tất sửa cao độ `z` trong `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Nối `gid` `1–19` từ frame `11` đến `16`, đảm bảo không đứt Track khi `Car` và `Pedestrian` thay đổi mật độ điểm.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Kiểm chéo có danh sách rõ từng cặp frame gối giúp phát hiện sớm lỗi tụt cao độ `z` ở đoạn chuyển tiếp từ đường bằng sang đường dốc.
