# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: T006 (Lớp H209 / L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Lúc đầu cả 5 người trong nhóm tự gán riêng frame 0 (7 vật) và frame 12 (12 vật) trên CVAT để lấy mốc chung. Xong thì ngồi so trực tiếp số lượng vật, lớp, kích thước hộp với hướng đầu xe xem có ai bị lệch không. Hai frame này cả nhóm thống nhất luôn nên ghi lại vào QUYET_DINH.md rồi bắt đầu chia khúc.

Nhóm chia 25 frame (0 đến 24) thành 5 phần gối nhau 1 frame ở các frame 3, 7, 11 và 16. Sang Phase 1, mỗi người tự gán xong thì cất 1 bản gốc vào `nop_bai/p1/goc/` trước, sau đó trưởng nhóm chạy `tools/ghep.py` để lấy file `khac_biet_p1.csv`. Nhóm kiểm chéo vòng tròn theo cặp frame gối để sửa dần đến khi ghép lại hết lỗi mới chốt `nop_bai/p1/nhom.json`.

Đến Phase 2, mọi người lấy lại bản ghép Phase 1 về máy để gộp Track trong khúc mình và điền `gid` từ 1 đến 22 theo `SO_ID.csv`. Mỗi người vẫn giữ nguyên bản gốc ở `nop_bai/p2/goc/` rồi mới ghép bằng `tools/ghep.py --track`. Có mấy chỗ bị lệch lớp với lệch `gid` ở frame gối thì nhóm trao đổi, chốt lại trong `QUYET_DINH.md` và sửa lại cho đến khi `khac_biet_p2.csv` về 0 dòng.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 67 | 0 | Thiếu hoặc thừa khối ở frame gối (32), lệch kích thước quá 15% (23), lệch hướng quá 15 độ (11), khác lớp Car/Van (1) |
| Phase 2 (`khac_biet_p2.csv`) | 10 | 0 | Khác gid ở frame gối (5), khác lớp hoặc một gid có nhiều lớp (4), thiếu gid ở khối 1 frame (1) |

## 4. Ba ca khó nhất

1. Người đi xe đạp `gid 5` (frame 0 đến 23, chạy dọc `y` khoảng 4.1m từ `x` 29.6m về 5.3m). Mấy frame đầu vật ở khá xa nên nhìn trên point cloud rất bé, người làm khúc 1 ban đầu tưởng là `Pedestrian`. Đến các frame 8–13 và frame 23 khi lại gần mới thấy rõ là `Cyclist`, lại thêm bị khuất khá lâu ở khúc giữa (frame 4–7 và 14–22). Nhóm xem lại quỹ đạo thấy vật đi đều khoảng 1m mỗi frame nên chốt nối chung một Track `gid 5`, đổi thống nhất sang lớp `Cyclist` và đánh dấu Outside ở những frame bị khuất hẳn.

2. Xe đi ngược chiều `gid 4` (frame 0 đến 23, `x` từ 40.8m về 19.4m, `y` quanh 3.4–4.2m). Ở Phase 1 xe này lúc thì bị gán `Car` (frame 0–2, 21), lúc thì `Van` (frame 3, 8–20, 22–23). Lúc ghép Phase 2 script báo lỗi một gid có nhiều lớp. Nhóm xem lại ảnh camera ở các frame gần cùng kích thước hộp khoảng 4.5m x 2.0m thì thống nhất sửa hết thành `Van`.

3. Hai cụm người đi bộ đi sát nhau là nhóm 3 người (`gid 16, 17, 18` từ frame 0 đến 24 ở `y` khoảng -3.8, -4.6, -5.4m) và nhóm 5 người (`gid 10–14` từ frame 0 đến 12). Khoảng cách giữa từng người chỉ tầm 0.7–0.8m nên qua các frame gối 7, 11, 16 hoặc lúc xuất hiện lại ở frame 24 rất dễ nhầm ID hoặc vô tình cấp thêm ID mới (lần ghép đầu bị lỗi `gid 11/23` và `16/24`). Sau đó nhóm phải so lại thứ tự từng người theo trục `y` và ghi rõ vị trí trong `SO_ID.csv` để tránh nhầm.

## 5. Tổng hợp đóng góp

Chi tiết công việc của từng thành viên xem trong [TEAM.md](../../TEAM.md) và 5 file báo cáo cá nhân trong thư mục `report/team/`: `03140_NguyenVietTien.md`, `03029_PhamLamAnh.md`, `03159_PhamThanhTung.md`, `03059_NguyenMinhDuc.md`, `03048_LamTrungHieu.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Nếu làm lại bài này, nhóm nghĩ nên thêm một bước rà nhanh các vật ở rìa 30–40m ở các frame sau ngay từ lúc làm Phase 1, vì nhiều xe hoặc người đi xe đạp ở xa rất khó đoán đúng lớp nếu chỉ nhìn 1–2 frame đầu.

Ngoài ra, trong `SO_ID.csv` với các cụm nhiều người đi bộ sát nhau nên quy ước ghi thứ tự từ trong ra ngoài theo trục `y`, đỡ phải đoán mò khi bàn giao ở frame gối. Cuối cùng là trước khi xuất file Phase 2 nên lọc riêng các khối còn ở dạng shape đơn lẻ trong CVAT để kiểm tra xem đã điền `gid` chưa, vì rất hay quên mấy vật chỉ hiện đúng 1 frame.
