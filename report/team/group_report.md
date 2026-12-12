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

Quy ước đã chốt sau họp: ... (điền sau khi họp)

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | ... | ... | ... |
| Phase 2 (`khac_biet_p2.csv`) | ... | ... | ... |

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. ...
2. ...
3. ...

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

...
