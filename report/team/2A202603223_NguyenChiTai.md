# Báo cáo cá nhân — NguyenChiTai-2A202603223

## 1. Thông tin thành viên

- Họ tên: Nguyễn Chí Tài
- MSSV: 2A202603223
- Email: 26ai.tainc@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`) kiêm QC (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

Gán cuboid Phase 1 cho khúc frame 15–24 (gối frame 15 với Quân), ghi biên bản kiểm chéo `KIEM_CHEO.md` và giữ sổ `SO_ID.csv` cho Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự gán độc lập frame 0 và 12 để so với Huy, Quân; sau đó xóa khỏi bản nộp vì không thuộc khúc của mình.
- **Phase 1 (cuboid):** Gán 10 frame (15–24), 16–19 khối mỗi frame, lưu ở `nop_bai/p1/3.json` và `nop_bai/p1/goc/3.json` (commit `feat(p1): add segment 3 cuboid annotations (frames 15-24)`).
- **Kiểm chéo & sửa lỗi:** Đối chiếu bằng script khúc của Huy (frame 7) và frame gối 15 với Quân; ghi lỗi về lớp, kích thước, hướng, khoảng cách >40 m vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Gộp các khối khúc 15–24 thành Track và điền `gid` theo sổ chung. Bản `nop_bai/p2/3.json` có 16 Track và 1 Shape, đủ `gid`, phủ frame 15–24; bản `goc/` giữ nguyên, bản sau kiểm chéo ghi vào `3.json`. Cập nhật `SO_ID.csv` cho khớp 22 `gid` trong `nhom.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Tôi giữ riêng bản gốc trước kiểm chéo và dùng script đối chiếu để tìm lệch ở frame gối. Bài học: cần chốt sớm quy ước về khoảng cách 40 m, hướng và kích thước Pedestrian, vì phần lớn khác biệt giữa các khúc đến từ những quy ước chưa thống nhất. Lần sau tôi sẽ đối chiếu frame gối ngay sau khi gán xong và ghi quyết định vào `QUYET_DINH.md` trước khi sang Phase 2.
