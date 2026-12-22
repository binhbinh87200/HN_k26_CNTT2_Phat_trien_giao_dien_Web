

| Đo trên thẻ cơm cá kho tộ | Số đo |
| --- | ---: |
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 27 px, 27 px |
| Chiều cao tính đến viền | 176 px |
| Bề rộng thẻ tính đến viền khi cỡ chữ lớn | 400 px |

**Nếu bỏ quy tắc `box-sizing`, thẻ rộng bao nhiêu và vì sao?**

Thẻ rộng 367 px tính đến viền. Khi không có `box-sizing: border-box`, `width: 20rem` ,320 px chỉ tính phần nội dung. Hai bên còn cộng thêm đệm 20 px mỗi bên, viền trái 6 px và viền phải 1 px, nên tổng là 320 + 20 + 20 + 6 + 1 = 367 px.

**Vì sao ở cỡ chữ Lớn thẻ rộng hơn khung 390 px?**

Ở cỡ chữ lớn, cỡ chữ mặc định của trình duyệt là 20 px, vì vậy `20rem` bằng 400 px. Chiều rộng cố định của thẻ lớn hơn khung điện thoại 390 px; đề bài chấp nhận điều này ở cỡ chữ lớn.
