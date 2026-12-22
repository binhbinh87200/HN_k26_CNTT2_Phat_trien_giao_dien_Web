# Trả lời bài N1

| Đo | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| Bề rộng `main` | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px | 370,5 px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37,5 px |

**Vì sao khung đặt lịch rộng 100% mà vẫn tràn?**

Theo cách tính mặc định `content-box`, `width: 100%` chỉ đặt chiều rộng cho phần nội dung. Đệm ngang 24 px mỗi bên và viền 2 px mỗi bên được cộng thêm, làm tổng chiều rộng thành 100% + 52 px. Quy tắc `box-sizing: border-box` tính cả đệm và viền bên trong chiều rộng đã đặt, nên khung vừa trong phần tử cha.

**Vì sao đệm và viền giữ đơn vị `px` vẫn ổn khi chữ lớn theo cài đặt?**

Đệm và viền tính bằng `px` giữ độ dày cố định, còn cỡ chữ dùng `rem` nên tăng theo cỡ chữ mặc định của trình duyệt. Khi chữ lớn hơn, nội dung có thể xuống thêm dòng và khung cao lên; chiều rộng vẫn nằm trong phần tử cha nhờ `box-sizing: border-box`.
