# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Tài → Huy | 0–12 (tệp 1.json) | 8 Pedestrian có x < 0 (khoảng x −6…−20 m, y −4…−5 m) | Nằm phía sau xe ghi hình, cần soi lại ảnh camera xem có trong tầm nhìn không (GUIDELINE: chỉ gán vật thấy trong ảnh camera) | **Đã xử lý** — f12 của `1.json` thay bằng bản Quân (Quân không gán các khối này). f0–f6 giữ nguyên của Huy |
| 1 | Tài → Huy | 0–1 | Van (x ≈ 41 m) | Khoảng cách 40.8–41.6 m, vượt ngưỡng 40 m | **Giữ nguyên** — f0–f1 thuộc khúc Huy, không phải frame gối; ghep.py tự lọc nếu vượt 40 m |
| 1 | Tài → Huy | 12 | Toàn bộ khối | `1.json` còn chứa frame 8–12 ngoài khúc 0–7 (ghep.py tự lọc, không phải lỗi) | Không cần sửa |
| 1 | Tài → Huy / Quân | 7 | Truck(Huy)/Van(Quân) x ≈ 31 m; Van(Huy)/Car(Quân) x ≈ 35 m | Hai người gán khác lớp cho cùng một vật ở frame gối | **Đã xử lý** — f7 của `1.json` thay toàn bộ bằng bản Quân; lớp khớp, `khac_biet_p1.csv` = 0 dòng |
| 1 | Tài → Huy / Quân | 7 | Pedestrian ≈ (14.2, −6.0), Cyclist ≈ (22.4, 3.9) | Kích thước lệch 28% và 40% (>15%) | **Đã xử lý** — f7 của `1.json` thay toàn bộ bằng bản Quân |
| 1 | Tài → Huy / Quân | 7 | 5 Pedestrian của Quân (x 22–34 m) | Huy không gán các vật này ở frame 7 (Quân gán thừa hoặc Huy thiếu) | **Đã xử lý** — f7 của `1.json` thay toàn bộ bằng bản Quân (giữ bản Quân làm chuẩn) |
| 1 | Quân → Tài | 15 | Pedestrian ở (24.5, 8.2), (24.4, 8.8), (30.8, −3.5), (31.2, −4.2), (31.2, −4.9) | Hướng lệch ~179° và kích thước lệch 39–85% so với Quân | **Đã xử lý** — f15 của `3.json` thay toàn bộ bằng bản Quân |
| 1 | Quân → Tài | 15 | Car (27.3, 3.7) | Tài gán Car, Quân gán Van, kích thước lệch 31% | **Đã xử lý** — f15 của `3.json` thay toàn bộ bằng bản Quân (Van theo bản Quân) |
| 1 | Quân → Tài | 15–24 | 2 Pedestrian x ≈ 48–50 m, Van x 40.3–47.5 m (f17–24) | Xa hơn 40 m, vượt ngưỡng guideline | Đã xóa khỏi `nop_bai/p1/3.json` |
| 2 | Huy / Quân | 0–7 | Truck (26.0→30.4, 0.4) f0–6 và Van (31.0, 0.3) f7 — `gid 5` | Cùng một xe nhưng hai người gán khác lớp (Huy: Truck 6.46×2.78×2.84; Quân: Van 5.67×2.47×2.49), kích thước lệch 12–14% | **Đã xử lý** — chốt lớp `Truck`, gộp chung Track `gid 5` (f0–16) trong `nhom.json` và `SO_ID.csv` |
| 2 | Huy / Quân | 0–7 | Van (41.5→36.1, 3.5) f0–6 và Car (34.5, 3.4) f7 — `gid 3` | Cùng một xe nhưng khác lớp (Huy: Van 5.52×2.50×2.63; Quân: Car 3.89×1.77×1.81), kích thước lệch rõ | **Đã xử lý** — chốt lớp `Van`, gộp chung Track `gid 3` (f0–24) trong `nhom.json` và `SO_ID.csv` |
| 2 | Quân / Tài | 15–16 | Car (27.3, 3.7) f15 và Van (26.2, 3.9) f16 — `gid 3` | Có vẻ cùng một xe nhưng lớp đổi Car → Van giữa f15 và f16; kích thước f15 (4.55×1.77×2.09) khác f7 (3.89×1.77×1.81) | **Đã xử lý** — chốt lớp `Van`, gộp chung Track `gid 3` (f0–24) trong `nhom.json` |
| 2 | Quân | 13 | Van (35.5, 0.3) và Van (35.7, 0.3) | Hai khối Van chồng lên nhau ở cùng vị trí, nghi là khối thừa | **Đã xử lý** — đã loại khối thừa, `khac_biet_p2.csv` = 0 dòng |
| 2 | Huy | 0 | Car (29.5, 4.2); 4 Pedestrian (x −17…−6, y −4…−5) | Chưa có `gid` (không nằm ở f7/f15); 4 người đi bộ nằm sau xe ghi hình, cần soi ảnh camera | **Đã xử lý** — đã cấp `gid 17–21` và ghi vào `SO_ID.csv` |
| 2 | Tài | 16, 23 | Car (31.7, 6.7) f16; Car (23.4, 7.1) f23 | Chưa có `gid` | **Đã xử lý** — Car f16 cấp `gid 22` (ghi `SO_ID.csv`), Car f23 gộp vào Track `gid 2` |
