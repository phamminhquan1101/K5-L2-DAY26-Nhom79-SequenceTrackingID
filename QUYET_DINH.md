# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | f0, f12: 4 người đi bộ ở x âm (≈ -6…-21, y ≈ -4…-5), chỉ Huy gán | Có gán vật không thấy trong ảnh camera? | **Dùng bản Quân làm chuẩn tại f12** — Quân không gán → f12 của `1.json` đã được thay bằng bản Quân (không có các khối này). f0–f6 giữ nguyên của Huy (chỉ Huy có f0, không ảnh hưởng bởi quyết định này) | Quân |
| 2 | f0: 7 vật xa (x ≈ 20…36), 20–66 điểm, chỉ Tài gán | Vật xa ≥ 10 điểm, thấy trong ảnh có phải gán? | **Dùng bản Quân làm chuẩn** — f0 chỉ Huy có, không liên quan Tài. Tài không có f0, không ảnh hưởng. f0 của `1.json` giữ nguyên của Huy | Quân |
| 3 | f12: nhóm 5 người đi bộ (x ≈ 15–16, y ≈ -5…-8), Huy và Tài gán, Quân không | Gán không, khi người không có trong ảnh camera, chỉ có trên point cloud? | **Chốt: không gán** (GUIDELINE). Dùng bản Quân làm chuẩn — f12 của `1.json` và `3.json` đã thay bằng bản Quân (không có nhóm này) | Quân |
| 4 | f12: xe Car đỗ (≈ 15.9, 6.1), Huy và Tài gán, Quân không | Xe có trong ảnh camera không? | **Dùng bản Quân làm chuẩn** — Quân không gán → f12 của `1.json` và `3.json` đã thay bằng bản Quân (không có khối này) | Quân |
| 5 | f0, f12: xe lớn giữa đường (~6 × 2.7 × 2.7 m) | Truck (Huy) hay Van (Quân, Tài)? | **Chốt: Van** (theo bản Quân). f12 của `1.json` và `3.json` đã thay bằng bản Quân. f0 của Huy vẫn giữ nguyên (chỉ Huy có f0) | Quân |
| 6 | f0 (29.5, 4.2) và f12 (17.3, 3.9) | Car (Huy, f0) hay Cyclist (Quân, Tài)? | **Chốt: Cyclist** (theo bản Quân). f12 của `1.json` đã thay bằng bản Quân. f0 của Huy vẫn giữ nguyên | Quân |
| 7 | f0 (41.1, 3.3) và f12 (30.6, 3.5) | Van (Huy, Tài) hay Car (Quân)? Có ngoài 40 m ở f0? | **Chốt: Car** (theo bản Quân). f12 của `1.json` đã thay bằng bản Quân. f0 của Huy vẫn giữ nguyên | Quân |
| 8 | f12: 3 người đi bộ (x ≈ 32, y ≈ -3.7…-5.2) | Hướng 0° (Quân) hay ≈ 180° (Tài)? | **Chốt: 0° (Quân)**. f12 của `1.json` và `3.json` đã thay bằng bản Quân | Quân |
| 9 | Mọi Pedestrian | Quy ước dài / rộng / cao | **Dùng bản Quân làm chuẩn tại frame gối** (f7, f12, f15). Frame không gối giữ nguyên của từng người | Quân |
| 10 | Xe đỗ (≈ 24, 6) f0 và f12 | Giữ một kích thước cho cùng vật giữa các frame | **Dùng bản Quân làm chuẩn tại f12**. f0 Huy giữ nguyên | Quân |
| 11 | Mọi vật | Khi nào đặt `occlusion` 1/2, `truncated` = có | **Dùng bản Quân làm chuẩn tại frame gối**. Frame không gối giữ nguyên của từng người | Quân |

## Kết quả hiệu chỉnh frame 0 và 12

Huy ban đầu không ghi nhận bất đồng sau lượt so trực tiếp. Khi đối chiếu số liệu từ ba bản gán, nhóm phát hiện các khác biệt ở bảng dưới và ghi cách xử lý theo từng ca ở trên.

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

