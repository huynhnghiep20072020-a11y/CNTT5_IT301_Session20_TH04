# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Không cần nhập thêm | In 4 bậc cước của loại xe hiện hành dạng `Bậc <b> (đến/trên <km>): <đơn giá>/km` | — |
| 2. Chọn loại xe | Loại xe (`str`: `"4"` hoặc `"7"`, bỏ khoảng trắng hai đầu) | Cập nhật loại xe hiện hành và in `Đang tính cho xe <4/7> chỗ` | Nhập khác `"4"`, `"7"` (ví dụ `"5"`, chữ): `Lỗi: Loại xe phải là 4 hoặc 7` (giữ nguyên loại xe cũ) |
| 3. Tính cước một chuyến | Quãng đường (`str`: `"0.1"` đến `"999.9"`, tối đa 1 chữ số thập phân) | In `<km> \| bậc <b> \| <cước>` (ngưỡng `1`, `10`, `30 km` thuộc bậc dưới) | Sai định dạng hoặc ngoài khoảng (`0`, `0.0`, `1000`, `12.55`, `1,5`, `-3`, `5.`, `.5`, chữ, rỗng): `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| 4. Tính cước nhiều chuyến | Chuỗi quãng đường ngăn cách bởi `;` (`str`, bỏ phần rỗng) | In từng chuyến `<km> \| bậc <b> \| <cước>` và `Tổng <n> chuyến: <tổng cước>` | Toàn phần rỗng (`" ; "`): `Lỗi: Chưa nhập chuyến nào`; Có một chuyến sai ở vị trí `k`: `Lỗi: Chuyến thứ <k>: <lỗi>` (không in chuyến nào và không in tổng) |
| 5. Thoát / Menu chính | Lựa chọn menu chính (`str`: `"1"`..`"5"`) | Chọn `5`: `Tạm biệt!` và thoát | Chọn khác `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo loại xe mặc định `car = "4"`.
2. Lặp vô hạn cho đến khi chọn `5`:
   - Gọi `show_menu(car)` in menu chính kèm loại xe đang chọn.
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - **Chọn `1`**: gọi `show_table(car)`.
   - **Chọn `2`**: đọc loại xe (`4` hoặc `7`), gọi `check_car(...)` trong `try ... except ValueError` -> hợp lệ cập nhật `car` và in `Đang tính cho xe <4/7> chỗ`, lỗi in `Lỗi: <thông báo>`.
   - **Chọn `3`**: đọc quãng đường, gọi `parse_km` -> `tier_of` -> `fare` trong `try ... except ValueError` -> in `<km> | bậc <tier + 1> | <cước>`, lỗi in `Lỗi: <thông báo>`.
   - **Chọn `4`**: đọc chuỗi nhiều chuyến, gọi `many_trips(car, text)` trong `try ... except ValueError` (nếu có bất kỳ chuyến nào sai thì phát lỗi trước khi in bất kỳ dòng nào); nếu hợp lệ in từng chuyến và dòng `Tổng <n> chuyến: <tổng cước>`.
   - **Chọn `5`**: in `Tạm biệt!` và `break`.
   - **Khác**: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. bisect_left hay bisect_right: bảng bậc

Ngưỡng `LIMITS = [10, 100, 300]` (đơn vị `0,1 km`, ứng với `1.0`, `10.0`, `30.0 km`).
Quy tắc đề bài là **"đến"** — tức giá trị **đúng bằng ngưỡng phải thuộc bậc dưới** (`10.0 km` thuộc bậc 2, chỉ số `1`; `10.1 km` mới sang bậc 3, chỉ số `2`).
-> Phải chọn **`bisect_left(LIMITS, tenths)`**, vì `bisect_left` đặt giá trị bằng ngưỡng về **bên trái** ngưỡng (giữ ở bậc dưới), còn `bisect_right` đẩy giá trị bằng ngưỡng sang **bên phải** (nhảy nhầm lên bậc trên).

| Quãng đường (`km`) | Giá trị `tenths` (`0,1 km`) | `bisect_left(LIMITS, tenths)` (bậc 1–4) | `bisect_right(LIMITS, tenths)` (bậc 1–4) | Nhận xét |
|---|---|---|---|---|
| `1.0 km` | `10` | `0` (**Bậc 1**) — Đúng | `1` (Bậc 2) — Sai | Đúng ngưỡng 1 km phải ở Bậc 1 |
| `1.1 km` | `11` | `1` (**Bậc 2**) — Đúng | `1` (Bậc 2) | Qua ngưỡng 1 km sang Bậc 2 |
| `10.0 km` | `100` | `1` (**Bậc 2**) — Đúng | `2` (Bậc 3) — Sai | Đúng ngưỡng 10 km phải ở Bậc 2 |
| `10.1 km` | `101` | `2` (**Bậc 3**) — Đúng | `2` (Bậc 3) | Qua ngưỡng 10 km sang Bậc 3 |
| `30.0 km` | `300` | `2` (**Bậc 3**) — Đúng | `3` (Bậc 4) — Sai | Đúng ngưỡng 30 km phải ở Bậc 3 |
| `30.1 km` | `301` | `3` (**Bậc 4**) — Đúng | `3` (Bậc 4) | Qua ngưỡng 30 km sang Bậc 4 |

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

