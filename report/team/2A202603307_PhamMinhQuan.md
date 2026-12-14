# Báo cáo cá nhân — PhamMinhQuan-2A202603307

## 1. Thông tin thành viên

- Họ tên: Phạm Minh Quân
- MSSV: 2A202603307
- Email: phamminhquan11012003@gmail.com
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 7–15 (gối frame 7 với Huy, frame 15 với Tài)
- Vai trò trong nhóm: Trưởng nhóm kiêm kiểm hướng/kích thước; người duy nhất push lên repo

## 2. Phần việc phụ trách

Gán cuboid Phase 1 khúc 7–15; ghép Phase 1 và Phase 2 bằng `tools/ghep.py`; giữ repo và `TEAM.md`; nộp form Phase 1; Phase 2 khúc 7–15 (Track và `gid`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Bản của Quân được dùng làm chuẩn tại các frame gối (xem `QUYET_DINH.md`, 11 dòng). Ở frame 0 tôi gán 10 khối (Huy 14, Tài 17) và ở frame 12 tôi gán 11 khối (Huy 14, Tài 17). Tôi không gán các vật chỉ thấy trên point cloud mà không thấy trong ảnh camera, ví dụ nhóm 5 người đi bộ ở f12 và xe Car đỗ (≈ 15.9, 6.1), nên số khối của tôi ít hơn. Hai người còn lại lệch với tôi chủ yếu ở lớp xe lớn (Truck/Van, Van/Car, Car/Cyclist), hướng người đi bộ (0° so với ≈ 180°) và kích thước (14 vật lệch trên 15% ở f12).
- **Phase 1 (cuboid):** Gán khúc 7–15, lưu `nop_bai/p1/2.json` và `nop_bai/p1/goc/2.json` (commit `feat(p1): add segment 2 cuboid annotations (frames 7-15)`). Ghép Phase 1, `khac_biet_p1.csv` còn 0 dòng, push commit `Phase 1`. Lần ghép đầu cho 38 dòng bất đồng (18 dòng kích thước lệch quá 15%, 12 dòng chỉ một người gán, 5 dòng hướng lệch, 3 dòng khác lớp). Các chỗ nối quan trọng tôi xử lý: ở f7 lấy bản của tôi thay cho f7 của `1.json` (Huy gán Truck/Van khác lớp với tôi, và thiếu 5 người đi bộ x 22–34 m), ở f15 lấy bản của tôi thay cho f15 của `3.json` (người đi bộ lệch hướng ≈ 179°, Tài gán Car còn tôi gán Van), và xóa các khối ngoài 40 m ở f17–24 của `3.json`.
- **Kiểm chéo & sửa lỗi:** Tôi kiểm khúc của Tài (frame 15–24) và ghi 3 dòng Phase 1 vào `KIEM_CHEO.md`: (1) f15, 5 người đi bộ có hướng lệch ≈ 179° và kích thước lệch 39–85% so với bản của tôi; (2) f15, Car (27.3, 3.7) Tài gán Car còn tôi gán Van, kích thước lệch 31%; (3) f15–24, hai người đi bộ x ≈ 48–50 m và Van x 40.3–47.5 m ở f17–24 vượt ngưỡng 40 m của guideline. Cả ba đều đã xử lý (thay f15 bằng bản của tôi, xóa khối ngoài 40 m). Tôi cũng ghi 11 ca chốt chung vào `QUYET_DINH.md`.
- **Phase 2 (tracking & `gid`):** Bản nháp Track và `gid` tại f7, f15 được tạo bằng script có sự hỗ trợ của AI (Claude), rồi cả nhóm chỉnh. Việc nối `gid 3` (Van), `gid 5` (Truck), xóa khối Van trùng f13 và gán `gid` còn thiếu cũng do script sửa, với sự đồng ý của coach. Ghép Phase 2 (`--track`): `khac_biet_p2.csv` lần đầu 5 dòng, sau xử lý 0 dòng; tạo `nop_bai/p2/nhom.json`. Trong CVAT tôi tạo task `P2` từ `P2_Quan.zip`, rà khúc 7–15 và xuất `annotations.json`: 16 Track (15 vật có `gid` 1–15 từ f7 và `gid 16` từ f12) cùng 1 khối Van lẻ ở f13 chưa có `gid`. Bản xuất này là `nop_bai/p2/goc/2.json`. Sau khi ghép, các lỗi còn lại (khối Van trùng f13, lớp không khớp của `gid 3` và `gid 5`) được sửa bằng script rồi lưu vào `nop_bai/p2/2.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Vai trò trưởng nhóm giúp tôi nắm toàn bộ quy trình từ hiệu chỉnh, ghép đến kiểm chéo, nhưng cũng là người xử lý nhiều điểm tắc nhất (xử lý `khac_biet_p1.csv` 38 dòng, chốt 11 ca trong `QUYET_DINH.md`, ghép Phase 2 sau khi sửa lỗi ID).

Bài học lớn nhất là phải thống nhất quy ước lớp xe lớn (Truck/Van/Car) trước khi mỗi người bắt đầu gán, không phải sau. Lỗi về lớp là nguyên nhân chính của 38 dòng bất đồng Phase 1 và 1 dòng Phase 2 (`gid 3` bị gán Van, Car, Van xuyên suốt 3 khúc). Nếu làm lại, tôi sẽ dành 5 phút đầu buổi để nhóm mở ảnh camera và chốt ngay: xe to hơn 5 m là Van, xe có cabin riêng là Truck, còn lại là Car.

Quy trình bắt tay `gid` trước khi làm Track song song hoạt động tốt: nhóm không có lỗi "khác `gid`" ở frame gối sau khi thống nhất. Điểm cần cải thiện là `SO_ID.csv` nên được cập nhật liên tục trong lúc làm, không phải điền lại sau.
