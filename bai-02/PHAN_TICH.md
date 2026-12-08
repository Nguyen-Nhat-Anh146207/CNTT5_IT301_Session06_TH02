# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | `choice` (`str`, `"1"`–`"5"`) | Chạy chức năng tương ứng | Nhập ngoài `"1"`–`"5"` (vd `"x"`, `""`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| 1. Xem sơ đồ ghế | Không có | Sơ đồ các hàng `A..E`, dòng màn hình và `Còn trống <a>/<n> ghế` | Không có (luôn hợp lệ) |
| 2. Đặt ghế | `text` (`str`, vd `"C5"`, `"a5"`) | `Đã đặt ghế <GHẾ>.` (vd `Đã đặt ghế A5.`) | Sai định dạng (`"5B"`, `"CC5"`, `""`): `Lỗi: Ghế không hợp lệ`<br>Ngoài phòng (`"F1"`, `"A11"`, `"A0"`): `Lỗi: Ghế ngoài phòng chiếu`<br>Đã có người đặt: `Lỗi: Ghế <GHẾ> đã có người đặt` |
| 3. Hủy ghế | `text` (`str`, vd `"c6"`) | `Đã hủy ghế <GHẾ>.` (vd `Đã hủy ghế C6.`) | Sai định dạng / ngoài phòng: như chức năng 2<br>Ghế đang trống: `Lỗi: Ghế <GHẾ> chưa được đặt` |
| 4. Tìm ghế ngồi cùng nhau | `k` (`str` chuyển sang `int`, `1`–`10`) | `Gợi ý: <đầu> đến <cuối>` (vd `Gợi ý: A5 đến A7`) hoặc `Không còn đủ ghế liền nhau` | Không phải số nguyên hoặc ngoài `1..10` (vd `"11"`, `"0"`, `"abc"`): `Lỗi: Số người phải là số nguyên từ 1 đến 10` |
| 5. Thoát | Không có | `Chúc quý khách xem phim vui vẻ!` và kết thúc chương trình | Không có |

## 2. Luồng chương trình

1. Khởi tạo phòng mẫu `hall = make_sample_hall()` (5 hàng × 10 ghế, đã đặt sẵn `A3, A4, C5, C6, C7, E1`).
2. Lặp vô hạn (`while True`):
   - In menu chính (`show_menu()`).
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `render(hall)` và `free_count(hall)`, in sơ đồ và số ghế trống.
   - Nếu `choice == "2"`: đọc tên ghế, gọi `book(hall, text)` trong `try ... except ValueError`; thành công in `Đã đặt ghế ...`, gặp lỗi in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: đọc tên ghế, gọi `cancel(hall, text)` trong `try ... except ValueError`; thành công in `Đã hủy ghế ...`, gặp lỗi in `Lỗi: <thông báo>`.
   - Nếu `choice == "4"`: đọc `k`, kiểm tra số nguyên `1 <= k <= 10` (sai in `Lỗi: Số người phải là số nguyên từ 1 đến 10` và quay lại menu); gọi `find_block(hall, k)`, có khối thì in `Gợi ý: <đầu> đến <cuối>`, không có thì in `Không còn đủ ghế liền nhau`.
   - Nếu `choice == "5"`: in `Chúc quý khách xem phim vui vẻ!` rồi `break` thoát vòng lặp.
   - Các trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Sơ đồ tham chiếu; kiểm chứng bằng `is`

- Với `[["."] * 3] * 2`: Python chỉ tạo **một** list con `[".", ".", "."]`, rồi nhân bản **tham chiếu** tới đúng list con đó `2` lần trong list ngoài:
  ```text
  hall ──► [ ref_0 , ref_0 ]
               │       │
               ▼       ▼
             [".", ".", "."]   (cùng 1 đối tượng list)
  ```
  Vì thế `hall[0] is hall[1]` là `True`. Khi sửa `hall[0][1] = "X"`, cả `hall[1][1]` cũng đổi theo.

- Với cách tạo `[["."] * 3 for _ in range(2)]`: list comprehension chạy biểu thức `["."] * 3` độc lập ở mỗi vòng lặp, tạo ra `2` đối tượng list riêng biệt:
  ```text
  hall ──► [ ref_0 , ref_1 ]
               │       │
               ▼       ▼
         [".", ".", "."]  [".", ".", "."]   (2 đối tượng list khác nhau)
  ```
  Kiểm chứng bằng toán tử `is`: `hall[0] is hall[1]` trả về `False`. Đặt ghế ở hàng `A` (`hall[0]`) không ảnh hưởng đến hàng `B` (`hall[1]`).

## 4. Công thức chỉ số và Big-O

Với tên ghế chuẩn dạng `<Chữ cái hàng><Số ghế>` (ví dụ `"C5"`):
- `row = ord(chu_cai) - ord("A")` (tức `ord(chu_cai) - 65`): với `'C'` (mã ASCII 67), `row = 67 - 65 = 2`.
- `col = int(so_ghe) - 1`: với `'5'`, `col = 5 - 1 = 4`.
- Chuyển ngược từ `(row, col)` về tên ghế: `f"{chr(65 + row)}{col + 1}"`.

| Thao tác | Big-O theo `R`, `C` | Lý do |
|---|---|---|
| Đặt ghế (`book`) / Hủy ghế (`cancel`) | **O(1)** | Phân tích chuỗi tên ghế mất thời gian hằng số (độ dài tối đa 3 ký tự), truy cập và cập nhật `hall[row][col]` theo chỉ số trực tiếp là O(1). |
| Đếm ghế trống (`free_count`) | **O(R · C)** | Phải duyệt qua toàn bộ `R` hàng, mỗi hàng `C` ghế để đếm các ô `"."`. |
| Tìm khối ghế (`find_block`) | **O(R · C)** | Duyệt từng hàng từ `A` trở đi, mỗi hàng duyệt một lượt qua `C` ghế để đếm độ dài dãy `"."` liên tiếp (tối đa kiểm tra `R · C` ô, dừng sớm ngay khi tìm thấy khối đầu tiên). |
