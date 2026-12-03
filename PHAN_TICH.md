# Phân tích lỗi: bảng giá cước theo km

## 1. `last()` với bảng 4 mức

Bảng có 4 mức nên `size()` trả về `4`. Mã cũ gọi `self.get(self.size())`, tức là `get(4)`. Theo đặc tả, chỉ số hợp lệ là từ `0` đến `size() - 1`, tức từ `0` đến `3`; vì vậy chỉ số `4` không hợp lệ.

Sửa thành `return self.get(self.size() - 1)`. Với bảng 4 mức, `last()` gọi `get(3)` và trả về `8000`. Cách gọi thông qua `get()` cũng giúp tuân thủ quy tắc kiểm tra chỉ số của lớp.

## 2. Điều kiện trong `_check`; vì sao lỗi là `list index out of range`

Mã hiện tại kiểm tra `i < 0 or i > self.size()`. Với bảng có 4 phần tử, điều kiện này:
- Từ chối các chỉ số nhỏ hơn `0`.
- Cho qua các chỉ số `0`, `1`, `2`, `3` và cả `4`.

Chỉ số `4` bị cho qua sai vì chỉ số hợp lệ lớn nhất phải là `size() - 1 = 3`. Khi gọi `get(4)`, `_check()` không phát sinh lỗi; chương trình tiếp tục truy cập `self._data[4]`. Python list tự phát sinh `IndexError: list index out of range`, thay vì thông báo theo đặc tả.

Sửa điều kiện thành `if i < 0 or i >= self.size():` để cả chỉ số âm và chỉ số bằng hoặc lớn hơn `size()` đều nhận đúng `IndexError("Chỉ số ngoài phạm vi bảng giá")`.

| Chỉ số | Đặc tả với bảng 4 mức | `_check` của mã hiện tại |
|---|---|---|
| `-1` | Không hợp lệ, phải báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Bị từ chối |
| `3` | Hợp lệ | Được cho qua |
| `4` | Không hợp lệ, phải báo lỗi theo đặc tả | Bị cho qua sai |

## 3. `_data` và `size()` sau `set(1, 11000)`

Với mã hiện tại, `set()` gọi `self._data.insert(i, value)`. Vì vậy sau `set(1, 11000)`:
- `_data` là `[12000, 11000, 10000, 9000, 8000]`.
- `size()` là `5`, tăng từ `4` lên `5`.

`insert(1, 11000)` đã chèn thêm phần tử thay vì thay phần tử ở vị trí 1. Ba giá cũ ở các vị trí 1, 2, 3 (`10000`, `9000`, `8000`) phải dịch sang phải một vị trí. Với list có n phần tử, chèn ở vị trí i có thể dịch `n - i` tham chiếu; độ phức tạp là `O(n)`.

Sửa bằng phép gán `self._data[i] = value`. Phép gán thay giá tại chỗ, không làm thay đổi số mức giá và có độ phức tạp `O(1)`.

## 4. Big-O sau khi sửa

| Thao tác | Big-O | Lý do |
|---|---|---|
| `get(i)` | `O(1)` | Kiểm tra chỉ số và truy cập list theo chỉ số |
| `set(i, value)` | `O(1)` | Kiểm tra chỉ số và gán tại vị trí có sẵn |
| `size()` | `O(1)` | Lấy độ dài list |
| `last()` | `O(1)` | Tính `size() - 1` rồi gọi `get()` |

## 5. Vì sao không đọc thẳng `_data`

Các màn hình bên ngoài không nên đọc `table._data[-1]` vì `_data` là dữ liệu nội bộ của lớp. Đọc trực tiếp sẽ làm các màn hình phụ thuộc vào cách lớp đang lưu dữ liệu; nếu sau này thay đổi cấu trúc bên trong, mã bên ngoài có thể bị lỗi. Cách này cũng bỏ qua giao diện ADT đã quy định.

Nên gọi `table.last()` để lấy giá mức cuối. Như vậy lớp `FareTable` chịu trách nhiệm quản lý dữ liệu và có thể thay đổi cách triển khai mà không buộc các màn hình khác sửa theo.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Bảng một mức `FareTable([15000])`; gọi `last()` | Trả về `15000`, `size()` bằng `1` | Đạt |
| Bảng 4 mức; gọi `get(4)` hoặc `set(4, 1000)` | Báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đạt |
| Bảng 4 mức; gọi `get(-1)` | Báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đạt |
| Bảng 4 mức; gọi `set(3, 7000)` | Dữ liệu thành `[12000, 10000, 9000, 7000]`, `size()` vẫn bằng `4`, `last()` bằng `7000` | Đạt |