### Giải thuật `fare(car, tenths)` từng bước
- **B1**: Lấy bảng đơn giá `rates = RATES[car]` và xác định bậc cao nhất của chuyến `tier = tier_of(tenths)` bằng `bisect_left(LIMITS, tenths)`.
- **B2**: Khởi tạo `total = 0`, `low = 0`.
- **B3**: Lặp `k` từ `0` đến `tier - 1` (các bậc dưới đã đi trọn):
  - `high = LIMITS[k]`
  - Cộng `total += (high - low) * rates[k] // 10`
  - Cập nhật `low = high`.
- **B4**: Cộng phần quãng đường nằm trong bậc cuối `tier`:
  - `total += (tenths - low) * rates[tier] // 10`
- **B5**: Trả về `total`.

### Chạy tay chuyến `12.5 km` (`tenths = 125`, xe 4 chỗ: `RATES["4"] = [12000, 15800, 13600, 11000]`)
- `tier = bisect_left([10, 100, 300], 125) = 2` (Bậc 3).
- Bậc 1 (`k = 0`, từ `0` đến `10`, tức `1.0 km`): `(10 - 0) * 12000 // 10 = 12.000đ`, `low = 10`.
- Bậc 2 (`k = 1`, từ `10` đến `100`, tức `9.0 km`): `(100 - 10) * 15800 // 10 = 142.200đ`, `low = 100`.
- Bậc 3 (`tier = 2`, từ `100` đến `125`, tức `2.5 km`): `(125 - 100) * 13600 // 10 = 34.000đ`.
- **Tổng cước**: `12.000 + 142.200 + 34.000 = 188.200đ` (khớp màn hình mẫu `12.5 km | bậc 3 | 188.200đ`).

### Vì sao lưu quãng đường theo đơn vị `0,1 km` (số nguyên) thay vì `float`?
- Trong biểu diễn dấu phẩy động IEEE 754, nhiều số thập phân đơn giản không biểu diễn chính xác tuyệt đối (ví dụ `10.1 - 10.0 = 0.09999999999999964`, `0.1 + 0.2 = 0.30000000000000004`), dễ gây sai số khi so sánh đúng ngưỡng hoặc làm lệch 1 đồng khi tính tiền cước.
- Lưu quãng đường bằng số nguyên theo đơn vị `0,1 km` (`12.5 km -> 125`) giúp mọi phép so sánh ngưỡng và phép tính nhân/chia nguyên `(delta * rate) // 10` (do mọi đơn giá đều là bội của 10) **chính xác tuyệt đối**, không có sai số làm tròn.

## 5. Thêm bậc mới; Big-O

- **Khi thêm một bậc mới vào bảng cước** (ví dụ thêm ngưỡng `50 km` -> `500` và đơn giá bậc 5):
  - **Với thiết kế dùng `bisect` hiện tại**: chỉ cần cập nhật đúng 2 hằng dữ liệu là thêm `500` vào `LIMITS` và thêm đơn giá mới vào `RATES["4"]`, `RATES["7"]`. Toàn bộ hàm `tier_of`, `fare`, `show_table` đều tự hoạt động đúng mà **không cần sửa một dòng logic nào**.
  - **So với chuỗi `if … elif`**: phải sửa mã nguồn ở cả chỗ phân bậc lẫn chỗ cộng cước từng bậc, dễ nhầm dấu `<` / `<=` và khó bảo trì.
- **Độ phức tạp Big-O**:
  - Gọi `B` là số bậc cước (`len(LIMITS) + 1`):
    - **`tier_of(tenths)`**: **$O(\log B)$** thời gian, **$O(1)$** bộ nhớ phụ (với `B = 4` hằng số thì thực tế là $O(1)$).
    - **`fare(car, tenths)`**: **$O(B)$** thời gian (tối đa duyệt `B` bậc), **$O(1)$** bộ nhớ phụ.
    - **`many_trips(car, text)`** với `m` chuyến: **$O(m \cdot B)$** (tuyến tính $O(m)$ vì `B` nhỏ cố định), dễ dàng xử lý `100.000` chuyến trong dưới 2 giây.
