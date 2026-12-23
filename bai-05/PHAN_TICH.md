# Phân tích lỗi: Thứ tự gọi khách lên xe (FUTA Bus Lines)

## 1. Chạy tay mã hiện tại trên kịch bản
Dữ liệu ban đầu:
- `app = [("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")]`
- `counter = [("07:05", "V108"), ("07:40", "V220"), ("09:10", "V305")]`
- `result = []`

| Vòng | `app` (trước khi xử lý) | `counter` (trước khi xử lý) | Cặp được so sánh | Kết quả so sánh | `result` (sau khi xử lý) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `[("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")]` | `[("07:05", "V108"), ("07:40", "V220"), ("09:10", "V305")]` | `("07:05", "V512")` vs `("07:05", "V108")` | `False` (`"V512" > "V108"`) | `["V108"]` |
| 2 | `[("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("07:05", "V512")` vs `("07:40", "V220")` | `True` (`"07:05" < "07:40"`) | `["V108", "V512"]` |
| 3 | `[("07:20", "V430"), ("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("07:20", "V430")` vs `("07:40", "V220")` | `True` (`"07:20" < "07:40"`) | `["V108", "V512", "V430"]` |
| 4 | `[("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("08:00", "V601")` vs `("07:40", "V220")` | `False` (`"08:00" > "07:40"`) | `["V108", "V512", "V430", "V220"]` |
| 5 | `[("08:00", "V601")]` | `[("09:10", "V305")]` | `("08:00", "V601")` vs `("09:10", "V305")` | `True` (`"08:00" < "09:10"`) | `["V108", "V512", "V430", "V220", "V601"]` |

Sau vòng `while`: `app = []`, `counter = [("09:10", "V305")]`.
- **Vòng `for` thứ nhất** (`for time, code in app:`): `app` rỗng nên không chạy.
- **Vòng `for` thứ hai** (`for time, code in app:`): vẫn duyệt `app` (rỗng) thay vì `counter` nên không chạy.
- Kết quả trả về: `["V108", "V512", "V430", "V220", "V601"]` (thiếu `V305`).

---

## 2. Vì sao V108 lên trước V512?
- Trong Python, khi so sánh hai tuple `app[0] <= counter[0]`, Python so sánh phần tử đầu tiên trước (`"07:05"` và `"07:05"`). Vì giờ đặt bằng nhau nên Python tiếp tục so sánh phần tử thứ hai là **mã vé** (`"V512"` và `"V108"`).
- Do `"V108" < "V512"` (theo thứ tự bảng chữ cái), điều kiện trả về `False`, chương trình rơi vào nhánh `else` và lấy `V108` lên trước.
- **Cách sửa:** Chỉ so sánh phần tử giờ đặt (index `0`):
  ```python
  if app[i][0] <= counter[j][0]: