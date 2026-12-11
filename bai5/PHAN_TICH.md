# Phân tích lỗi: bộ đệm điểm GPS

## 1. `_size` và `_capacity` sau 6 lần append (mã hiện tại)

Ban đầu: `_size = 0`, `_capacity = 1`.

| Lần append | `_size` | `_capacity` | Số tham chiếu chép thêm |
|---|---|---|---|
| 1 | `1` | `1` | `0` |
| 2 | `2` | `3` (mở rộng `1 -> 3`) | `1` |
| 3 | `3` | `3` | `0` |
| 4 | `4` | `5` (mở rộng `3 -> 5`) | `3` |
| 5 | `5` | `5` | `0` |
| 6 | `6` | `7` (mở rộng `5 -> 7`) | `5` |

**Vì sao `len` ra 7:** Phương thức `__len__` trong mã hiện tại trả về `self._capacity` (`7`) thay vì `self._size` (`6`), nên đã đếm cả `1` ô dự phòng chưa dùng thành phần tử.

## 2. Chỉ số `_normalize_index` cho qua; chỉ số trỏ vào ô dự phòng

- Với `6` điểm (`_size = 6`, `_capacity = 7`), `_normalize_index` cộng `self._size` cho chỉ số âm rồi kiểm tra `0 <= index < self._capacity` (`0 <= index < 7`):
  - Các chỉ số dương cho qua: `0, 1, 2, 3, 4, 5, 6`.
  - Các chỉ số âm cho qua: `-6, -5, -4, -3, -2, -1` (sau khi chuẩn hóa thành `0..5`).
- Trong đó, **chỉ số `6`** trỏ vào **ô dự phòng** (đang chứa `None`), khiến `points[6]` trả về `None` thay vì báo `IndexError`.

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

- Các lần mở rộng xảy ra tại `_size = 1, 3, 5, 7, ..., 2k - 1` (với $2k - 1 < n$).
- Tổng số tham chiếu đã chép sau $n$ lần `append` là tổng $k \approx \frac{n}{2}$ số lẻ đầu tiên:
  $$\sum_{j=1}^{k} (2j - 1) = k^2 \approx \left(\frac{n}{2}\right)^2 = \frac{n^2}{4}$$
- Kiểm tra với $n = 10.000$: có $k = 5.000$ lần mở rộng (tại `_size = 1, 3, ..., 9.999`), tổng số tham chiếu đã chép đúng bằng $5.000^2 = 25.000.000$.
- **Big-O của một lần `append` trung bình:** Tổng chi phí cho $n$ lần là $O(n^2)$, nên trung bình mỗi lần `append` tốn **$O(n)$**.

## 4. Các lần mở rộng khi gấp đôi; vì sao `16.383`

Khi đổi sang `_resize(self._capacity * 2)`, các lần mở rộng trong `10` lần `append` đầu:
- Lần `2` (`_size = 1`): `1 -> 2`, chép `1` tham chiếu.
- Lần `3` (`_size = 2`): `2 -> 4`, chép `2` tham chiếu.
- Lần `5` (`_size = 4`): `4 -> 8`, chép `4` tham chiếu.
- Lần `9` (`_size = 8`): `8 -> 16`, chép `8` tham chiếu.
- Tổng số tham chiếu đã chép cho `10` điểm: `1 + 2 + 4 + 8 = 15`.

**Vì sao `10.000` điểm chép `16.383` tham chiếu:**
- Lũy thừa của `2` lớn nhất nhỏ hơn `10.000` là $2^{13} = 8.192$ (lần mở rộng cuối nâng `_capacity` từ `8.192` lên `16.384`).
- Tổng số tham chiếu đã chép là tổng cấp số nhân:
  $$1 + 2 + 4 + \dots + 8.192 = 2^{14} - 1 = 16.383$$

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

- Ngay sau khi mở rộng từ $c$ lên $2c$ (khi vừa ghi phần tử thứ $c + 1$), số ô dự phòng là $2c - (c + 1) = c - 1 < n$ (chưa tới $n$ ô, tối đa xấp xỉ **50% tổng dung lượng** mảng).
- **Đánh đổi:** Chấp nhận dành sẵn tối đa gần bằng số phần tử hiện có làm bộ nhớ dự phòng (đánh đổi không gian bộ nhớ $O(n)$) để giảm số lần cấp phát/sao chép xuống $< 2n$, đạt tốc độ `append` trung bình **$O(1)$ khấu hao**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng (`n = 0`): `len(a)`, `a[0]` | `len(a) == 0`; `a[0]` báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Đúng như mong đợi |
| Đọc chỉ số `size` (`n = 6`, `a[6]`) | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Đúng như mong đợi |
| Đọc chỉ số `-size` (`n = 6`, `a[-6]`) | Trả về `"GPS1"` | Đúng như mong đợi |
| `8` lần `append` (đúng lúc đầy, `n = 8`) | `len(a) == 8`, `a.copies == 7` (`1 + 2 + 4`) | `len(a) == 8`, `a.copies == 7` |
