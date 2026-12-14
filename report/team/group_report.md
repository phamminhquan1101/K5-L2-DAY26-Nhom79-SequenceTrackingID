# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhom79
- Số thành viên: 3
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Tóm tắt kết quả buổi hiệu chỉnh frame 0 và frame 12 (số điểm bất đồng ban đầu, các quy ước nhóm đã chốt trong `QUYET_DINH.md`).

Ba thành viên gán độc lập frame 0 và frame 12 rồi so. Bất đồng ban đầu:

| | Frame 0 | Frame 12 |
|---|---:|---:|
| Số khối Huy / Quân / Tài | 14 / 10 / 17 | 14 / 11 / 17 |
| Cả 3 cùng gán / tổng số vật | 10 / 21 | 4 / 21 |
| Khác lớp | 3 | 2 |
| Hướng lệch > 15° | 0 | 3 |
| Lệch kích thước > 15% | 8 | 14 |

Bất đồng chính: vật thấy trên point cloud nhưng không thấy trong ảnh camera (ví dụ nhóm 5 người đi bộ ở frame 12, Quân không gán vì không có trong ảnh camera), lớp xe lớn (Truck/Van, Van/Car, Car/Cyclist), hướng người đi bộ và kích thước người đi bộ. Các ca và cách chốt ghi trong `QUYET_DINH.md` (11 dòng).

Quy ước đã chốt sau họp (chi tiết trong `QUYET_DINH.md`):

- Chỉ gán vật thấy trong ảnh camera (GUIDELINE); vật chỉ có trên point cloud thì không gán (ví dụ nhóm 5 người đi bộ và xe Car đỗ ở f12).
- Tại các frame gối (f7, f12, f15) lấy bản của Quân làm chuẩn về lớp, hướng, kích thước và `occlusion`/`truncated`. Frame không gối giữ nguyên của từng người.
- Hướng người đi bộ chốt 0° (bản Quân), không dùng ≈ 180°.
- Cùng một vật giữ một kích thước giữa các frame.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 38 | 0 | Kích thước lệch quá 15% (18 dòng); còn lại: chỉ một người gán (12), hướng lệch (5), khác lớp (3) |
| Phase 2 (`khac_biet_p2.csv`) | 5 | 0 | Thiếu `gid` (4 dòng); một `gid` có nhiều lớp (1 dòng) |

Số ban đầu lấy từ ghép các bản gốc `goc/1.json`, `goc/2.json`, `goc/3.json`; số sau xử lý lấy từ ghép các tệp `nop_bai/p1/` và `nop_bai/p2/` sau khi sửa.

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. **Xe `gid 3`, f0–24 (đi ngược chiều, x từ 41.5 xuống ≈ 18, y ≈ 3.5).** Huy gán Van ở f0–6 (5.52 × 2.18 × 2.63), Quân gán Car ở f7–15 (3.89 × 1.77 × 1.81, sau đó 4.55 × 1.77 × 2.09), Tài gán Car ở f15 rồi Van ở f16–24 (5.12 × 2.32 × 2.27). Vì đổi lớp và `gid` giữa các khúc nên ghép lần đầu báo `gid 16` có nhiều lớp. Nhóm nhận ra đây là một xe nhờ vị trí nối liền qua các frame gối, gộp thành một Track và chọn một lớp, một kích thước chung cho cả Track.
2. **Xe `gid 5`, f0–16 (xe lớn giữa đường, x từ 26 lên ≈ 39.5, y ≈ 0.4).** Huy gán Truck ở f0–6 (6.46 × 2.78 × 2.84), Quân gán Van ở f7–15 (5.67 × 2.47 × 2.49). Hai khúc cấp hai `gid` khác nhau (`gid 18` của Huy và `gid 5` của Quân) cho cùng một vật; công cụ ghép không phát hiện được lỗi này, chỉ lộ ra khi đối chiếu vị trí. Nhóm gộp về một `gid` và một lớp.
3. **Vật chỉ có ở một phía của frame gối hoặc ở ngoài ảnh camera / ngoài 40 m.** Ở f7 Quân gán 5 người đi bộ (x 22–34 m) mà Huy không gán; ở f12 nhóm 5 người đi bộ và xe Car đỗ chỉ Huy và Tài gán; ở f15–24 có 2 người đi bộ (x ≈ 48–50 m) và Van (x 40.3–47.5 m) vượt ngưỡng 40 m. Nhóm chốt theo GUIDELINE (chỉ gán vật thấy trong ảnh camera, trong 40 m), lấy bản Quân làm chuẩn tại frame gối và xóa các khối ngoài 40 m.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

- Chốt lớp cho từng nhóm kích thước xe lớn (Car / Van / Truck) bằng ảnh camera ngay từ đầu buổi, trước khi gán, vì ba người đã gán ba lớp khác nhau cho cùng một xe ở nhiều frame.
- Quy định một vật đi qua nhiều khúc thì giữ một lớp và một kích thước từ đầu đến cuối Track, và nói rõ khi nào được đổi.
- Cấp `gid` cho cả vật chỉ xuất hiện ở đầu hoặc cuối một khúc (ví dụ xe chỉ có ở f0–6) ngay khi bắt tay `gid`, không chỉ vật có mặt ở frame gối. Việc này tránh một vật bị hai `gid` như `gid 5` và `gid 18`.
- Cập nhật `SO_ID.csv` liên tục trong lúc làm, không điền lại sau khi ghép.
- Thêm bước tự đối chiếu vị trí ở chỗ nối khúc, vì công cụ ghép không phát hiện được một vật bị gán hai `gid`.
