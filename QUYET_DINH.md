# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | f0, f12: 4 người đi bộ ở x âm (≈ -6…-21, y ≈ -4…-5), chỉ Huy gán | Có gán vật không thấy trong ảnh camera? | Chưa chốt, chờ họp xem ảnh `rgb` | Quân |
| 2 | f0: 7 vật xa (x ≈ 20…36), 20–66 điểm, chỉ Tài gán | Vật xa ≥ 10 điểm, thấy trong ảnh có phải gán? | Chưa chốt, chờ họp | Quân |
| 3 | f12: nhóm 5 người đi bộ (x ≈ 15–16, y ≈ -5…-8), Huy và Tài gán, Quân không | Gán không, khi người không có trong ảnh camera, chỉ có trên point cloud? | Quân không gán vì 5 người không có trong ảnh camera, chỉ có trên point cloud (GUIDELINE: chỉ gán vật nhìn thấy trong ảnh). Nhóm chờ họp xác nhận | Quân |
| 4 | f12: xe Car đỗ (≈ 15.9, 6.1), Huy và Tài gán, Quân không | Xe có trong ảnh camera không? | Chưa chốt, Quân xem lại | Quân |
| 5 | f0, f12: xe lớn giữa đường (~6 × 2.7 × 2.7 m) | Truck (Huy) hay Van (Quân, Tài)? | Chưa chốt, chờ họp xem ảnh | Quân |
| 6 | f0 (29.5, 4.2) và f12 (17.3, 3.9) | Car (Huy, f0) hay Cyclist (Quân, Tài)? | Chưa chốt, chờ họp | Quân |
| 7 | f0 (41.1, 3.3) và f12 (30.6, 3.5) | Van (Huy, Tài) hay Car (Quân)? Có ngoài 40 m ở f0? Đo 40 m từ đâu? | Chưa chốt, chờ họp | Quân |
| 8 | f12: 3 người đi bộ (x ≈ 32, y ≈ -3.7…-5.2) | Hướng 0° (Quân) hay ≈ 180° (Tài)? | Chưa chốt, chờ họp | Quân |
| 9 | Mọi Pedestrian | Quy ước dài / rộng / cao | Chưa chốt, chờ họp | Quân |
| 10 | Xe đỗ (≈ 24, 6) f0 và f12 | Giữ một kích thước cho cùng vật giữa các frame | Chưa chốt, chờ họp | Quân |
| 11 | Mọi vật | Khi nào đặt `occlusion` 1/2, `truncated` = có | Chưa chốt, chờ họp | Quân |

## Kết quả hiệu chỉnh frame 0 và 12

Huy xác nhận cả nhóm đã so kết quả gán ở frame 0 và 12, không có bất đồng cần chốt thêm.

So bằng số liệu từ 3 bài (ghép vật cùng frame, tâm lệch ≤ 2 m; ngưỡng kích thước 15%, hướng 15° như `tools/ghep.py`):

| | Frame 0 | Frame 12 |
|---|---:|---:|
| Số khối Huy / Quân / Tài | 14 / 10 / 17 | 14 / 11 / 17 |
| Tổng số vật khác nhau | 21 | 21 |
| Cả 3 cùng gán | 10 | 4 |
| Vật thiếu ở ít nhất 1 người | 11 | 17 |
| Khác lớp | 3 | 2 |
| Hướng lệch > 15° | 0 | 3 |
| Lệch kích thước > 15% | 8 | 14 |
| Vật có ít nhất 1 bất đồng | 19 | 21 |

