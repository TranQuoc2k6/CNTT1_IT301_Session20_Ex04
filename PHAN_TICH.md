# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không cần nhập | Từng dòng `<stt>. <tên>: <số> bưu phẩm` | Bưu cục rỗng in `0 bưu phẩm` |
| 2. Nhận bưu phẩm | `office_text`, `code`, `time_text` (`str`) | `Đã nhận <MÃ> tại bưu cục <tên>` | Kiểm tra đúng thứ tự:<br>1. Bưu cục sai: `Lỗi: Bưu cục phải từ 1 đến <k>`<br>2. Mã sai: `Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số`<br>3. Trùng mã: `Lỗi: Mã bưu phẩm đã có: <MÃ>`<br>4. Giờ sai: `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>5. Giờ lùi: `Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| 3. Xem bảng kê chung | Không cần nhập | Từng dòng `<stt>. <HH:MM> \| <MÃ>` và `Tổng <n> bưu phẩm, <c> phép so sánh` | - Không bưu cục/rỗng: `Tổng 0 bưu phẩm, 0 phép so sánh`<br>- Một bưu cục: trả list mới, không sửa dữ liệu gốc<br>- Cùng giờ: bưu cục đứng trước đi trước |
| 4. Xem trong khung giờ | `start_text`, `end_text` (`str`) | Danh sách bưu phẩm có giờ trong `[start, end]` | - Giờ sai định dạng: `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>- `start > end`: `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`<br>- Không có bưu phẩm nào: `Không có bưu phẩm trong khung giờ này` |
| Menu chính (`5` thoát) | `choice: str` (`1`–`5`) | Chức năng tương ứng; `5` in `Tạm biệt!` | Ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()` (3 bưu cục Cầu Giấy, Hà Đông, Long Biên).
2. Lặp vô hạn: gọi `show_menu()` và đọc `choice`.
3. Rẽ nhánh:
   - `1`: duyệt `offices`, in tên và số lượng bưu phẩm từng bưu cục.
   - `2`: nhập số bưu cục, mã, giờ; gọi `add_parcel(...)` trong `try/except ValueError`.
   - `3`: gọi `merge_all(offices)`, in từng dòng bằng `show_rows(rows)` và dòng tổng kết.
   - `4`: nhập giờ bắt đầu và kết thúc; gọi `in_window(...)` trong `try/except ValueError`, nếu rỗng in `Không có bưu phẩm trong khung giờ này`, ngược lại gọi `show_rows(rows)`.
   - `5`: in `Tạm biệt!` và thoát.
   - Khác `1`–`5`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật `merge_all(offices)`
- **B1.** Khởi tạo `result = []` và `total_comparisons = 0`.
- **B2.** Duyệt lần lượt từng bưu cục `(_, parcels)` trong `offices`:
  - Gọi `result, cmp_count = merge_two(result, parcels)` (dùng hai chỉ số `i, j`; mỗi bước so sánh tăng `cmp_count += 1`, nếu `left[i][0] <= right[j][0]` lấy `left[i]`, ngược lại lấy `right[j]`; chép phần thừa ở cuối).
  - Cộng dồn `total_comparisons += cmp_count`.
- **B3.** Trả về `(result, total_comparisons)`.

### Lưu đồ

```mermaid
flowchart TD
    A["Bắt đầu: result = [], total = 0"] --> B{"Còn bưu cục trong offices?"}
    B -- "Không" --> G["Trả (result, total)"]
    B -- "Có" --> C["Lấy parcels của bưu cục tiếp theo"]
    C --> D["Gọi merge_two(result, parcels) dùng <= lấy left trước"]
    D --> E["result = list mới; total += số phép so sánh"]
    E --> B
```

### Chạy tay trên 3 bưu cục mẫu

| Sau bưu cục | Số phép so sánh bước này | Tổng phép so sánh | Kết quả `result` |
|---|---|---|---|
| 1. Cầu Giấy (`07:10-VP1001, 08:40-VP1004, 10:05-VP1007`) | `0` (trộn với `[]`) | **`0`** | `[07:10-VP1001, 08:40-VP1004, 10:05-VP1007]` |
| 2. Hà Đông (`07:10-VP1002, 09:00-VP1005`) | `4` | **`4`** | `[07:10-VP1001, 07:10-VP1002, 08:40-VP1004, 09:00-VP1005, 10:05-VP1007]` |
| 3. Long Biên (`06:55-VP1003, 08:40-VP1006, 11:30-VP1008`) | `7` | **`11`** | `[06:55-VP1003, 07:10-VP1001, 07:10-VP1002, 08:40-VP1004, 08:40-VP1006, 09:00-VP1005, 10:05-VP1007, 11:30-VP1008]` |

## 4. Quy định cùng giờ

- Trong `merge_all`, ta trộn theo đúng thứ tự danh sách bưu cục từ đầu đến cuối, nên ở mỗi lệnh `merge_two(result, parcels)`, toàn bộ bưu phẩm trong `left = result` đều thuộc các bưu cục **đứng trước** bưu cục hiện tại (`right = parcels`).
- Trong `merge_two`, điều kiện `left[i][0] <= right[j][0]` (có dấu `=`) bảo đảm khi hai bưu phẩm có cùng giờ nhận, phần tử bên `left` luôn được đưa vào kết quả trước. Nhờ đó `VP1001` (Cầu Giấy) luôn đứng trước `VP1002` (Hà Đông) cùng giờ `07:10`, và `VP1004` (Cầu Giấy) luôn đứng trước `VP1006` (Long Biên) cùng giờ `08:40`.

## 5. Chi phí khi có `k` bưu cục

Giả sử có `k` bưu cục, mỗi bưu cục có `m` bưu phẩm (tổng `n = k · m`):
- Số phần tử được chép ở từng lần trộn lần lượt là:
  - Lần 1 (`0 + m`): `m` phần tử
  - Lần 2 (`m + m`): `2m` phần tử
  - Lần 3 (`2m + m`): `3m` phần tử
  - ...
  - Lần `k` (`(k - 1)m + m`): `k · m` phần tử
- **Tổng số phần tử được chép:** `m + 2m + ... + k·m = m · k(k + 1) / 2` ≈ **`k² · m / 2`** (độ phức tạp **`O(k² · m) = O(k · n)`**).
- **Gợi ý cách trộn tốn ít hơn:** **Trộn theo từng cặp (chia để trị kiểu cây nhị phân)** — ở vòng 1 trộn từng cặp bưu cục `(1, 2), (3, 4), ...` thành `k/2` danh sách; ở vòng 2 lại trộn từng cặp danh sách đó, lặp lại cho tới khi còn 1 bảng kê chung. Vì chỉ có `⌈log₂ k⌉` vòng và mỗi vòng chép đúng `k · m = n` phần tử, tổng chi phí giảm từ `O(k · n)` xuống chỉ còn **`O(n log k)`** mà vẫn giữ nguyên quy định ổn định cho các bưu phẩm cùng giờ.
