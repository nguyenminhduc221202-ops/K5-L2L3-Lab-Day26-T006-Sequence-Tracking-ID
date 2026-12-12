# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---:|---|---|---|
| 1 | STT 1 → STT 2 | 3 | Các khối tại frame gối | Lần ghép đầu: 8 khối chỉ STT 1 gán, 2 khối chỉ STT 2 gán, 4 khối lệch kích thước quá 15%. | Nhóm đã đối chiếu và chốt theo bản nhãn cuối; lần ghép cuối còn 0 dòng bất đồng. |
| 1 | STT 2 → STT 3 | 7 | Các khối tại frame gối | Lần ghép đầu: 4 khối chỉ STT 3 gán, 9 khối lệch kích thước quá 15%, 4 khối lệch hướng quá 15°. | Nhóm đã đối chiếu và chốt theo bản nhãn cuối; lần ghép cuối còn 0 dòng bất đồng. |
| 1 | STT 3 → STT 4 | 11 | Các khối tại frame gối | Lần ghép đầu: 6 khối chỉ STT 3 gán, 2 khối chỉ STT 4 gán, 5 khối lệch kích thước quá 15%, 5 khối lệch hướng quá 15°. | Nhóm đã đối chiếu và chốt theo bản nhãn cuối; lần ghép cuối còn 0 dòng bất đồng. |
| 1 | STT 4 → STT 5 | 16 | Các khối tại frame gối | Lần ghép đầu: 3 khối chỉ STT 4 gán, 7 khối chỉ STT 5 gán, 5 khối lệch kích thước quá 15%, 2 khối lệch hướng quá 15°, 1 trường hợp khác lớp Car/Van. | Nhóm đã đối chiếu và chốt theo bản nhãn cuối; lần ghép cuối còn 0 dòng bất đồng. |
| 2 | STT 5 → STT 1 | 0–3 | `gid 4` (`Van`), `gid 5` (`Cyclist`) | Lần ghép đầu: `gid 4` còn để lớp `Car` ở khúc 1 (khác lớp `Van` ở các khúc sau) và `gid 5` còn để `Pedestrian` (khác lớp `Cyclist` ở khúc 3–5), gây lỗi `khác lớp` tại frame 3 và `một gid có nhiều lớp`. | STT 1 đã cập nhật thống nhất lớp `Van` cho `gid 4` và `Cyclist` cho `gid 5` theo `QUYET_DINH.md`; đã hết lỗi. |
| 2 | STT 1 → STT 2 | 3 | `gid 5` (`Cyclist`, khối đơn frame) | Lần ghép đầu: khối đơn frame tại frame gối 3 chưa điền `gid`, báo `khác gid: 5 / ?`. | STT 2 đã điền `gid = 5` trong `DETAILS` của cuboid shape; đã hết lỗi. |
| 2 | STT 2 → STT 3 | 7, 11 | `gid 11` (`Pedestrian` trong nhóm 5 người) | Lần ghép đầu: STT 3 cấp nhầm `gid = 23` thay vì nhận tiếp `gid = 11` từ frame gối 7, gây `khác gid: 11 / 23` (frame 7) và `23 / 11` (frame 11). | STT 3 đã sửa lại thành `gid = 11` khớp `SO_ID.csv`; đã hết lỗi. |
| 2 | STT 3 → STT 4 | 11, 16 | `gid 16` (`Pedestrian` ở giữa nhóm 3 người) | Lần ghép đầu: STT 4 cấp nhầm `gid = 24` thay vì nhận tiếp `gid = 16` từ frame gối 11, gây `khác gid: 16 / 24` (frame 11) và `24 / 16` (frame 16). | STT 4 đã sửa lại thành `gid = 16` khớp `SO_ID.csv`; đã hết lỗi. |
| 2 | STT 4 → STT 5 | 23 | `gid 5` (`Cyclist`, khối đơn frame) | Lần ghép đầu: khối `Cyclist` tái xuất đơn frame tại frame 23 bị sót `gid`, báo `thiếu gid`. | STT 5 đã điền `gid = 5` và kiểm tra toàn bộ 22 Track bằng `tools/ghep.py --track`; lần ghép cuối còn 0 dòng bất đồng. |

*Các số liệu “lần ghép đầu” là số dòng trong báo cáo tự động (`khac_biet_p1.csv`, `khac_biet_p2.csv`); một khối có thể xuất hiện ở nhiều dòng nếu có nhiều loại sai lệch.*
