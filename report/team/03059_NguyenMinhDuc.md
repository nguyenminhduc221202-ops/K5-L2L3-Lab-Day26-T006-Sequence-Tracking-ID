# Báo cáo cá nhân — Nguyễn Minh Đức - 03059

## 1. Thông tin thành viên

- Họ tên: Nguyễn Minh Đức
- MSSV: 03059
- Email: Chưa cung cấp
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC + kiểm hướng/kích thước

## 2. Phần việc phụ trách

Mình phụ trách khúc frame 11–16 (gối với Tùng tại frame 11 và Hiếu tại frame 16), đồng thời làm QC kiêm kiểm hướng và kích thước cho cả nhóm. Công việc chính bên cạnh gán nhãn là rà các dòng lệch trong `khac_biet_p1.csv`, `khac_biet_p2.csv` và ghi nhận tiến độ sửa lỗi vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

Ở bước hiệu chỉnh frame 0 và 12, mình đối chiếu kết quả của 5 người rồi ghi lại phần đồng thuận đầu tiên vào `QUYET_DINH.md`.

Sang Phase 1, mình gán 65 khối trong đoạn 11–16 (lưu bản gốc ở `nop_bai/p1/goc/4.json`). Khi ghép cả nhóm thấy có 67 dòng bất đồng (nhiều nhất là lệch kích thước trên 15% và lệch hướng trên 15 độ), mình tổng hợp theo từng cặp frame gối vào `KIEM_CHEO.md` và trực tiếp kiểm chéo với Hiếu ở frame 16, trong đó có sửa một ca khác lớp giữa Car và Van.

Qua Phase 2, mình gộp 12 Track và giữ 6 khối đơn frame ở frame 11, cấp mới `gid 21` cho chiếc xe con xuất hiện từ frame 12. Lần ghép đầu mình bị nhầm một người đi bộ ở giữa nhóm 3 người (gán `gid 24` thay vì nối `gid 16` từ khúc 3), sau khi kiểm chéo với Tùng thì mình sửa lại. Khi kiểm chéo khúc 16–24 của Hiếu, mình thấy sót `gid` ở khối `Cyclist` xuất hiện lại ở frame 23 nên báo sửa và cập nhật đầy đủ bảng kiểm chéo Phase 2 vào `KIEM_CHEO.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `QUYET_DINH.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

Làm QC mới thấy hai lỗi hay gặp nhất ở Phase 1 là kích thước hộp chưa đều tay giữa hai người và góc xoay bị ngược 180 độ hoặc lệch quá 15 độ. Sang Phase 2 thì tool `ghep.py --track` bắt lỗi lệch `gid` rất gọn, nhưng vẫn phải đối chiếu thêm bằng `SO_ID.csv` để chắc chắn không bị tráo ID trong cùng một cụm người đi bộ.
