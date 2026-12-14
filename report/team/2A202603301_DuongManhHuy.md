# Báo cáo cá nhân — Dương Mạnh Huy (2A202603301)

## 1. Thông tin thành viên

- Họ tên: Dương Mạnh Huy
- MSSV: 2A202603301
- Email: manhhuy2104@gmail.com
- STT trong nhóm: 1, tương ứng `1.json`
- Khúc phụ trách: frame 0–7, gối frame 7 với Quân
- Vai trò: giữ guideline và viết báo cáo nhóm

## 2. Phần việc phụ trách

Tôi chuẩn bị CVAT 2.81.0, gán cuboid Phase 1 và làm Track Phase 2 cho khúc 0–7. Tôi giữ sổ quyết định `QUYET_DINH.md`, tổng hợp báo cáo nhóm, đồng thời tham gia so frame hiệu chỉnh 0 và 12 và kiểm chéo khúc 7–15 của Quân.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh:** Tôi gán độc lập frame 0 và 12, sau đó đối chiếu với Quân và Tài. Bảng đối chiếu trong `QUYET_DINH.md` ghi nhận các khác biệt về số vật, lớp và kích thước. Nhóm chốt cách xử lý tại frame gối và frame 12; các ca cụ thể được lưu trong sổ quyết định.
- **Phase 1:** Tôi gán cuboid Shape cho frame 0–7, gồm frame gối 7. Bản xuất ban đầu được giữ ở `nop_bai/p1/goc/1.json`; bản `nop_bai/p1/1.json` sau kiểm chéo dùng khối của Quân tại frame 7 để hai khúc khớp nhau. Tôi không sửa bản gốc trong `goc/`.
- **Kiểm chéo:** Tôi rà khúc 7–15 của Quân và báo không phát hiện lỗi trong lượt kiểm ban đầu. Lượt đối chiếu tiếp theo của Tài ghi nhận các khác biệt ở frame gối 7; nhóm xử lý bằng cách thống nhất bản Quân tại frame này, như `KIEM_CHEO.md` ghi lại.
- **Phase 2:** Tôi nhập bản ghép Phase 1 vào CVAT, gộp khối của khúc 0–7 thành Track và rà cả khúc với **Color by → Instance**. Bản xuất gốc `nop_bai/p2/goc/1.json` có 14 Track và 8 Shape với 22 `gid` riêng. Sau kiểm chéo, nhóm thống nhất ID của hai xe đi qua ranh giới khúc: Van từ `gid 16` về `gid 3`, Truck từ `gid 18` về `gid 5`; các ID còn lại được đối chiếu lại với `SO_ID.csv`. Bản `nop_bai/p2/1.json` sau sửa có 14 Track và 6 Shape, còn bản `goc/` giữ nguyên.

## 4. Bằng chứng

- Cuboid Phase 1: [`nop_bai/p1/goc/1.json`](../../nop_bai/p1/goc/1.json) và [`nop_bai/p1/1.json`](../../nop_bai/p1/1.json).
- Track Phase 2: [`nop_bai/p2/goc/1.json`](../../nop_bai/p2/goc/1.json) và [`nop_bai/p2/1.json`](../../nop_bai/p2/1.json).
- Biên bản và quyết định: [`KIEM_CHEO.md`](../../KIEM_CHEO.md), [`QUYET_DINH.md`](../../QUYET_DINH.md). `SO_ID.csv` do Tài cập nhật theo sổ ID chung.
- Commit cá nhân: `8eb739b` (cuboid Phase 1) và `24a5438` (Track Phase 2).

## 5. Tự đánh giá và bài học rút ra

Tôi đã giữ riêng bản gốc trước kiểm chéo, xuất dữ liệu đúng khúc được giao và rà màu Track trước khi bàn giao. Lượt kiểm đầu của tôi chưa phát hiện các khác biệt mà Tài tìm được tại frame 7; lần sau tôi sẽ so trực tiếp từng vật ở frame gối với người làm khúc kế tiếp, ghi rõ quyết định về lớp, kích thước và vật có hoặc không có trong cả hai bản. Hai xe qua nhiều khúc từng bị cấp ID khác nhau, cho thấy cần đối chiếu cả vật ở đầu khúc với sổ ID chung, không chỉ các vật có mặt đúng frame gối.

**Cần Huy xác nhận trước khi nộp:** nội dung tự đánh giá và cách nhóm sửa Phase 2 ở trên. `KIEM_CHEO.md` hiện còn ghi “Chưa sửa” ở các dòng Phase 2 dù báo cáo nhóm ghi số bất đồng sau xử lý bằng 0; cần Tài cập nhật hoặc giải thích trạng thái biên bản.
