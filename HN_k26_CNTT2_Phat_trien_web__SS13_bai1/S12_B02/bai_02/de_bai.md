# S12-B02 [Dễ] Khối @media 768 px: lề rộng hơn, lưới hai cột cho Góc Phím Chuột

- Mức độ: Dễ (EASY) · Thời gian dự kiến: 15 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: truy vấn phương tiện `min-width`, điểm ngắt 768 px, khối đặt sau quy tắc gốc; kích thước cơ sở phần trăm (Session 11 Lesson 02, 03)

Tệp phát: `S12_B02.zip`, giải nén rồi mở thư mục `S12_B02/bai_02` (link tải gắn trên LMS)

## 1. Bối cảnh

Góc Phím Chuột là quầy phụ kiện máy tính của hai sinh viên ở ký túc xá khu B. Trang chủ đã được viết lại theo hướng ưu tiên điện thoại trước: trên điện thoại đã đẹp, một thẻ sản phẩm mỗi dòng. Nhưng trên máy tính bảng trang vẫn y như điện thoại, thẻ rộng gần hết màn hình. Việc của bạn: từ bề rộng 768 px, lề hai bên rộng hơn và lưới thành hai thẻ mỗi dòng. Cửa hàng, sản phẩm, giá đều là hư cấu.

## 2. Bạn nhận được

- `starter/index.html`: trang đủ nội dung, tên lớp, thẻ viewport.
- `starter/css/style.css`: Bộ nhận diện và đủ **quy tắc gốc** cho điện thoại (ảnh, phần đầu trang xếp dọc, menu, khung lọc ẩn, lưới một cột với `.product-card { flex: 1 1 100%; }`, nút Thêm vào giỏ). Chưa có khối `@media` nào. Giữ nguyên, viết tiếp ở cuối tệp.
- `starter/images/`: 8 ảnh sản phẩm.
- `ban_giao_thiet_ke/thiet_ke.md`: bản bàn giao ba khung. Bài này dùng mục 5. Chỉ đọc.
- `kiem_tra.py`: script tự kiểm (cần thư mục `cong_cu` nằm cạnh `bai_02`).

## 3. Việc cần làm

**Kích thước cơ sở phần trăm và `gap`.** Phần trăm của `flex-basis` tính theo bề rộng lưới. Hai thẻ 50% đã bằng 100%, cộng một khoảng cách 16 px là quá dòng, nên thẻ thứ hai xuống dòng: lưới thành **một** cột. Bản vẽ dùng 40%: 2 x 40% + 16 px vừa dòng, 3 x 40% thì không; hệ số giãn 1 của quy tắc gốc chia nốt phần còn thừa nên hai thẻ rộng bằng nhau và lấp kín hàng.

1. Ở cuối tệp `css/style.css`, viết một dòng chú thích và khối `@media (min-width: 768px) { ... }` (bề rộng từ 768 px).
2. Trong khối, viết ba quy tắc theo mục 5 của `thiet_ke.md`: `.site-header` (chỉ đệm), `main` (chỉ đệm), `.product-card` (chỉ `flex-basis`).
3. Mỗi quy tắc trong khối chỉ ghi **điều khác** so với quy tắc gốc; điều giữ nguyên không viết lại. Quy tắc trong khối thụt thêm 2 khoảng trắng.

## 4. Kết quả mong đợi

- Ở 768 px: hai thẻ mỗi dòng (bốn dòng), mỗi thẻ rộng 344 px, cách nhau 16 px; phần đầu trang vẫn xếp dọc, cao 321 px; khung lọc vẫn ẩn.
- Ở 767 px vẫn một thẻ mỗi dòng. Ở 1024 px và 1280 px vẫn hai thẻ mỗi dòng (bản máy tính làm ở bài khác).
- `python kiem_tra.py 4` báo mọi mục đạt.

## 5. Tự kiểm trước khi nộp

1. Chạy `python kiem_tra.py 4`. Script kiểm cả phần quy tắc gốc có sẵn.
2. Trình kiểm W3C cho `index.html` (`https://validator.w3.org/nu/`, "file upload") và trình kiểm CSS cho `css/style.css` (`https://jigsaw.w3.org/css-validator/`, "by file upload"): không lỗi.
3. Chế độ thiết bị gõ 767 rồi 768: lưới đổi từ một sang hai cột đúng ở 768 px. Ở 768 px chọn một thẻ, ngăn Styles: dòng `flex-basis: 40%` nằm dưới tên khối `@media (min-width: 768px)`, phần cơ sở 100% của quy tắc gốc bị gạch.

Cách mở Terminal để chạy script:

1. VS Code: File > Open Folder, chọn thư mục `bai_02`.
2. Chọn Terminal > New Terminal.
3. Gõ lệnh rồi Enter. Windows báo không có `python` thì thử `py kiem_tra.py 4`; macOS thử `python3 kiem_tra.py 4`.

Lỗi thường gặp:

- Viết `@media (min-width: 768)` thiếu `px`: điều kiện không hợp lệ, trình duyệt bỏ cả khối; trình kiểm CSS của W3C báo lỗi ở dòng đó.
- Đặt khối ở đầu tệp, trước quy tắc gốc: quy tắc gốc viết sau đè lên, lưới vẫn một cột ở 768 px. Script báo "Đặt khối @media ở cuối tệp".
- `flex-basis: 50%`: một thẻ mỗi dòng ở 768 px. Viết kiểu `@media (max-width: 767px)`: tệp trộn hai hướng viết, script báo "dùng max-width".

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S12_B02` (ví dụ `CNTT1_IT104_S12_B02`). Ở gốc kho có thư mục `starter` gồm `index.html`, `css/style.css`, `images/`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
