# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

Với list `["A", "B", "C", "D", "E", "F"]` (n = 6):

| Thao tác | Tham chiếu phải dịch | Số lượng đúng | Công thức mã cũ | Kết quả mã cũ |
|---|---|---:|---|---:|
| `pop(0)` | `B, C, D, E, F` dồn trái một vị trí | 5 | `n - i` | 6 |
| `pop(5)` | Không có; phần tử cuối bị bỏ | 0 | `n - i` | 1 |
| `insert(0, x)` | `A, B, C, D, E, F` dồn phải một vị trí | 6 | `n - i - 1` | 5 |
| `insert(6, x)` | Không có; `x` được thêm cuối list | 0 | `n - i - 1` | -1 |

Mã cũ tính sai một tham chiếu ở cả hai công thức: `pop(i)` phải là `n - i - 1`, còn `insert(i, x)` phải là `n - i`. Mã sửa áp dụng đúng hai công thức này sau khi chuẩn hóa chỉ số.

## 2. pop(-1)

Mã cũ thay trực tiếp `i = -1` vào `n - i`, nên tính `6 - (-1) = 7`. Trước khi tính, chỉ số âm phải đổi thành chỉ số không âm `i + n`: với `n = 6`, `-1` đổi thành `5`. Khi đó `pop(5)` dịch `6 - 5 - 1 = 0` tham chiếu.

## 3. insert(99, x)

Mã cũ kẹp `99` về `n = 6` nhưng vẫn dùng công thức sai `n - i - 1`, cho `6 - 6 - 1 = -1`. Sau khi kẹp, phải dùng công thức insert đúng `n - i`, nên chi phí là `6 - 6 = 0`.

## 4. queue_cost: vì sao gấp đôi; công thức đóng

Mã cũ lấy chi phí của lần `pop(0)` đầu tiên (lại tính thành `n`) rồi nhân với `k`, như thể độ dài hàng không đổi. Thực tế hàng ngắn đi sau mỗi lượt. Với `m = min(k, n)` người được phục vụ, lượt thứ `t` dịch `n - t - 1` tham chiếu, do đó:

`queue_cost(n, k) = Σ(t = 0 .. m - 1) (n - t - 1) = m(2n - m - 1) / 2`.

Khi `k = n`, công thức rút gọn thành `n(n - 1) / 2`. Với `n = 5, k = 3`, tổng là `4 + 3 + 2 = 9`.

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

* **Phục vụ bằng `pop(0)`**: tổng dịch `199999 + 199998 + ... + 1 + 0 = 200000 × 199999 / 2 = 19.999.900.000` tham chiếu, độ phức tạp `O(n²)`.
* **Đảo list một lần rồi dùng `pop()`**: đảo list cần `n/2` lần đổi chỗ (xấp xỉ 100.000 lần với 200.000 phần tử), sau đó mỗi `pop()` cuối list dịch 0 tham chiếu. Tổng công việc là `O(n)` thay vì `O(n²)`; riêng số tham chiếu bị dịch do các thao tác pop là 0.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| List rỗng: `shift_cost("pop", 0, 0)` | `ValueError("chỉ số không hợp lệ")` | `ValueError("chỉ số không hợp lệ")` |
| Chỉ số `-n`: `shift_cost("pop", 6, -6)` | `5` | `5` |
| Insert chỉ số rất âm: `shift_cost("insert", 6, -99)` | `6` (chỉ số kẹp về 0) | `6` |
| `k > n`: `queue_cost(5, 9)` | `10` (chỉ phục vụ 5 người) | `10` |
