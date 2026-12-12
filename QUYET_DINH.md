# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0 — 7 nhãn | Kết quả hiệu chỉnh của 5 thành viên có thống nhất không? | Cả nhóm đã so sánh và chốt giống nhau; không có bất đồng cần xử lý. | Nguyễn Minh Đức |
| 2 | Frame 12 — 12 nhãn | Kết quả hiệu chỉnh của 5 thành viên có thống nhất không? | Cả nhóm đã so sánh và chốt giống nhau; không có bất đồng cần xử lý. | Nguyễn Minh Đức |
| 3 | Frame 0–23, `gid 4` (`x ≈ 40.8 → 19.4m, y ≈ 3.4–4.2m`) | Ở Phase 1, xe ngược chiều này được gán `Car` ở frame 0–2, 21 và `Van` ở các frame còn lại; Phase 2 thống nhất lớp nào? | Đối chiếu kích thước (~4.5m × 2.0m) và hình ảnh camera ở khoảng gần (frame 12–23): thống nhất toàn bộ Track `gid 4` là `Van`. | Phạm Lâm Anh |
| 4 | Frame 0–23, `gid 5` (`x ≈ 29.6 → 5.3m, y ≈ 4.1m`) | Ở frame 0–3 vật ở xa (~28m) nên Phase 1 gán `Pedestrian`, nhưng từ frame 8–13 và 23 rõ ràng là `Cyclist`; có nối cùng một Track không? | Kiểm tra quỹ đạo tuyến tính đều (~1.05 m/frame dọc `y ≈ 4.1m`) xác nhận là cùng một người đi xe đạp; thống nhất lớp `Cyclist` và giữ chung `gid 5` toàn chuỗi. | Phạm Lâm Anh |
| 5 | Vật xuất hiện 1 frame trong khúc hoặc bị che khuất tạm thời (`gid 1, 3, 5, 16, 17, 18`) | Xử lý thế nào với vật chỉ có 1 frame trong khúc (như `gid 3` ở frame 0, `gid 5` ở frame 3 và 23) và vật khuất giữa chừng? | Vật 1 frame giữ nguyên `CUBOID SHAPE` và điền đúng `gid` trong `DETAILS` để `tools/ghep.py` tự nối; vật khuất hẳn đặt `Outside` ở frame không còn quan sát để không nội suy sai, khi hiện lại vẫn giữ nguyên `gid` cũ. | Phạm Lâm Anh |
