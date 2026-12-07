# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` | `complexity` (`str`) | Chuỗi dạng chuẩn trong `SUPPORTED` (`str`) | Bẫy 1: chuẩn hóa bỏ khoảng trắng, đổi `o` đầu thành `O`, `N` thành `n`, `²` thành `^2`. Bẫy 2: `None` nếu không hỗ trợ |
| `estimate_steps(complexity, n)` | `complexity` (`str`), `n` (`int`) | Số bước ước lượng (`int`, luôn >= 1) | Bẫy 2 & 4 (`complexity` không hỗ trợ hoặc `n <= 0`): `None`. Bẫy 3 (`n = 1`): `1`. Bẫy 5 (`n` rất lớn): tính chính xác bằng số nguyên `int` |
| `growth_ratio(complexity, n1, n2)` | `complexity` (`str`), `n1` (`int`), `n2` (`int`) | Tỉ lệ `steps(n2) / steps(n1)` làm tròn 1 chữ số thập phân (`float`) | Bẫy 2 & 4 (một trong hai ước lượng là `None`): `None` |
| `fits_window(complexity, n, steps_per_second, seconds)` | `complexity` (`str`), `n` (`int`), `steps_per_second` (`int`), `seconds` (`int`) | Chuỗi thông báo `"Kịp: ..."` hoặc `"Không kịp: ..."` (`str`) | Bẫy 2: `"Không hỗ trợ độ phức tạp <complexity.strip()>."`. Bẫy 4: `"Số lượng dữ liệu phải lớn hơn 0."` |

## 2. Các bước chuẩn hóa

| Cách viết | Sau bước 1 | Sau bước 2 | ... | Kết quả |
|---|---|---|---|---|
| " o(log N) " | "o(logN)" | "o(logn)" | "O(logn)" | "O(log n)" |
| "O( n log n )" | "O(nlogn)" | "O(nlogn)" | "O(nlogn)" | "O(n log n)" |
| "O(n²)" | "O(n²)" | "O(n^2)" | "O(n^2)" | "O(n^2)" |

Thứ tự các bước biến đổi trong `normalize(complexity)`:
- Bước 1: Bỏ toàn bộ khoảng trắng trong chuỗi.
- Bước 2: Thay `²` thành `^2` và đổi `N` thành `n`.
- Bước 3 (`...`): Nếu chuỗi bắt đầu bằng `o(`, đổi chữ `o` đầu thành `O`.
- Bước 4 (Kết quả): Tra bảng ánh xạ từ dạng bỏ khoảng trắng sang dạng chuẩn trong `SUPPORTED` (nếu không khớp thì trả về `None`).

## 3. Mã giả của estimate_steps; vì sao dùng halvings

```text
HÀM estimate_steps(complexity, n):
    standard ← normalize(complexity)
    NẾU standard là None HOẶC n <= 0:
        TRẢ VỀ None
    NẾU standard == "O(1)":
        steps ← 1
    NGƯỢC LẠI NẾU standard == "O(log n)":
        steps ← halvings(n)
    NGƯỢC LẠI NẾU standard == "O(n)":
        steps ← n
    NGƯỢC LẠI NẾU standard == "O(n log n)":
        steps ← n * halvings(n)
    NGƯỢC LẠI NẾU standard == "O(n^2)":
        steps ← n * n
    TRẢ VỀ max(1, steps)
```

**Vì sao phải dùng lại `halvings` thay vì tự tính log:**
- `halvings` chỉ dùng phép chia lấy phần nguyên (`// 2`), đảm bảo kết quả là số nguyên chính xác, tránh sai số dấu phẩy động (`float`) của `math.log` khi `n` rất lớn.
- Bám sát đúng định nghĩa số lần chia đôi `n` cho đến khi còn 1 trong Lesson 02 và không cần nhập thư viện `math`.

## 4. growth_ratio của O(n) và O(log n)

- Với `O(n)`: số bước ước lượng bằng đúng `n`, nên `growth_ratio` bằng `n2 / n1` (tăng tuyến tính theo kích thước dữ liệu; ví dụ `n` tăng 10 lần thì số bước tăng đúng 10.0 lần).
- Với `O(log n)`: số bước là số lần chia đôi `n` (chỉ tăng thêm 1 mỗi khi `n` tăng gấp đôi). Vì vậy khi `n` tăng 10 lần (từ 1.000 lên 10.000), số bước chỉ tăng từ 9 lên 13, nên tỉ lệ là `13 / 9 ≈ 1.4` — rất gần 1.

## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` | `O(log n)` | Vòng lặp `while n > 1` chia đôi `n` ở mỗi lượt, nên chạy tối đa `⌊log₂(n)⌋` lượt. |
| `estimate_steps` | `O(log n)` | `normalize` chạy `O(1)` vì chuỗi độ phức tạp ngắn cố định; các nhánh `O(1)`, `O(n)`, `O(n^2)` chỉ tính công thức trong `O(1)`; nhánh `O(log n)` và `O(n log n)` gọi `halvings(n)` tốn `O(log n)`. |

**Vì sao công cụ ước lượng `O(n²)` với `n = 2.000.000` vẫn chạy tức thì:**
Vì hàm `estimate_steps` chỉ thực hiện **một phép nhân duy nhất** `n * n` (độ phức tạp `O(1)`), chứ không chạy vòng lặp lồng nhau `n² = 4.000.000.000.000` lần.
