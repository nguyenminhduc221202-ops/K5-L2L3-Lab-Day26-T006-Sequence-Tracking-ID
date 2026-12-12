# Báo cáo cá nhân — Nguyễn Viết Tiến - 03140

## 1. Thông tin thành viên

- Họ tên: Nguyễn Viết Tiến
- MSSV: 03140
- Email: Chưa cung cấp
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm / ghép

## 2. Phần việc phụ trách

Em làm trưởng nhóm, phụ trách gán khúc đầu từ frame 0 đến 3 cho cả hai phase. Ngoài phần gán nhãn thì em giữ `TEAM.md`, gom file của 5 thành viên để chạy `tools/ghep.py`, gửi lại file báo cáo khác biệt cho mọi người sửa và chạy `tools/kiem_tra.py` trước khi push.

## 3. Đóng góp cụ thể

Ở bước hiệu chỉnh, em gán độc lập frame 0 và frame 12 rồi so với 4 bạn còn lại để chốt khung chung.

Sang Phase 1, khúc 0–3 khá đông vật nên em gán tổng cộng 71 cuboid, lưu bản gốc ở `nop_bai/p1/goc/1.json`. Sau đó em chạy ghép lần đầu cho cả nhóm (ra 67 dòng lệch), kiểm chéo phần frame gối 3 với Lâm Anh (STT 2) rồi ghép lại ra `nop_bai/p1/nhom.json` hết lỗi.

Ở Phase 2, em gộp 19 Track và để nguyên 1 khối đơn frame là `gid 3` ở frame 0, đồng thời cấp loạt `gid` đầu tiên từ 1 đến 20 để các bạn phía sau nối tiếp. Lúc chạy ghép `--track` lần đầu phát hiện khúc em còn để lớp cũ `Car` cho `gid 4` và `Pedestrian` cho `gid 5` từ Phase 1 nên em sửa lại theo góp ý của Hiếu (STT 5), sau đó ghép lại thành `nop_bai/p2/nhom.json` với 22 Track và 0 lỗi.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Các file liên quan: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Làm khúc 0–3 tuy chỉ có 4 frame nhưng lượng vật rất nhiều và một số vật ở xa rìa 30–40m dễ đoán sai lớp. Em rút kinh nghiệm là khi gán khúc đầu nên tua sang vài frame giữa để nhìn rõ vật hơn trước khi chốt lớp, với lại chạy script ghép sớm thì phát hiện lỗi nhanh hơn nhiều so với tự rà tay.
