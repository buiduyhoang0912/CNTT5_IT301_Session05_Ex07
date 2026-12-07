# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Khởi tạo: `_data = ['A', 'B', 'C']`, `_size = 3`, `_capacity = 3`, `moves = 0`.
Gọi `pop(0)`: `index = self._normalize_index(0) = 0`, `value = 'A'`.

Vòng dịch `for j in range(0, 2)`:
- `j = 0`: `_data[0] = _data[1]` (`'B'`), `moves = 1` -> `_data = ['B', 'B', 'C']`.
- `j = 1`: `_data[1] = _data[2]` (`'C'`), `moves = 2` -> `_data = ['B', 'C', 'C']`.

Sau vòng dịch (trạng thái của mã hiện tại):
- `_data = ['B', 'C', 'C']`
- `_size = 3`

Các bước còn thiếu:
1. Giảm `self._size -= 1` (từ `3` xuống `2`) để giỏ thực sự ngắn đi 1 phần tử.
2. Gán `self._data[self._size] = None` (tức `_data[2] = None`) để xóa tham chiếu thừa ở ô cuối vừa bỏ trống.

## 2. Vì sao "Chè" vẫn trong giỏ

Khi gọi `basket.pop()` (tức `index = -1`), `_normalize_index(-1)` quy đổi về `index = 4`, nên `value = self._data[4]` lấy đúng `"Chè"`. Vòng `for j in range(4, 4)` không lặp lần nào, và hàm trả về `"Chè"`.

Tuy nhiên vì `pop` không giảm `self._size` (vẫn bằng `5`) và không đặt `self._data[4] = None`, nên `basket.items()` vẫn duyệt `range(self._size)` từ `0` đến `4` và đọc lại phần tử `"Chè"` ở ô cuối, khiến `"Chè"` vẫn nằm trong giỏ.

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

Giỏ đầu vào (sau hai lần `pop` bị lỗi không giảm `_size`): `_data = ['Trà đá', 'Bánh mì', 'Trà đá', 'Chè', 'Chè']`, `_size = 5`.

| j | _size | _data sau vòng |
|---|---|---|
| 0 | 5 | `['Bánh mì', 'Trà đá', 'Chè', 'Chè', 'Chè']` (khớp `'Trà đá'` ở 0 -> gọi `pop(0)`, không dừng) |
| 1 | 5 | `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` (khớp `'Trà đá'` vừa dồn lên 1 -> gọi `pop(1)`, không dừng) |
| 2 | 5 | `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` (`_data[2] == 'Chè'` không khớp) |
| 3 | 5 | `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` (`_data[3] == 'Chè'` không khớp) |
| 4 | 5 | `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` (`_data[4] == 'Chè'` không khớp) |

Vì sao vòng lặp không dừng sau lần khớp đầu: thiếu câu lệnh `return` ngay sau `self.pop(j)` (đồng thời cuối hàm cũng thiếu `raise ValueError("không tìm thấy món")` khi duyệt hết mà không gặp phần tử cần xóa).

## 4. Hai món trùng liền nhau

Giả sử đã sửa `pop` (có giảm `_size` và đặt `None` ở cuối), nhưng `remove` vẫn thiếu `return` sau `self.pop(j)`. Khi xóa `"Trà đá"` trên giỏ `["Phở", "Trà đá", "Trà đá", "Chè"]` (`_size = 4`):
- Tại `j = 1`: khớp `"Trà đá"` đầu, `pop(1)` dồn `"Trà đá"` thứ hai lên vị trí `1`, giảm `_size` xuống `3`, `_data = ["Phở", "Trà đá", "Chè", None]`.
- Vì không `return`, vòng `for j in range(4)` tiếp tục tăng `j` lên `2`, bỏ qua `"Trà đá"` thứ hai vừa dồn lên chỉ số `1` và kiểm tra `_data[2]` (`"Chè"`).
- Đến `j = 3`, vòng lặp tiếp tục đọc ô rác `_data[3]` (`None`) dù đã vượt quá `_size = 3` (tăng `checks` sai, và nếu `value` là `None` thì `pop(3)` sẽ gây `IndexError`).
- Cuối vòng lặp, nếu có đặt `raise ValueError("không tìm thấy món")` ở cuối hàm thì dù đã xóa thành công vẫn bị báo lỗi; còn nếu hai món trùng không đứng liền nhau thì bị xóa cả hai thay vì chỉ lần đầu.

## 5. checks, moves; Big-O

Với giỏ có `n = len(basket)` phần tử:

| Món ở | checks | moves |
|---|---|---|
| đầu (`index = 0`) | `1` | `n - 1` |
| cuối (`index = n - 1`) | `n` | `0` |
| không có | `n` | `0` (báo `ValueError`) |

Độ phức tạp của `remove`:
- Thời gian: **`O(n)`** trong mọi trường hợp (nếu tìm thấy ở chỉ số `i` thì tốn `i + 1` phép so sánh và `n - 1 - i` phép dịch tham chiếu, tổng `checks + moves = n`; nếu không tìm thấy tốn `n` phép so sánh).
- Bộ nhớ phụ: **`O(1)`** (chỉ dùng biến đếm và chỉ số cục bộ).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Giỏ một món: `b = Basket(["Phở bò"]); b.pop()` | Trả `'Phở bò'`, `b.items() == []`, `len(b) == 0` | Trả `'Phở bò'`, `[]`, `0` |
| Pop trên giỏ rỗng: `Basket([]).pop()` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Báo `IndexError: Chỉ số ngoài phạm vi phần tử` |
| Hai món trùng liền nhau: `b = Basket(["Phở", "Trà đá", "Trà đá", "Chè"]); b.remove("Trà đá")` | `b.items() == ["Phở", "Trà đá", "Chè"]`, `checks == 2`, `moves == 2` | `['Phở', 'Trà đá', 'Chè']`, `checks = 2`, `moves = 2` |
| Bỏ món không có: `b = Basket(["Phở bò", "Bánh mì"]); b.remove("Cơm tấm")` | Báo `ValueError("không tìm thấy món")`, giỏ giữ `["Phở bò", "Bánh mì"]`, `checks == 2`, `moves == 0` | Báo `ValueError: không tìm thấy món`, `['Phở bò', 'Bánh mì']`, `checks = 2`, `moves = 0` |
