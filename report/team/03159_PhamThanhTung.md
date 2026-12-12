# Báo cáo cá nhân — Phạm Thanh Tùng - 03159

## 1. Thông tin thành viên

- Họ tên: Phạm Thanh Tùng
- MSSV: 03159
- Email: Chưa cung cấp
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

Phần việc của tôi là gán nhãn khúc frame 7–11 và giữ sổ `SO_ID.csv` cho cả nhóm. Cụ thể là theo dõi danh sách `gid` đã cấp từ khúc 1 đến khúc 5, ghi rõ lớp, mô tả vị trí và khoảng frame xuất hiện để mọi người nối ID ở các frame gối cho khớp.

## 3. Đóng góp cụ thể

Ban đầu tôi tham gia hiệu chỉnh chung ở frame 0 và frame 12 để thống nhất cách đặt cuboid theo point cloud và ảnh camera.

Trong Phase 1, tôi gán 75 cuboid từ frame 7 đến 11, lưu bản đầu vào `nop_bai/p1/goc/3.json`, sau đó chỉnh lại kích thước và hướng ở hai đầu frame gối 7 và 11 theo kết quả kiểm chéo để ra `nop_bai/p1/3.json`. Tôi cũng kiểm chéo khúc 11–16 của Đức ở frame 11 (ban đầu lệch 18 dòng).

Sang Phase 2, tôi gộp 18 Track trong khúc 7–11. Ở lần ghép đầu tôi bị nhầm một người đi bộ trong cụm 5 người bên phải (đặt thành `gid 23` thay vì nhận tiếp `gid 11` từ frame 7), sau khi Lâm Anh báo ở bước kiểm chéo thì tôi sửa lại cho đúng. Đồng thời khi kiểm chéo khúc của Đức ở frame 11, tôi phát hiện một người trong nhóm 3 người đi bộ bị gán sang `gid 24` thay vì `gid 16` nên báo lại để sửa. Cuối cùng tôi hoàn thiện đủ 22 dòng trong `SO_ID.csv` khớp với bản ghép cuối.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`, `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

Đoạn 7–11 có cả cụm 5 người đi bộ đi rất sát nhau lẫn nhiều vật tái xuất sau khi khuất ở đoạn 4–7 nên việc giữ sổ ID rõ ràng rất quan trọng. Chỉ cần mô tả vị trí hơi chung chung là rất dễ nối nhầm ID hoặc cấp thừa số mới như lỗi `gid 23` tôi gặp ở lần ghép đầu.
