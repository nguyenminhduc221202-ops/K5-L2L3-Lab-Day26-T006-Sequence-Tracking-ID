# Báo cáo cá nhân — Phạm Lâm Anh - 03029

## 1. Thông tin thành viên

- Họ tên: Phạm Lâm Anh
- MSSV: 03029
- Email: Chưa cung cấp
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 3–7
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

Trong bài lab này mình nhận phần gán nhãn cho khúc frame 3–7 (gối với Tiến ở frame 3 và Tùng ở frame 7) và phụ trách giữ guideline cho nhóm, chủ yếu là theo dõi mấy trường hợp khó để cả nhóm thống nhất cách làm rồi ghi lại vào `QUYET_DINH.md`.

## 3. Đóng góp cụ thể

Đầu buổi mình cũng gán riêng frame 0 với frame 12 như mọi người để so kích thước hộp và hướng xe.

Ở Phase 1 mình gán 59 khối trong đoạn 3–7, giữ lại bản gốc trong `nop_bai/p1/goc/2.json`. Khi có file khác biệt, mình ngồi sửa lại các khối lệch ở frame 3 với Tiến và kiểm chéo khúc 7–11 cho Tùng ở frame gối 7 (ban đầu lệch khá nhiều về kích thước và hướng, tổng 17 dòng).

Đến Phase 2 mình gộp được 11 Track trong đoạn 3–7, còn lại 8 vật chỉ xuất hiện đúng ở frame gối 3 nên để nguyên dạng shape và điền `gid`. Lần đầu mình bị quên điền `gid = 5` cho một khối đơn frame ở frame 3, được Tiến nhắc lúc kiểm chéo nên mình bổ sung lại. Ngoài ra lúc kiểm chéo Phase 2 cho Tùng ở frame 7, mình thấy có 1 người đi bộ trong nhóm 5 người bị cấp sang `gid 23` thay vì nối `gid 11` nên báo lại để sửa. Mình cũng ghi thêm 3 quyết định mới vào `QUYET_DINH.md` về việc thống nhất lớp `Van` (`gid 4`), `Cyclist` (`gid 5`) và cách để `Outside` khi vật bị che khuất.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

Khúc 3–7 có khá nhiều vật chỉ xuất hiện đúng frame 3 rồi biến mất ở các frame sau, nên lúc làm Phase 2 rất dễ bỏ sót việc mở từng shape đơn lẻ ra để gõ `gid`. Sau lần bị báo lỗi ở frame 3 mình thấy cứ kiểm tra kỹ bảng Objects bên phải trước khi xuất file là chắc ăn nhất.
