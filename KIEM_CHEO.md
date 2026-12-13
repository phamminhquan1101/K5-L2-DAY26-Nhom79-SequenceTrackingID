# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Tài → Huy | 0–12 (tệp 1.json) | 8 Pedestrian có x < 0 (khoảng x −6…−20 m, y −4…−5 m) | Nằm phía sau xe ghi hình, cần soi lại ảnh camera xem có trong tầm nhìn không (GUIDELINE: chỉ gán vật thấy trong ảnh camera) | **Đã xử lý** — f12 của `1.json` thay bằng bản Quân (Quân không gán các khối này). f0–f6 giữ nguyên của Huy |
| 1 | Tài → Huy | 0–1 | Van (x ≈ 41 m) | Khoảng cách 40.8–41.6 m, vượt ngưỡng 40 m | **Giữ nguyên** — f0–f1 thuộc khúc Huy, không phải frame gối; ghep.py tự lọc nếu vượt 40 m |
| 1 | Tài → Huy | 12 | Toàn bộ khối | `1.json` còn chứa frame 8–12 ngoài khúc 0–7 (ghep.py tự lọc, không phải lỗi) | Không cần sửa |
| 1 | Tài → Huy / Quân | 7 | Truck(Huy)/Van(Quân) x ≈ 31 m; Van(Huy)/Car(Quân) x ≈ 35 m | Hai người gán khác lớp cho cùng một vật ở frame gối | **Đã xử lý** — f7 của `1.json` thay toàn bộ bằng bản Quân; lớp khớp, `khac_biet_p1.csv` = 0 dòng |
| 1 | Tài → Huy / Quân | 7 | Pedestrian ≈ (14.2, −6.0), Cyclist ≈ (22.4, 3.9) | Kích thước lệch 28% và 40% (>15%) | **Đã xử lý** — f7 của `1.json` thay toàn bộ bằng bản Quân |
| 1 | Tài → Huy / Quân | 7 | 5 Pedestrian của Quân (x 22–34 m) | Huy không gán các vật này ở frame 7 (Quân gán thừa hoặc Huy thiếu) | **Đã xử lý** — f7 của `1.json` thay toàn bộ bằng bản Quân (giữ bản Quân làm chuẩn) |
| 1 | Quân → Tài (tự đối chiếu) | 15 | Pedestrian ở (24.5, 8.2), (24.4, 8.8), (30.8, −3.5), (31.2, −4.2), (31.2, −4.9) | Hướng lệch ~179° và kích thước lệch 39–85% so với Quân | **Đã xử lý** — f15 của `3.json` thay toàn bộ bằng bản Quân |
| 1 | Quân → Tài (tự đối chiếu) | 15 | Car (27.3, 3.7) | Tài gán Car, Quân gán Van, kích thước lệch 31% | **Đã xử lý** — f15 của `3.json` thay toàn bộ bằng bản Quân (Van theo bản Quân) |
| 1 | Quân → Tài (tự đối chiếu) | 15–24 | 2 Pedestrian x ≈ 48–50 m, Van x 40.3–47.5 m (f17–24) | Xa hơn 40 m, vượt ngưỡng guideline | Đã xóa khỏi `nop_bai/p1/3.json` |
